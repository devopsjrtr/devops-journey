# 🚨 Incident #01: Her Şey Yeşil Ama Müşteriler `502 Bad Gateway` Alıyor

## 📋 Olay Özeti (Belirtiler)
* **Alarm:** `[CRITICAL] payment-api 5xx Error Rate > %80`
* **Ortam:** Production Kubernetes (`prod-payments` namespace)
* **Bağlam:** ArgoCD üzerinden `v2.4.0` sürümü otomatik olarak canlıya alındı (`Synced` & `Healthy`). Canlıya alımdan 1 dakika sonra müşteriler ödeme adımında `502 Bad Gateway` ve `504 Gateway Timeout` hataları almaya başladı.
* **Çelişki:** Grafana üzerindeki **Aktif Pod Sayısı** paneli `3/3 Ready` (Yeşil) gösteriyordu.

---

## 🔍 Teşhis Adımları ve Kullanılan Komutlar

Sistematik olarak **Service -> Pod Logları -> Ingress** sırası izlenerek trafiğin nerede koptuğu incelendi:

### 1. Servis ve Endpoint Kontrolü
```bash
kubectl describe svc payment-api-svc -n prod-payments
```
* **Bulgu:** Servis, gelen trafiği pod'ların **`8080`** portuna (`TargetPort: 8080/TCP`) yönlendiriyor ve 3 pod'un da IP'si `Endpoints` listesinde görünüyordu.

### 2. Pod Loglarının İncelenmesi
```bash
kubectl logs payment-api-7f8b9c-x2k9p -n prod-payments
```
* **Bulgu:** Uygulama `v2.4.0` sürümüyle birlikte içeride **`9090`** portunu (`Server listening on http://0.0.0.0:9090`) dinlemeye başlamıştı. Loglarda yalnızca `GET /healthz 200 OK` kayıtları vardı; hiçbir müşteri isteği pod'a ulaşmıyordu.

### 3. Ingress Yönlendirme Kontrolü
```bash
kubectl describe ingress payment-ingress -n prod-payments
```
* **Bulgu:** Ingress kuralı trafiği doğru şekilde `payment-api-svc:80` servisine ve arkasındaki `8080` portlu endpoint'lere aktarıyordu.

---

## 🎯 Kök Neden (Root Cause)
* **Port Uyuşmazlığı (`TargetPort` vs. Uygulama Portu):** Uygulama yeni sürümde `9090` portundan hizmet vermeye başlamış ve Kubernetes sağlık kontrolleri (`readinessProbe` / `livenessProbe`) de `9090` portuna göre güncellenmişti.
* Ancak `service.yaml` manifestosundaki `targetPort: 8080` değeri güncellenmesi unutulduğu için:
  * Sağlık kontrolleri başarılı geçti ve Grafana `3/3 Ready` gösterdi.
  * Müşteri trafiği ise boşta olan `8080` portuna yönlendirildi ve `Connection Refused` nedeniyle Ingress katmanında **`502 Bad Gateway`** hatası üretildi.

---

## 🛠️ Çözüm (GitOps / ArgoCD Yaklaşımı)
ArgoCD (`selfHeal` aktif) kullanılan bir ortamda canlıda `kubectl edit svc` ile manuel değişiklik yapmak **anti-pattern**'dir; ArgoCD değişikliği anında geri alır.

1. **Acil Kurtarma (Rollback):** Kesintiyi saniyeler içinde durdurmak için ArgoCD arayüzünden veya `git revert` ile bir önceki sağlıklı sürüm olan `v2.3.x`'e dönüldü.
2. **Kalıcı Düzeltme (Git PR):** Git deposundaki `service.yaml` dosyasında `targetPort: 9090` olarak güncellendi (veya uygulama portu tekrar `8080`'e çekildi) ve ArgoCD'nin değişikliği senkronize etmesi sağlandı.

### 💡 Çıkarılan Dersler (Action Items)
* CI/CD pipeline'ına (veya PR kontrol listesine) `Deployment` container portları ile `Service` `targetPort` değerlerinin tutarlılığını doğrulayan statik manifesto kontrolü (ör. `kube-linter` / `conftest`) eklenmeli.


# 🚨 Incident #02: Raporlama Servisi Her Saat Başı Kendini Kapatıyor (`OOMKilled`)

## 📋 Olay Özeti (Belirtiler)
* **Alarm:** `[WARNING] report-worker High Pod Restart Count (Son 3 saatte 6 restart)`
* **Ortam:** Production Kubernetes (`prod-analytics` namespace)
* **Bağlam:** Büyük veri raporlarını PDF'e çeviren `report-worker` pod'u, yoğun rapor oluşturma isteklerinde aniden yeniden başlıyor ve kullanıcıların indirme işlemi yarıda kesiliyor.
* **Çelişki:** Yeni bir deployment yapılmadı ve uygulama loglarında hiçbir Python/Java exception veya hata satırı görünmüyor; log akışı bir anda bıçak gibi kesiliyor.

---

## 🔍 Teşhis Adımları ve Kullanılan Komutlar

Uygulama loglarında hata görünmediği için Kubernetes seviyesindeki pod yaşam döngüsü (`Last State`, `Exit Code`) ve ölen container'ın son logları incelendi:

### 1. Pod Durumu ve Restart Sayısı Kontrolü
```bash
kubectl get pods -n prod-analytics
```
* **Bulgu:** `report-worker-6d4b8c9f7-k9p2m` pod'u `Running` durumda ancak son 3 saatte 6 kez yeniden başlamış (`RESTARTS: 6`).

### 2. Pod Detayı ve Kapanma Sebebi (`describe`)
```bash
kubectl describe pod report-worker-6d4b8c9f7-k9p2m -n prod-analytics
```
* **Bulgu:** `Last State: Terminated` altında **`Reason: OOMKilled`** ve **`Exit Code: 137`** tespit edildi. Container kaynak limitleri `limits.memory: 512Mi` olarak tanımlanmış.

### 3. Ölen Container'ın Son Logları (`--previous`)
```bash
kubectl logs report-worker-6d4b8c9f7-k9p2m -n prod-analytics --previous
```
* **Bulgu:** Loglar `450,000` satırlık satış raporunun veritabanından çekilip `Rendering PDF tables in memory...` aşamasına geçtiği saniyede aniden kesiliyor.

---

## 🎯 Kök Neden (Root Cause)
* **Bellek Limitinin Aşılması (`OOMKilled` / `Exit Code 137`):** `report-worker` pod'u 450.000 satırlık veriyi tek seferde belleğe (RAM) yükleyerek PDF üretmeye çalışırken tanımlı `512Mi` bellek limitini aştı.
* **Neden Uygulama Loglarında Hata Yok?** Limit aşıldığı anda devreye uygulama değil, doğrudan **Linux Kernel (OOM Killer)** girdi ve sürece `SIGKILL` (`128 + 9 = 137`) sinyali göndererek fişini anında çekti. Süreç kendini zarifçe kapatıp (`SIGTERM`) hata logu yazma fırsatı bulamadı.

---

## 🛠️ Çözüm

### Kısa Vadeli Çözüm (GitOps / Kubernetes)
1. Grafana/Prometheus bellek grafikleri (veya `kubectl top pod -n prod-analytics`) incelenerek yoğun rapor anındaki gerçekçi bellek ihtiyacı belirlendi.
2. Git deposundaki `deployment.yaml` dosyasında `requests.memory` ve `limits.memory` değerleri (ör. `1Gi` / `2Gi`) güncellenip PR açıldı; ArgoCD değişikliği otomatik olarak senkronize etti. *(Not: GitOps olmayan manuel ortamlarda `kubectl apply -f deployment.yaml` kullanılır).*

### Uzun Vadeli Çözüm (Kod ve Mimari Optimizasyon)
* **Streaming / Chunking:** Tüm veri setini tek seferde RAM'e çekmek yerine parça parça (ör. 10.000'er satırlık bloklar halinde) okuyup diske/PDF'e yazacak şekilde kod iyileştirmesi planlandı.
* **Asenkron İş Kuyruğu:** Ağır raporlama işlerinin ana servislerden izole edilip kuyruk (RabbitMQ/Kafka) tabanlı ölçeklenebilir worker'lar veya Kubernetes `Job` yapısıyla çalıştırılması hedeflendi.


# 🚨 Incident #03: Yeni Taşınan Sipariş Servisi Stok Servisine Ulaşamıyor (`NetworkPolicy` Engeli)

## 📋 Olay Özeti (Belirtiler)
* **Alarm:** `[CRITICAL] order-service Checkout Failure Rate: %100`
* **Ortam:** Production Kubernetes (`prod-orders` ve `prod-inventory` namespace'leri)
* **Bağlam:** Güvenlik ve izolasyon amacıyla `order-service` uygulaması `default` namespace'inden yeni oluşturulan `prod-orders` namespace'ine taşındı. Pod'lar `Running` durumda olmasına rağmen müşteriler sipariş oluştururken `500 Internal Server Error` almaya başladı.
* **Çelişki:** Kodda hiçbir değişiklik yapılmadı ve hedef servis olan `inventory-service` (`prod-inventory` namespace'inde) `2/2 Running` ve tamamen sağlıklı durumdaydı.

---

## 🔍 Teşhis Adımları ve Kullanılan Komutlar

Servisin yeni namespace'e taşınması sonrası ağ izinleri ve uygulama logları incelendi *(Not: `kubectl get all` komutu `NetworkPolicy`, `ConfigMap` ve `Secret` objelerini listelemez; bu nedenle ağ politikaları doğrudan sorgulandı)*:

### 1. Uygulama Loglarının İncelenmesi
```bash
kubectl logs order-service-5c8d7f9b-m4n2x -n prod-orders
```
* **Bulgu:** `order-service`, `http://inventory-service.prod-inventory.svc.cluster.local:8080/api/stock` adresine istek atıyor ancak 5 saniye sonra **`ConnectTimeoutError`** (zaman aşımı) alarak `500` dönüyor.

### 2. Ağ Politikalarının (`NetworkPolicy`) Kontrolü
```bash
kubectl get netpol -n prod-orders
kubectl get netpol -n prod-inventory
```
* **Bulgu:** `prod-inventory` namespace'inde `allow-order-service` isimli bir `NetworkPolicy` objesi mevcut.

### 3. Ağ Politikası Detaylarının İncelenmesi
```bash
kubectl describe netpol allow-order-service -n prod-inventory
```
* **Bulgu:** `allow-order-service` politikası, `inventory-service` pod'larına `8080/TCP` portundan gelen (`Ingress` yönlü) trafiğe yalnızca **`NamespaceSelector: kubernetes.io/metadata.name=default`** ve `PodSelector: app=order-service` etiketine sahip pod'lardan izin veriyor.

---

## 🎯 Kök Neden (Root Cause)
* **Eski Namespace'e Bağlı `NetworkPolicy`:** `inventory-service` önündeki güvenlik duvarı kuralı (`NetworkPolicy`), yalnızca eski `default` namespace'inden gelen isteklere izin vermeye devam ediyordu.
* **Neden `Connection Refused` Değil de `Timeout`?** Kubernetes `NetworkPolicy` kuralları, izin verilmeyen kaynaklardan gelen paketleri reddetmek (RST) yerine sessizce düşürür (**DROP**). Paketlere yanıt dönmediği için istemci (`order-service`) 5 saniye bekleyip `ConnectTimeoutError` hatası üretti.

---

## 🛠️ Çözüm (GitOps / ArgoCD Yaklaşımı)
1. **Manifesto Güncellemesi (Git -> Cluster):** Git deposundaki `prod-inventory` dizininde bulunan `networkpolicy.yaml` dosyasında `namespaceSelector` değeri güncellenip PR açıldı:
   ```yaml
   namespaceSelector:
     matchLabels:
       kubernetes.io/metadata.name: prod-orders
   ```
2. **ArgoCD Senkronizasyonu:** ArgoCD değişikliği Git'ten çekip (Pull) kümeye uyguladı. *(Not: Manuel `kubectl apply` yapılmaz; aksi halde ArgoCD `OutOfSync` olur ve `selfHeal` açıksa değişikliği geri alır).*
3. **Restart Gerekmedi:** `NetworkPolicy` kuralları CNI (ağ katmanı) üzerinde anında devreye girdiği için pod'ları yeniden başlatmaya (`rollout restart`) gerek kalmadan trafik akışı normale döndü.

### 💡 Çıkarılan Dersler (Action Items)
* Namespace taşıma işlemlerinden önce, taşınacak servisin iletişim kurduğu tüm hedef namespace'lerdeki `NetworkPolicy` ve `RBAC` kuralları bağımlılık kontrol listesine (checklist) eklenmeli.


# 🚨 Incident #04: Yeni Deployment Pod'ları `Pending` Durumunda Takılı Kaldı, Mevcutlar `Evicted` Oluyor (`DiskPressure`)

## 📋 Olay Özeti (Belirtiler)
* **Alarm:** `[CRITICAL] worker-node-02 Pod Evictions Detected & New Deployments Stuck in Pending`
* **Ortam:** Production Kubernetes (3 Worker Node'lu Cluster, `prod-core` namespace)
* **Bağlam:** Rutin güncellemeler sırasında yeni pod'lar (`checkout-api`) `Pending` durumunda takılı kalıyor; `worker-node-02` üzerinde çalışan mevcut sağlıklı pod'lar (`search-indexer`, `notification-svc`) ise aniden `Evicted` (tahliye edildi) durumuna düşüyor.
* **Çelişki:** Grafana metriklerine göre tüm node'larda CPU kullanımı `%30`, RAM kullanımı `%45` civarında (CPU ve RAM fazlasıyla boş).

---

## 🔍 Teşhis Adımları ve Kullanılan Komutlar

CPU ve RAM kullanımı düşük olduğu için sorun node seviyesindeki diğer kaynaklara (`Disk`, `PID`, `Taint`) yönlendirilerek incelendi:

### 1. Pod Durumlarının ve Node Dağılımının Kontrolü
```bash
kubectl get pods -o wide -n prod-core
```
* **Bulgu:** `checkout-api` `Pending` durumda (`NODE: <none>`), `worker-node-02` üzerindeki iki pod ise `Evicted` durumda.

### 2. Pending ve Evicted Pod Detaylarının İncelenmesi
```bash
kubectl describe pod checkout-api-6b9d8f7c-p2k9m -n prod-core
kubectl describe pod search-indexer-5f8a2b1c-x9q4l -n prod-core
```
* **Bulgu (`Pending`):** `0/3 nodes are available: 1 node(s) had untolerated taint {node.kubernetes.io/disk-pressure: }, 2 node(s) didn't match pod anti-affinity rules.`
* **Bulgu (`Evicted`):** `The node was low on resource: ephemeral-storage. Threshold quantity: 10Gi, available: 4.2Gi.`

### 3. Sorunlu Node'un İncelenmesi
```bash
kubectl describe node worker-node-02
```
* **Bulgu:** `Conditions` altında **`DiskPressure: True`**, `Taints` altında ise **`node.kubernetes.io/disk-pressure:NoSchedule`** tespit edildi. Kubelet `EvictionThresholdMet` uyarısı vererek yer açmak için pod'ları tahliye etmeye başlamış.

---

## 🎯 Kök Neden (Root Cause)
* **Node Disk Doluluğu (`ephemeral-storage`):** Sorun tek bir container'ın kotası değil, doğrudan `worker-node-02` sunucusunun kendi diskinin dolmasıdır.
* Kubelet, node üzerindeki boş disk alanı `10Gi` eşiğinin altına (`4.2Gi`) düştüğü için sunucuya otomatik olarak `disk-pressure:NoSchedule` taint'i bastı (yeni pod'ların gelmesini engelledi) ve yer açmak için mevcut pod'ları `Evicted` ederek tahliye etti. *(Not: Pod YAML'ında `ephemeral-storage` artırmak disk alanı yaratmaz; fiziksel/sanal node diskinde yer açılması gerekir).*

---

## 🛠️ Çözüm

### Acil Müdahale (Node Seviyesinde Linux & Containerd Temizliği)
1. Sorunlu node'a SSH ile bağlanılarak diski neyin doldurduğu tespit edildi:
   ```bash
   ssh user@worker-node-02
   df -h
   du -sh /var/log/* /var/lib/containerd/* | sort -hr | head -n 10
   ```
2. Kullanılmayan eski container imajları ve şişmiş log dosyaları temizlendi:
   ```bash
   crictl rmi --prune
   ```
3. Boş disk alanı `10Gi` eşiğinin üzerine çıktığında kubelet `DiskPressure` durumunu ve `NoSchedule` taint'ini otomatik olarak kaldırdı; `Pending` bekleyen `checkout-api` pod'u kendiliğinden ayağa kalktı. Eski `Evicted` pod kalıntıları temizlendi.

### Uzun Vadeli Önlemler
* **Proaktif Alarm:** Prometheus/Grafana üzerinde node disk kullanımı `%80`'i geçtiğinde uyarı verecek `NodeDiskRunningFull` alarmı tanımlandı.
* **Kubelet Garbage Collection & Log Rotation:** `containerLogMaxSize` ve `imageGCHighThresholdPercent` değerleri yapılandırıldı.
* **Pod Bazlı Limitler:** Tek bir hatalı pod'un tüm node diskini doldurmasını engellemek için Deployment YAML'larına `limits.ephemeral-storage` eklendi.


# 🚨 Incident #05: Yeni Sürüm Sürekli Kapanıp Açılıyor Ama Loglarda Hata Yok (`LivenessProbe` / `Exit Code 143`)

## 📋 Olay Özeti (Belirtiler)
* **Alarm:** `[CRITICAL] auth-service in CrashLoopBackOff (prod-auth namespace)`
* **Ortam:** Production Kubernetes (`prod-auth` namespace)
* **Bağlam:** Yeni şifreleme kütüphanesi ve önbellek (cache) ısınma adımı eklenen `v3.1.0` sürümü canlıya alındı. Yeni pod'lar `Ready` durumuna geçemeden her ~25 saniyede bir kapanıp yeniden başlıyor ve `CrashLoopBackOff` durumuna düşüyor.
* **Çelişki:** Uygulama local Docker ortamında ~35–40 saniyede sorunsuz açılıyor. Grafana metriklerine göre RAM kullanımı limitin yarısında (`OOMKilled` değil) ve uygulama loglarında herhangi bir hata/exception bulunmuyor.

---

## 🔍 Teşhis Adımları ve Kullanılan Komutlar

Pod'un açılış sürecinde neden sonlandırıldığını doğrulamak için pod detayları ve ölen container'ın son logları incelendi:

### 1. Pod Detayı, Probe Ayarları ve Kapanma Sebebi (`describe`)
```bash
kubectl describe pod auth-service-8f9c2d1a-t7k4x -n prod-auth
```
* **Bulgu:**
  * `Last State: Terminated`, `Reason: Error`, **`Exit Code: 143`** (`SIGTERM`).
  * `Liveness: http-get http://:8080/healthz delay=10s timeout=1s period=5s #success=1 #failure=3`
  * `Events` altında `Liveness probe failed ... connection refused` ve `Killing: Container auth-service failed liveness probe, will be restarted` kayıtları tespit edildi.

### 2. Ölen Container'ın Son Logları (`--previous`)
```bash
kubectl logs auth-service-8f9c2d1a-t7k4x -n prod-auth --previous
```
* **Bulgu:** Uygulama tam `Warming up session cache (50% complete)...` aşamasındayken 25. saniyede `Received SIGTERM signal. Shutting down gracefully...` yazıp kapanmış.

---

## 🎯 Kök Neden (Root Cause)
* **Erken Tetiklenen `livenessProbe`:** `auth-service` yeni sürümle birlikte açılışta 35–40 saniye sürüyor. Ancak mevcut `livenessProbe` ayarları pod'a yalnızca **25 saniye** tanıyor:
  $$\text{Toplam Süre} = \text{initialDelaySeconds } (10\text{s}) + (\text{periodSeconds } (5\text{s}) \times \text{failureThreshold } (3)) = 25\text{s}$$
* **Exit Code 143 (`SIGTERM`):** 25. saniyede 3. kez üst üste `connection refused` alan kubelet, uygulamanın kilitlendiğini varsayarak container'a `SIGTERM` (`128 + 15 = 143`) gönderip yeniden başlattı.

---

## 🛠️ Çözüm (GitOps / Kubernetes)
Sadece `livenessProbe.initialDelaySeconds` değerini uzatmak, uygulama açıldıktan sonra oluşabilecek gerçek donmaların geç fark edilmesine yol açar. Bunun yerine yavaş açılan uygulamalar için tasarlanan **`startupProbe`** eklendi.

Git deposundaki `deployment.yaml` dosyası güncellenip ArgoCD ile senkronize edildi:

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 12   # 12 başarısız deneme x 5s = Açılış için en fazla 60 saniye tanır
  periodSeconds: 5
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 5       # Uygulama açıldıktan sonra her 5 saniyede bir kontrol eder
  failureThreshold: 3
```

### 📐 Optimum `failureThreshold` Değeri Nasıl Belirlenir? (Neden `12`?)
`failureThreshold` saniye değil, **izin verilen başarısız deneme sayısını (adet)** ifade eder. Uygulamaya tanınan toplam açılış süresi şu formülle hesaplanır:

$$\text{Maksimum Açılış Süresi} = \text{periodSeconds} \times \text{failureThreshold}$$

Bu vakada `12` değerine şu 4 adımlık pratik yöntemle ulaşıldı:
1. **En Kötü Senaryo Ölçümü:** Uygulamanın yoğun yük veya soğuk başlangıç (cold start) altındaki en uzun açılış süresi ölçülür (örneğimizde **35–40 saniye**).
2. **%50 Güvenlik Payı (Buffer) Ekleme:** Production ortamındaki olası CPU sıkışması veya veritabanı gecikmeleri için en kötü sürenin üzerine %50 pay eklenir: $40\text{ sn} \times 1.5 = \mathbf{60\text{ saniye}}$.
3. **`periodSeconds` Seçimi:** Uygulama açıldığında Kubernetes'in bunu hızlıca fark edip trafiği (`readinessProbe`) açması için kontrol aralığı **5 saniye** (veya en fazla 10 saniye) seçilir.
4. **Eşik Hesabı:** $60\text{ sn} \div 5\text{ sn} = \mathbf{12}$ deneme.

*(Not: `failureThreshold` değerini gereksiz yere çok yüksek —örneğin `100`— vermek önerilmez. Yanlış DB şifresi gibi gerçek bir açılış hatasında Kubernetes'in bunu fark edip pod'u yeniden başlatması veya `CrashLoopBackOff` alarmının düşmesi 8+ dakika gecikir).*

---

### 💡 Çıkarılan Dersler (Action Items)
* Açılış süresi değişken veya uzun (cache ısınması, migration, JVM/Spring Boot vb.) servislerde `livenessProbe` gecikmesini şişirmek yerine mutlaka `startupProbe` kullanılmalı.
* `startupProbe` toleransı, uygulamanın en kötü normal açılış süresine **%50 güvenlik payı** eklenerek hesaplanmalı.


# 📚 Gerçek Hayat Post-Mortem Özeti (Endüstri Kesintileri ve Çıkarılan Dersler)

Kaynak: [danluu/post-mortems](https://github.com/danluu/post-mortems)

Büyük teknoloji firmalarının yaşadığı kritik üretim (production) kesintilerinin kök nedenleri, çözüm yaklaşımları ve DevOps yaşam döngüsündeki yerleri aşağıda özetlenmiştir.

---

## 📊 Kritik Kesintiler Tablosu

| Firma Adı | Problem Türü | Problem Açıklaması | Problemin Çözümü | DevOps Hayat Döngüsündeki Yeri |
| :--- | :--- | :--- | :--- | :--- |
| **GitLab (2017)** | İnsan Hatası & Yedekleme Başarısızlığı | Yoğun yük altındaki replikasyon sorununu çözen mühendis, yanlışlıkla staging yerine production PostgreSQL veritabanını (`rm -rf`) sildi. Sistemdeki 5 farklı yedekleme mekanizmasının da çalışmadığı ortaya çıktı. | 6 saat öncesine ait LVM disk snapshot'ından veri kurtarıldı. Düzenli yedek geri yükleme (restore) testleri zorunlu hale getirildi ve ortam bazlı terminal korumaları eklendi. | **Operate** (Operasyon) & **Monitor** (Yedekleme/İzleme) |
| **AWS S3 (2017)** | İnsan Hatası (Typo) & Otomasyon Güvenliği | US-EAST-1 bölgesinde bakım için küçük bir alt sistemi kapatmak isteyen mühendis, komutta yazım hatası yaparak beklenenden çok daha fazla S3 sunucusunu kapattı. Sistemin yeniden açılması saatler sürdü. | Bakım aracına tek seferde kapasitenin belirli bir yüzdesinden fazlasını kapatmayı engelleyen güvenlik sınırları (safeguards) eklendi; büyük sistemler küçük hücrelere (cells) bölündü. | **Operate** (Operasyon) |
| **Cloudflare (2019)** | Konfigürasyon / Kötü Regex (ReDoS) | WAF (Web Application Firewall) kurallarına eklenen hatalı bir Regular Expression, dünya genelindeki tüm Cloudflare sunucularında CPU kullanımını %100'e çıkararak 27 dakikalık global kesintiye yol açtı. | Hatalı WAF kuralı geri alındı (rollback). Kuralların tek seferde tüm dünyaya değil aşamalı (canary/staged rollout) dağıtılması ve doğrusal zamanlı regex motoruna geçilmesi sağlandı. | **Test** & **Release / Deploy** (Dağıtım) |
| **GitHub (2018)** | Ağ Bölünmesi (Network Partition) & Split-Brain | ABD Doğu ve Batı veri merkezleri arasındaki fiber bağlantıda 43 saniyelik kopma yaşandı. Otomatik failover aracı, Batı kıyısındaki MySQL sunucularını yanlışlıkla Primary yaparak veri ayrışmasına (split-brain) ve 24 saatlik kısmi kesintiye yol açtı. | Veri kaybını önlemek için yazma işlemleri durduruldu, veritabanları binary loglardan birleştirildi. Failover aracı (Orchestrator) veri merkezleri arası otomatik geçiş yapmayacak şekilde sınırlandırıldı. | **Operate** (Operasyon) & **Infrastructure** (Altyapı) |
| **Facebook / Meta (2021)** | Ağ / BGP & DNS Konfigürasyon Hatası | Backbone router'larında çalıştırılan rutin bakım komutu, tüm veri merkezlerinin dış dünyaya olan BGP rotalarını sildi. DNS erişilemez olunca platform 6 saat boyunca internetten silindi; mühendisler iç araçlara ve kartlı kapılara bile erişemedi. | Fiziksel olarak veri merkezlerine gidilip konsol üzerinden router'lar sıfırlandı. BGP değişikliklerini canlıya almadan önce simüle eden ve kritik kesintileri durduran denetim araçları güçlendirildi. | **Operate** (Operasyon) & **Deploy** (Konfigürasyon) |
| **Knight Capital (2012)** | Manuel Dağıtım Hatası & Ölü Kod (Dead Code) | Yeni borsa yazılımı 8 sunucudan sadece 7'sine manuel olarak yüklendi. 8. sunucuda unutulan eski bir test kodu tetiklenerek 45 dakikada 440 milyon dolar zarar ettirdi. | Sistem durdurulup eski kod temizlendi. Manuel dağıtım yerine tam otomatik CI/CD, eski feature flag'lerin/ölü kodların temizlenmesi ve otomatik anomali durdurucular (circuit breaker) benimsendi. | **Deploy** (Dağıtım) & **Code / Build** |
| **Fastly (2021)** | Yazılım Hatası (Edge Case Bug) | Bir müşterinin yaptığı geçerli bir konfigürasyon değişikliği, Fastly'nin 1 ay önce dağıttığı yazılım güncellemesindeki gizli bir hatayı tetikledi ve global CDN ağının %85'ini 49 dakika çökertti. | Hatalı konfigürasyon tespit edilip devre dışı bırakıldı ve yama yayınlandı. Müşteri konfigürasyonlarının global ağı etkilemesini önleyecek izolasyon ve test süreçleri eklendi. | **Test** & **Release** (Sürüm Yönetimi) |
| **Google Cloud (2019)** | Konfigürasyon Değişikliği & Zincirleme Çöküş | Fiziksel sunucu bakımı için yapılan bir ağ konfigürasyon değişikliği, beklenenden çok daha fazla sunucunun ağ bağlantısını kesti. Kalan trafik diğer sunuculara binince zincirleme tıkanıklık (cascading failure) oluştu. | Hatalı konfigürasyon geri alındı ve trafik manuel dengelendi. Otomatik ağ yönetim araçlarının etki alanı sınırlandırıldı ve aşamalı dağıtım (progressive rollout) zorunlu kılındı. | **Operate** (Operasyon) & **Release** (Değişiklik Yönetimi) |
| **Slack (2021)** | Otomatik Ölçekleme & Ağ Tıkanıklığı | Tatil sonrası ilk iş gününde kullanıcı trafiği beklenenden hızlı arttı. AWS Transit Gateway ve yeni açılan sunucular arasındaki ağ bağlantı limitleri doldu; paket kayıplarıyla sistem saatlerce erişilemez oldu. | Yeni sunucu ekleme hızı dengelendi, AWS Transit Gateway yönlendirmeleri optimize edildi ve ani trafik artışlarına karşı kapasite tamponu (headroom) artırıldı. | **Operate** (Ölçekleme) & **Monitor** (Kapasite Planlama) |
| **Amazon DynamoDB (2015)** | Yeniden Deneme Fırtınası (Retry Storm) | Kısa süreli ağ kesintisi sonrası depolama sunucuları, metaveri (metadata) sunucularından aynı anda yoğun veri çekmeye başladı. Yavaşlayan sunuculara sürekli tekrar istek (retry) atılınca kendi kendini besleyen bir çöküş oluştu. | Metaveri sunucularına kapasite eklendi. İstemci tarafında *exponential backoff + jitter* (artan bekleme süresi ve rastgele gecikme) mekanizması güçlendirildi. | **Code / Design** (Mimari) & **Operate** (Operasyon) |
| **Spotify (2020)** | TLS Sertifika Süresinin Dolması | Kritik bir iç API/proxy servisinin TLS/SSL sertifikasının süresi doldu. Otomatik yenileme mekanizması sessizce başarısız olduğu için uygulama dünya genelinde yaklaşık 1 saat erişilemez oldu. | Sertifika acil olarak yenilendi. Sertifika bitiş süreleri ve yenileme süreçleri için proaktif izleme ve uyarı (alerting) kuralları eklendi. | **Monitor** (İzleme) & **Operate** (Operasyon) |
| **Microsoft Azure (2018)** | Fiziksel Altyapı & Gizli Bölgesel Bağımlılık | Teksas veri merkezinde yıldırım düşmesiyle soğutma sistemi kapandı ve sunucular aşırı ısınmadan durdu. Global çalışan Azure Active Directory'nin bu tek bölgeye gizli bağımlılığı olduğu ortaya çıktı. | Kritik servisler diğer bölgelere (failover) taşındı. "Tek bölgeye gizli bağımlılık" (hidden dependency) riskini yakalamak için düzenli felaket kurtarma (DR) tatbikatları başlatıldı. | **Plan / Design** (Mimari) & **Operate** (Felaket Kurtarma) |

---

## 💡 Çıkarılan 5 Altın Ders (Ortak Örüntüler)

1. **Test Edilmeyen Yedek, Yedek Değildir:** GitLab vakasında olduğu gibi yedek almak yetmez; düzenli olarak o yedekten geri dönüş (**restore**) tatbikatı yapılmalıdır.
2. **Değişiklikleri Asla Tek Seferde Her Yere Yayma (Blast Radius):** Cloudflare, Google Cloud ve Facebook kesintilerinin ortak noktası, tek bir konfigürasyon değişikliğinin aynı anda tüm global filoya uygulanmasıdır. **Canary / Staged Rollout** hayat kurtarır.
3. **İnsan Hatasını Yasaklamak Yerine Sistemle Engelle (Safeguards):** AWS S3 ve GitLab vakaları gösterir ki mühendisler mutlaka typo yapacaktır. Çözüm "daha dikkatli ol" demek değil, tehlikeli komutlara onay ve limit mekanizması koymaktır.
4. **Manuel Dağıtım Saatli Bombadır:** Knight Capital'in 45 dakikada batma sebebi, 8 sunucudan 1'inin manuel güncellenmesinin unutulmasıdır. **Otomatik CI/CD ve GitOps** bu yüzden vazgeçilmezdir.
5. **İzleme Araçları Bağımsız Olmalıdır:** Facebook vakasında şirket kendi ağı çöktüğü için kendi izleme ve kurtarma araçlarına da erişemedi. Kritik kurtarma kanalları (**out-of-band access**) ana üretim sisteminden izole olmalıdır.
