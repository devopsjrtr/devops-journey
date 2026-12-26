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
