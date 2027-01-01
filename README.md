# 🚀 DevOps Yolculuğu: 0'dan Cloud & Kubernetes'e

Bu repo, kişisel Devops çalışmalarıma ait tüm teorik notları, cheatsheet'leri ve hands-on uygulamaları içerir.

> 💡 **Not:** Dokümantasyon, her gün yapılan pratikler ve otomasyon script'leri ile düzenli olarak güncellenmektedir.

---

## 🗺️ Çalışma Yol Haritası

- [x] **Aşama 1: Linux Temelleri & Containerization**
  - [x] Day 1: Linux Sistem Yönetimi, Yetkilendirme & Monitoring Scripti
  - [x] Day 2: Docker Engine Kurulumu & Container Yaşam Döngüsü
  - [x] Day 3: Dockerfile Yazımı, Multi-Stage Build Mantığı
  - [x] Day 4: Port Mapping & Container Networking
  - [x] Day 5: Docker Volume & Persistence Structure
  - [x] Day 6: Docker Compose & Compose Yaml Oluşturma
- [x] **Aşama 2: CI/CD Pipeline Otomasyonu (Jenkins & SonarQube & Nexus)**
  - [x] Day 7: Docker Container'a Jenkins & SonarQube Kurulumu
  - [X] Day 8: Jenkins & SonarQube İletişimini Kurma ve Pipeline Oluşturma
  - [X] Day 8-2: Dosyaların Github'dan alındığı Pipeline Senaryosu
  - [X] Day-9: Derleme Dosyalarının(Artifact) Nexus'a Deploy Edilmesi
  - [X] Day-10: Nexus'tan Canlıya Güncel Sürüm Etiketli Ürünün Yayımlanması
  - [X] Day-10-2: Github Webhook Eklenmesi, Ayarları ve Otomatik Derleme Tetiklenmesi
  - [X] Day 10-3: ChatOps (Slack Entegrasyonu) ve Sunucu Performans İyileştirmeleri
- [X] **Aşama 3: Infrastructure as Code (Terraform & Ansible)**
  - [X] Day 11: Infrastructure as Code (IaC) Dünyasına Giriş - Terraform Temelleri
  - [X] Day 12: Terraform'da Değişkenler, Çıktılar ve Otomatik Kurulum (User Data)
  - [X] Day 13: Configuration Management - Ansible ve Terraform Entegrasyonu
  - [X] Day-11-13 Local - Terraform, Ansible Kurulum ve Entegrasyonlarının Yerelde Yapılması
  - [X] Day 14: Orchestration - Kubernetes Temelleri ve Cluster Kurulumu
  - [X] Day 15: Orchestration - Kubernetes Deployment ve ReplicaSet Mimarisi
- [ ] **Aşama 4: Orchestration (Kubernetes & Helm)**
  - [X] Day 16: Orchestration - Helm (Kubernetes Paket Yöneticisi)
  - [X] Day 17: Orchestration - Kubernetes Ingress ve Ağ Yönetimi (Path-Based Routing)
  - [X] Day-18: Orchestration - Kubernetes ConfigMap ve Secrets (Yapılandırma ve Şifre Yönetimi)
  - [X] Day-19: Orchestration - Kubernetes Kalıcı Depolama (Persistent Volume & PVC)
  - [X] Day-20: Orchestration - Kubernetes Namespaces ve Resource Limits (İzole Ortamlar ve Kaynak Yönetimi)
  - [X] Day-21: Orchestration - Kubernetes Liveness ve Readiness Probes (Sağlık Kontrolleri)
  - [X] Day-22: AWS EKS Kurulumu, IAM Yapılandırması, Node Group ve FinOps (Maliyet Yönetimi)
- [X] **Aşama 5: CI/CD Pipeline Otomasyonu - 2 (Pull Tabanlı GitOps)**
	- [X] Day-23: ArgoCD Kurulumu ve GitOps Mimarisine Giriş
 	- [X] Day 24: İlk GitOps Deployment'ı ve Jenkins-ArgoCD Entegrasyonu
- [X] **Aşama 6: İzleme ve Loglama(Kayıt Günlüğü Tutma)**
	- [X] Day 25: İzleme ve Loglama Ortamının Kurulumu ve Gösterimi
---

## 📅 Day 1: Linux Temelleri & Sistem Yönetimi

> 🎯 **Günün Amacı:** Linux ortamında terminal hakimiyeti kazanmak, dosya/yetki mantığını kavramak ve sistem kaynaklarını izleyen otomasyon script'ini yazmak.

### 📚 Özet Ders Notu

DevOps ekosisteminde sunucuların %90'ından fazlası Linux tabanlıdır. Konfigürasyon yönetiminden DevOps'a geçerken temel zihniyet değişimi şudur: **Sistemler arayüzden değil, kodla (Bash/Python) ve CLI komutlarıyla yönetilir.**

#### 1. Dosya Sistemi ve İzinler (`chmod` / `chown`)
Linux'ta her şey bir dosyadır. Yetkiler 3 ana grupta incelenir:
* **U**ser (Kullanıcı)
* **G**roup (Grup)
* **O**ther (Diğerleri)

Okuma ($4$), Yazma ($2$), Çalıştırma ($1$) değerleriyle ifade edilir.

* `chmod 755 script.sh` $\rightarrow$ Sahibi her şeyi yapar ($7$), diğerleri okur ve çalıştırır ($5$).
* `chmod 600 id_rsa` $\rightarrow$ Sadece sahibi okur/yazar ($6$). SSH anahtarları için güvenlik standardıdır.

#### 2. Network ve Port Dinleme
Bir servisin (Docker, Nginx, Jenkins vb.) ayakta olup olmadığını anlamak için portlarını kontrol ederiz:
* `ss -tulpn` veya `netstat -tulpn` komutu hangi portun hangi işlem (PID) tarafından dinlendiğini söyler.

---

### 🛠️ Quick Cheatsheet: En Çok Kullanılan Linux Komutları

| Komut | Açıklama | DevOps Kullanım Senaryosu |
| :--- | :--- | :--- |
| `mkdir -p devops/app` | İç içe klasör yapısı oluşturur | Proje dizinlerini tek hamlede kurmak için. |
| `chmod +x script.sh` | Dosyaya çalıştırılma yetkisi verir | Bash script'lerini koşturmadan önce şarttır. |
| `chown -R user:group dir` | Klasörün sahibini ve grubunu değiştirir | Docker veya Nginx izin sorunlarını çözmek için. |
| `find . -name "*.log"` | Belirtilen uzantılı dosyaları arar | Log temizliği veya analizlerinde kullanılır. |
| `grep -i "error" app.log` | Metin içinde harf duyarsız arama yapar | Container loglarında hızlı hata ayıklamak için. |
| `df -h` | Disk kullanımını insan formatında ($GB/MB$) gösterir | Disk dolup container'lar patlamasın diye. |
| `free -m` | RAM kullanımını $MB$ cinsinden gösterir | Bellek sızıntılarını tespit etmek için. |
| `curl -Iv localhost:8080` | Belirtilen adrese HTTP isteği atar | Servis canlılığını terminalden doğrulamak için. |

---

### 🧪 Hands-On Lab: Sistem Kontrol Script'i (`sys_check.sh`)

Sistem kaynaklarını ve aktif ağ durumunu kontrol eden Bash script'i:

```bash
#!/bin/bash

echo "=========================================="
echo "    DEV-OPS SİSTEM KONTROL RAPORU         "
echo "=========================================="
echo "Tarih: $(date)"
echo "Kullanıcı: $USER"
echo "------------------------------------------"

echo -e "\n1. DISK KULLANIMI:"
df -h / | awk 'NR==1 || NR==2'

echo -e "\n2. BELLEK (RAM) KULLANIMI (MB):"
free -m

echo -e "\n3. AKTİF NETWORK DİNLENEN PORTLAR:"
ss -tulpn | grep LISTEN || echo "Dinlenen port bulunamadı veya ss yetkisi eksik."

echo "=========================================="
```

#### Script'i Çalıştırma:
```bash
chmod +x day-01/sys_check.sh
./day-01/sys_check.sh
```
---

## 📅 Day 2: Docker Engine Kurulumu & Container Yaşam Döngüsü

> 🎯 **Günün Amacı:** Docker mimarisini anlamak, Ubuntu 24.04 (WSL2) üzerinde Docker Engine kurulumunu tamamlamak ve bir Nginx container'ının tüm yaşam döngüsünü CLI üzerinden yönetmek.

### 📚 Özet Ders Notu

* **Sanal Makine vs Container:** Sanal makineler ayrı işletim sistemleri (Guest OS) çalıştırarak donanım seviyesinde sanallaştırma yaparken, Container'lar Host işletim sisteminin çekirdeğini (Kernel) paylaşarak işletim sistemi seviyesinde izolasyon sağlar.
* **İmaj vs Container:** Image, uygulamanın çalışması için gereken tüm dosyaların salt-okunur (read-only) paket halidir. Container ise bu imajın bellekte çalışan (read-write katmanına sahip) canlı örneğidir.

---

### 🛠️ Quick Cheatsheet: Temel Docker Komutları

| Komut | Açıklama |
| :--- | :--- |
| `docker run -d -p 8080:80 --name web nginx` | Nginx imajından `web` adında, arka planda çalışan container oluşturur. |
| `docker ps` | Sadece aktif çalışan container'ları listeler. |
| `docker ps -a` | Durdurulmuş olanlar dahil tüm container'ları gösterir. |
| `docker logs -f web` | Container loglarını canlı olarak terminale basar. |
| `docker exec -it web bash` | Container içerisinde Shell oturumu açar. |
| `docker rm -f web` | Container'ı durdurur ve sistemden kaldırır. |

---

### 🧪 Hands-On Lab: Nginx Web Sunucusu Dağıtımı

1. **Docker Kurulum Sonu Testi:**
   ```bash
   docker run hello-world
   ```
2. **Nginx Container Çalıştırma & Doğrulama:**
   ```bash
   docker run -d --name my-web-server -p 8080:80 nginx
   curl -I http://localhost:8080
   ```
3. **Temizlik:**
   ```bash
   docker stop my-web-server && docker rm my-web-server
   ```

   ---

## 📅 Day 3: Custom Dockerfile Yazımı & Python App Paketleme

> 🎯 **Günün Amacı:** `Dockerfile` talimatlarını öğrenmek, katman (layer) önbellekleme (cache) mantığını kavrayarak hafif ve optimize edilmiş bir Python/Flask container imajı inşa etmek.

### 📚 Özet Ders Notu

* **Dockerfile Mantığı:** Uygulama kodunun, çalışma zamanı (runtime) bağımlılıklarının ve başlatma komutlarının bildirildiği bildirimsel (declarative) bir yapılandırma dosyasıdır.
* **Build Önbelleği (Cache Optimization):** Docker, değişmeyen komutları önbellekten okur. Sık değişen kod satırları (`COPY . .`) en altlara, bağımlılık kurulumları (`RUN pip install`) üstlere konularak build süreçleri hızlandırılır.

---

### 🛠️ Quick Cheatsheet: Dockerfile Talimatları

| Talimat | İşlevi |
| :--- | :--- |
| `FROM` | Taban işletim sistemi veya runtime imajını seçer. |
| `WORKDIR` | İzleyen komutların çalışacağı dizini belirler. |
| `COPY` | Yerel sistemden dosya/klasör kopyalar. |
| `RUN` | Build anında komut çalıştırır (paket kurulumları vs.). |
| `ENV` | Ortam değişkeni (Environment Variable) tanımlar. |
| `CMD` | Container başladığında çalışacak ana süreci (process) belirler. |

---

### 🧪 Hands-On Lab: Python/Flask Web App Containerization

1. **Dockerfile:**
   ```dockerfile
   FROM python:3.9-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY . .
   ENV APP_VERSION=v1.0
   EXPOSE 5000
   CMD ["python", "app.py"]
   ```

2. **Build & Run Komutları:**
   ```bash
   # İmajı build et
   docker build -t my-python-app:v1.0 .

   # Container'ı çalıştır
   docker run -d --name flask-app -p 5001:5000 my-python-app:v1.0

   # Test et
   curl http://localhost:5001
   ```

---

## 📅 Day 4: Port Mapping & Container Networking

> 🎯 **Günün Amacı:** Container port yönlendirmesini anlamak, Docker ağ tiplerini incelemek ve özel bir bridge ağı (User-Defined Bridge) üzerinde App-Database container iletişimini sağlamak.

### 📚 Özet Ders Notu

* **Port Mapping (`-p HOST:CONTAINER`):** Container'ın dış dünyaya kapatılmış portunu, Host işletim sisteminin belirli bir portuna bağlayarak dış erişime açar.
* **Varsayılan Bridge vs Özel Bridge:** Varsayılan `bridge` ağında container'lar birbirini sadece IP adresi üzerinden bulabilir. `docker network create` ile oluşturulan **Özel Bridge** ağlarında ise gömülü Docker DNS sunucusu sayesinde container'lar **birbirlerine isimleriyle (Container Name)** ulaşabilir.

---

### 🛠️ Quick Cheatsheet: Docker Network Komutları

| Komut | Açıklama |
| :--- | :--- |
| `docker network ls` | Mevcut ağları gösterir. |
| `docker network create <net-name>` | Özel bir izolasyon ağı oluşturur. |
| `docker run --net <net-name>` | Container'ı belirtilen ağda başlatır. |
| `docker network inspect <net-name>` | Ağdaki bağlı cihazları ve IP dağılımlarını listeler. |

---

### 🧪 Hands-On Lab: Python Web App + Redis DB İletişimi

1. **Özel Ağ Oluşturma & Redis Ayağa Kaldırma:**
   ```bash
   docker network create devops-net
   docker run -d --name redis-db --net devops-net redis:alpine
   ```

2. **Web Uygulamasını Bağlama & Test:**
   ```bash
   docker build -t counter-app:v1 .
   docker run -d --name web-app --net devops-net -p 8081:5000 counter-app:v1
   
   # Test (Sayaç her cURL isteğinde artar)
   curl http://localhost:8081
   ```

3. **DNS İletişim Doğrulaması:**
   ```bash
   docker exec -it web-app ping -c 2 redis-db
   ```

---

## 📅 Day 5: Docker Volume & State Persistence

> 🎯 **Günün Amacı:** Container'ların durumsuz (stateless) yapısını kavrayarak, uygulama verilerini veya loglarını Named Volume mekanizması ile container yaşam döngüsünden bağımsız hale getirmek.

### 📚 Özet Ders Notu

* **Ephemeral Nature:** Container'lar geçicidir. `docker rm` komutu çalıştırıldığında container içindeki katmanlarda oluşan tüm veriler kaybolur.
* **Named Volumes:** Docker daemon tarafından yönetilen, silinmeyen ve container'lar arası veri paylaşımını sağlayan en güvenli kalıcı depolama yöntemidir.

#### 💡 Arka Planda Ne Oluyor?

`-v app-log-data:/app/logs` komutunu çalıştırdığında Docker aslında şunu yapar:

1. Linux işletim sisteminde (WSL2 / Ubuntu içerisinde) varsayılan olarak `/var/lib/docker/volumes/app-log-data/_data` şeklinde fiziksel bir klasör oluşturur.
2. Container başlatılırken, container içindeki `/app/logs` dizinini Linux makinandaki bu `_data` dizinine **bağlar (mount eder)**.

**Dolayısıyla;**
* Container içerisinde uygulama `/app/logs/access.log` dosyasına yeni bir satır yazdığında, o dosya anında ve eş zamanlı olarak senin Linux sunucundaki bu fiziksel klasörün içine yazılır.
* Sen `docker rm -f container_adi` diyerek container'ı tamamen silsen dahi, dosya senin Linux makinenin diskinde (`/var/lib/docker/volumes/...`) kalmaya devam eder.
* Yeni bir container açıp aynı volume'u bağladığında, yeni container da doğası gereği bu fiziksel klasörü okumaya başladığı için tüm eski logları hazırda bulur.

---

### 🛠️ Quick Cheatsheet: Volume Komutları

| Komut | Açıklama |
| :--- | :--- |
| `docker volume ls` | Sistemdeki tüm volume'ları listeler. |
| `docker volume create <vol-name>` | Yeni kalıcı alan oluşturur. |
| `docker run -v <vol-name>:<container-path>` | Volume'u container içindeki dizine bağlar. |
| `docker volume inspect <vol-name>` | Volume fiziki konumunu ve bağlamalarını gösterir. |

---

### 🧪 Hands-On Lab: Log Persistence Testi

1. **Named Volume Oluşturma & Container Başlatma:**
   ```bash
   docker volume create app-log-data
   docker run -d --name my-logger -p 8082:5000 -v app-log-data:/app/logs logger-app:v1
   curl http://localhost:8082
   ```

2. **Container Silme & Veri Kalıcılığı Doğrulaması:**
   ```bash
   # Container siliniyor
   docker rm -f my-logger
   
   # Yeni container aynı volume ile ayağa kaldırılıyor
   docker run -d --name my-logger-new -p 8082:5000 -v app-log-data:/app/logs logger-app:v1
   
   # Eski verilerin korunduğu doğrulanıyor
   curl http://localhost:8082
   ```

3. **Diskteki Fiziksel Konum Doğrulaması:**
   ```bash
   docker volume inspect app-log-data --format '{{ .Mountpoint }}'
   sudo ls -l /var/lib/docker/volumes/app-log-data/_data
   ```

---

## 📅 Day 6: Docker Compose Temelleri & Multi-Container Mimari

> 🎯 **Günün Amacı:** `docker-compose.yml` bildirimsel (declarative) dosya formatını öğrenmek; web uygulaması, veritabanı ve kalıcı volume yapısını tek bir komutla orkestre etmeyi pratik etmek.

### 📚 Özet Ders Notu

* **Neden Docker Compose?:** Üretim ortamlarında veya karmaşık sistemlerde onlarca container'ı tek tek `docker run` komutuyla yönetmek yerine, tüm servisleri tek bir `docker-compose.yml` dosyasında tanımlayarak yönetmeyi sağlar.
* **Otomatik Networking:** Compose, dosya içinde tanımlanan tüm servisleri otomatik olarak varsayılan bir izolasyon ağına alır. Servisler birbirlerine IP adresleri yerine servis adlarıyla (`web`, `redis` vb.) ulaşabilir.
* **Bağımlılık Yönetimi (`depends_on`):** Servislerin başlangıç sırasını belirleyerek veritabanı hazır olmadan web uygulamasının ayağa kalkmasını engeller.

---

### 🛠️ Quick Cheatsheet: Docker Compose Komutları

| Komut | Açıklama |
| :--- | :--- |
| `docker compose up -d` | `docker-compose.yml` içindeki tüm servisleri build edip arka planda çalıştırır. |
| `docker compose ps` | Compose ile yönetilen aktif servislerin durumunu listeler. |
| `docker compose logs -f <service_name>` | Belirtilen servisin canlı log akışını takip eder. |
| `docker compose down` | Tüm servisleri ve oluşturulan ağları durdurup temizler. |
| `docker compose down -v` | Servislerle birlikte tanımlı volume'ları da tamamen siler. |

---

### 🧪 Hands-On Lab: Python Web App + Redis DB + Volume Orchestration

1. **`docker-compose.yml` Yapılandırması:**
   ```yaml
   version: '3.8'

   services:
     web:
       build: .
       ports:
         - "8085:5000"
       environment:
         - REDIS_HOST=redis
       depends_on:
         - redis

     redis:
       image: redis:alpine
       ports:
         - "6379:6379"
       volumes:
         - redis-data:/data

   volumes:
     redis-data:
   ```

2. **Orkestrasyon & Doğrulama Komutları:**
   ```bash
   # Sistemleri ayağa kaldır
   docker compose up -d

   # Durum kontrolü
   docker compose ps

   # Test (Sayaç doğrulaması)
   curl http://localhost:8085

   # Temizlik
   docker compose down
   ```

   ---

## 📅 Day 7: Local CI/CD Lab Ortamı Kurulumu (Jenkins & SonarQube)

> 🎯 **Günün Amacı:** Docker Compose ile Jenkins, SonarQube ve PostgreSQL servislerini içeren izole bir yerel CI/CD lab ortamı kurmak.

### 📚 Özet Ders Notu

* **Docker Socket Mounting:** Jenkins container'ının içinde uygulama imajları build edebilmek için Host makinenin `/var/run/docker.sock` dosyası container içine mount edilir.
* **SonarQube & PostgreSQL:** SonarQube analiz sonuçlarını kalıcı olarak saklamak için arkada PostgreSQL veritabanına ihtiyaç duyar.

---

### 🛠️ Quick Cheatsheet: CI/CD Hazırlık Komutları

| Komut / İşlem | Açıklama |
| :--- | :--- |
| `sudo sysctl -w vm.max_map_count=262144` | SonarQube (Elasticsearch) için bellek limitini düzenler. |
| `docker exec -it jenkins cat ...` | Jenkins ilk kurulum şifresini (`initialAdminPassword`) getirir. |

---

### 🧪 Hands-On Lab: Docker Compose ile CI/CD Stack

1. **`docker-compose.yml` Konfigürasyonu:**
   ```yaml
   version: '3.8'

   services:
     jenkins:
       image: jenkins/jenkins:lts-jdk17
       container_name: jenkins
       user: root
       ports:
         - "8080:8080"
       volumes:
         - jenkins-data:/var/jenkins_home
         - /var/run/docker.sock:/var/run/docker.sock
       networks:
         - cicd-net

     sonarqube:
       image: sonarqube:community
       container_name: sonarqube
       ports:
         - "9000:9000"
       environment:
         - SONAR_JDBC_USERNAME=sonar
         - SONAR_JDBC_PASSWORD=sonar
         - SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar
       depends_on:
         - db
       networks:
         - cicd-net

     db:
       image: postgres:15
       container_name: postgres-sonar
       environment:
         - POSTGRES_USER=sonar
         - POSTGRES_PASSWORD=sonar
         - POSTGRES_DB=sonar
       volumes:
         - postgres-data:/var/lib/postgresql/data
       networks:
         - cicd-net

   volumes:
     jenkins-data:
     sonarqube-data:
     postgres-data:

   networks:
     cicd-net:
       name: cicd-net
   ```

2. **Ayağa Kaldırma & Şifre Alma:**
   ```bash
   docker compose up -d
   docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```

# 🚀 Day 8: Jenkins & SonarQube Entegrasyonu ve Dinamik Docker Deployment

Bu laboratuvar çalışmasında, **Jenkins Pipeline** üzerinden uygulama dosyalarını dinamik olarak oluşturan, **SonarQube Statik Kod Analizi** gerçekleştiren ve analiz başarıyla tamamlandıktan sonra uygulamanın **Docker İmajını** derleyip doğrulayan tam kapsamlı bir CI/CD Pipeline(Dağıtım/Entegrasyon Hattı) inşa edilmiştir.

---

## 📁 Proje Dosya Yapısı

- `app.py`: Pipeline tarafından dinamik oluşturulan Python (Flask) web uygulaması
- `requirements.txt`: Projenin Python bağımlılıkları (`flask==3.0.0`)
- `Dockerfile`: Uygulamanın container imaj konfigürasyonu
- `Jenkinsfile`: Tüm CI/CD aşamalarını ve dosya üretimini tanımlayan Groovy pipeline
- `README.md`: Dokümantasyon ve hata çözüm rehberi

---

## 🔄 Pipeline Aşamaları (Stages)

1. **Checkout (Dinamik Dosya Üretimi):** Bir SCM/Git entegrasyonu kullanılmadığı için, pipeline ilk aşamada Jenkins çalışma alanı (`${WORKSPACE}`) içerisinde `app.py`, `requirements.txt` ve `Dockerfile` dosyalarını `cat << 'EOF'` bash komutlarıyla yerel olarak oluşturur.
2. **SonarQube Analysis:** `sonarsource/sonar-scanner-cli` Docker imajı kullanılarak statik kod analizi yapılır. Dinamik oluşturulan yerel workspace dizini container içine haritalandırılır; SCM taraması devre dışı bırakılarak kod analizi tamamlanır.
3. **Build Docker Image:** Analizden başarıyla geçen projenin `my-python-app:latest` adıyla Docker imajı oluşturulur.
4. **Test & Verify:** İmajın sistemde başarıyla derlendiği doğrulanır (`docker images | grep my-python-app`).
5. **Post Actions:** Pipeline başarı/başarısızlık durumlarına göre bilgilendirme logları üretir.

---

## 🛠️ Karşılaşılan Kritik Hatalar ve Çözüm Rehberi (Troubleshooting)

Bu günü tamamlarken gerçek dünya CI/CD pipeline süreçlerinde çok sık karşılaşılan hataları deneyimledik ve çözdük. İlerideki projeler için referans notlar:

### 1. `No such property: SONAR_TOKEN for class: groovy.lang.Binding` Hatası
- **Hatanın Nedeni:** Jenkins Pipeline ortamında bash çift tırnak (`"""`) içinde `${SONAR_TOKEN}` kullanıldığında, Groovy bunu kendi değişkeni sanıp çözümlemeye çalışır; bulamayınca pipeline patlar.
- **Çözüm:** Groovy'nin bu değişkeni bash ortamına bırakması için ters bölü (`\`) ile escape edildi: `\${SONAR_TOKEN}` (veya direkt `withCredentials` ile bash değişkenine aktarıldı).

### 2. `failed to read dockerfile: open Dockerfile: no such file or directory` Hatası
- **Hatanın Nedeni:** Jenkins, bir Docker container'ı içinde yalıtılmış (isolated) bir ortamda çalıştığı için host makinedeki (örneğin WSL2 terminalinde elle oluşturduğumuz) yerel dosyaları göremez; sadece kendi volume alanı olan `${WORKSPACE}` dizinine bakar.
- **Çözüm:** `Jenkinsfile` içerisindeki ilk aşamada (`Checkout`), projenin ihtiyaç duyduğu `app.py`, `requirements.txt` ve `Dockerfile` dosyaları dinamik olarak doğrudan Jenkins'in workspace dizini içerisine yazdırıldı.

### 3. `script.sh.copy: docker: not found` Hatası
- **Hatanın Nedeni:** `jenkins/jenkins:lts` resmi imajının içinde varsayılan olarak Docker CLI aracı bulunmaz.
- **Çözüm:** Container içinden host makinenin Docker socket'ine (`/var/run/docker.sock`) bağlanabilmesi için imaj içine `docker.io` paketi kuruldu (veya özel `Dockerfile.jenkins` ile imaj derlendi).

### 4. SonarQube `WARN: Unable to locate 'report-task.txt'` veya Stage'de X Çıkması
- **Hatanın Nedeni:** Docker ile koşan `sonar-scanner-cli` aracı raporu üretip workspace içine yazmaya çalışırken Jenkins dizin izinlerine takılabilir veya çalışma alanı haritalandırma eksikliğinden dolayı tarama hataları oluşabilir.
- **Çözüm:** 
  1. Pipeline'da tarama öncesi `sh 'chmod -R 777 .'` verilerek yazma/okuma izinleri garantiye alındı.
  2. Scanner'a projenin doğru haritalanması için `-Dsonar.projectBaseDir=/usr/src` ve `-Dsonar.sources=.` parametreleri eklendi.
  3. Proje bir Git reposundan çekilmeyip workspace içinde dinamik oluşturulduğu için SCM (Git) tarayıcısının hata vermesini engellemek adına `-Dsonar.scm.disabled=true` parametresi kullanıldı.

### 5. Bash Script İçinde Yorum Satırından Sonra Command Not Found (Exit code 127)
- **Hatanın Nedeni:** `sh """ docker run ... \ # açıklama \ -Dsonar... """` şeklinde ters slash (`\`) ile alt satıra bağlanan komutların arasına `#` ile yorum yazmak Bash komut zincirini kırar.
- **Çözüm:** Tüm açıklamalar ve yorum satırları bash komut bloğunun içine değil, hemen **üstüne** taşınarak sözdizimi temizlendi.

---

## 🎯 Günün Sonucu & Kazanımlar

- Docker içinde çalışan Jenkins'ten host makine üzerindeki Docker daemon'ın yönetimi öğrenildi (Docker-in-Docker / Socket Binding).
- Kodların dinamik olarak CI/CD ortamında üretilebilmesi ve bağımlılıkların hatasız yönetilmesi sağlandı.
- SonarQube CLI konteynerinin geçici olarak tetiklenip kodları analiz ettikten sonra kendini imha etmesi (`--rm`) başarıyla uygulandı.
- Statik Kod Analizi ve Docker Build adımları uçtan uca otomatikleştirildi.

# 🚀 Day 8-2: Dosyaların Github'dan alındığı Pipeline Senaryosu

## 📄 Alternatif Senaryo: GitHub SCM Tabanlı Jenkinsfile

Dosyaları pipeline içinde dinamik olarak üretmek yerine doğrudan bir **GitHub deposundan (SCM)** çektiğimiz ve **Docker-in-Docker (DinD)** ortamında SonarQube analizi yaptığımız alternatif ve üretime hazır `Jenkinsfile` yapılandırması aşağıdadır:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'python-flask-app'
        DOCKER_IMAGE = 'my-python-app:latest'
        // GitHub reposu içindeki projenin bulunduğu alt klasör yolu
        WORK_DIR = 'day-08/git-stored-version' 
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Kod GitHub deposundan çekildi."
                sh 'ls -la'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    dir("${WORK_DIR}") {
                        withCredentials([string(credentialsId: 'sonar-token', variable: 'MY_SONAR_TOKEN')]) {
                            echo 'SonarQube Statik Kod Analizi Başlatılıyor...'
                            
                            sh 'chmod -R 777 .'
                            
                            // DİKKAT: Docker-in-Docker ortamında volume çakışmasını önlemek için
                            // -v yerine "--volumes-from jenkins" kullanılmıştır.
                            sh """
                                docker run --rm \
                                  --net cicd-net \
                                  -e SONAR_TOKEN="\${MY_SONAR_TOKEN}" \
                                  --volumes-from jenkins \
                                  -w \${WORKSPACE}/${WORK_DIR} \
                                  sonarsource/sonar-scanner-cli \
                                  -Dsonar.host.url=http://sonarqube:9000 \
                                  -Dsonar.projectKey=${APP_NAME} \
                                  -Dsonar.sources=.
                            """
                        }
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir("${WORK_DIR}") {
                    echo 'Docker İmajı Build Ediliyor...'
                    sh 'docker build -t ${DOCKER_IMAGE} .'
                }
            }
        }

        stage('Test & Verify') {
            steps {
                echo 'Uygulama İmajı Doğrulanıyor...'
                sh 'docker images | grep my-python-app'
            }
        }
    }

    post {
        always {
            echo 'Pipeline tamamlandı.'
        }
        success {
            echo 'Tebrikler! Kod GitHub depodan alındı, analiz edildi ve build başarılı.'
        }
        failure {
            echo 'Hata! Pipeline bir adımda başarısız oldu.'
        }
    }
}
```

## 🛠️ Karşılaşılan Kritik Hatalar ve Çözüm Rehberi (Troubleshooting)

Bu günü tamamlarken gerçek dünya CI/CD pipeline süreçlerinde çok sık karşılaşılan hataları deneyimledik ve çözdük. İlerideki projeler için referans notlar:

### 1. `No such property: SONAR_TOKEN for class: groovy.lang.Binding` Hatası
- **Hatanın Nedeni:** Jenkins Pipeline ortamında bash çift tırnak (`"""`) içinde `${SONAR_TOKEN}` kullanıldığında, Groovy bunu kendi değişkeni sanıp çözümlemeye çalışır; bulamayınca pipeline patlar.
- **Çözüm:** Groovy'nin bu değişkeni bash ortamına bırakması için ters bölü (`\`) ile escape edildi: `\${SONAR_TOKEN}` (veya direkt `withCredentials` ile bash değişkenine aktarıldı).

### 2. `failed to read dockerfile: open Dockerfile: no such file or directory` Hatası
- **Hatanın Nedeni:** Jenkins, bir Docker container'ı içinde yalıtılmış (isolated) bir ortamda çalıştığı için host makinedeki (örneğin WSL2 terminalinde elle oluşturduğumuz) yerel dosyaları göremez; sadece kendi volume alanı olan `${WORKSPACE}` dizinine bakar.
- **Çözüm:** `Jenkinsfile` içerisindeki ilk aşamada projenin ihtiyaç duyduğu dosyalar doğrudan Jenkins'in workspace dizinine yazdırıldı veya GitHub üzerinden `dir("${WORK_DIR}")` bloğu ile doğru klasör konumu hedeflendi.

### 3. `script.sh.copy: docker: not found` Hatası
- **Hatanın Nedeni:** `jenkins/jenkins:lts` resmi imajının içinde varsayılan olarak Docker CLI aracı bulunmaz.
- **Çözüm:** Container içinden host makinenin Docker socket'ine (`/var/run/docker.sock`) bağlanabilmesi için imaj içine `docker.io` paketi kuruldu.

### 4. SonarQube `WARN: Unable to locate 'report-task.txt'` veya Stage'de X Çıkması
- **Hatanın Nedeni:** Docker ile koşan `sonar-scanner-cli` aracı raporu üretip workspace içine yazmaya çalışırken Jenkins dizin izinlerine takılabilir.
- **Çözüm:** Pipeline'da tarama öncesi `sh 'chmod -R 777 .'` verilerek yazma/okuma izinleri garantiye alındı.

### 5. Bash Script İçinde Yorum Satırından Sonra Command Not Found (Exit code 127)
- **Hatanın Nedeni:** `sh """ docker run ... \ # açıklama \ -Dsonar... """` şeklinde ters slash (`\`) ile alt satıra bağlanan komutların arasına `#` ile yorum yazmak Bash komut zincirini kırar.
- **Çözüm:** Tüm açıklamalar ve yorum satırları bash komut bloğunun içine değil, hemen **üstüne** taşınarak sözdizimi temizlendi.

### 6. Docker-in-Docker (DinD) ve Named Volume Tuzağı (`0 files indexed` Sorunu)
- **Hatanın Nedeni:** Jenkins bir container olarak çalışırken (`jenkins-home` adında bir Named Volume kullanırken), pipeline içinde `docker run -v ${WORKSPACE}:/usr/src` komutu çalıştırıldığında bu emri Jenkins container'ı değil, `/var/run/docker.sock` üzerinden Host makinedeki Docker Daemon işletir. Host makine kendi Linux dosya sisteminde `/var/jenkins_home/...` yolunu arayıp bulamadığı için oraya **bomboş, sıfır baytlık yeni bir klasör açıp** SonarQube container'ına bağlar. Bu nedenle SonarScanner bomboş klasörü tarar ve sürekli `0 files indexed` (0 dosya indekslendi) hatası verir.
- **Çözüm:** Host dosya yollarını eşlemek yerine Docker'ın **`--volumes-from jenkins`** parametresi kullanılarak, Jenkins container'ına bağlı olan `jenkins-home` named volume'ü doğrudan SonarScanner container'ına aktarıldı. Çalışma dizini ise **`-w ${WORKSPACE}/${WORK_DIR}`** parametresi ile belirtilerek dosya okuma sorunu kökten çözüldü.

---

## 🎯 Günün Sonucu & Kazanımlar

- Docker içinde çalışan Jenkins'ten host makine üzerindeki Docker daemon'ın yönetimi öğrenildi (Docker-in-Docker / Socket Binding).
- Docker-in-Docker mimarilerinde Named Volume paylaşımı (`--volumes-from`) ve çalışma dizini hedeflemesi (`-w`) uygulamalı olarak tecrübe edildi.
- SonarQube CLI konteynerinin geçici olarak tetiklenip kodları analiz ettikten sonra kendini imha etmesi (`--rm`) başarıyla uygulandı.
- Statik Kod Analizi ve Docker Build adımları hem dinamik hem de GitHub SCM tabanlı senaryolarda uçtan uca otomatikleştirildi.

# 🚀 Day 09: Jenkins Pipeline ile Nexus Deployment (Artifact Management)

Bugün, DevOps mimarimizin en kritik parçalarından biri olan **Artifact Management (Paket Yönetimi)** adımını CI/CD altyapımıza entegre ettik. Endüstri standardı **Sonatype Nexus Repository Manager 3** servisini `docker-compose` altyapımıza dahil ettik, özel bir **Docker Hosted Repository (Özel Docker Deposu)** kurduk ve Jenkins Pipeline'ımızı derlenen Docker imajlarını otomatik olarak etiketleyip (`docker tag`) Nexus depomuza gönderecek (`docker push`) şekilde geliştirdik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Artifact Repository Kavramı:** Derlenen uygulamaların (JAR, WAR, Docker İmajları vb.) sunuculara rastgele taşınmak yerine merkezi bir depoda versiyonlanarak saklanmasının önemi.
2. **Nexus Repository Tipi Seçimi:** 
   - `hosted`: Kendi derlediğimiz iç paketleri ve Docker imajlarını barındıran depo tipi.
   - `proxy`: Dış kaynaklardan (Docker Hub vb.) çekilen paketleri önbelleğe alan ayna (mirror) depo tipi.
   - `group`: Hosted ve Proxy depolarını tek URL altında birleştiren depo tipi.
3. **Docker V2 Registry Entegrasyonu:** Nexus üzerinde HTTP portu (`8083`) açarak özel bir Docker Registry tanımlamak ve kimlik doğrulama ayarlarını yapılandırmak.
4. **Pipeline Otomasyonu:** Jenkins üzerinden `withCredentials` bloğu ile Nexus kimlik doğrulaması yapmak, `docker tag` komutu ile imajı uzak depo formatına getirmek ve `docker push` ile yüklemek.

---

## 🏗️ Altyapı Mimarimizin Son Hali

```text
[ GitHub ] --(Checkout)--> [ Jenkins ] --(Statik Analiz)--> [ SonarQube ]
                               |
                        (Docker Build)
                               |
                        [ Local Image ]
                               |
                     (Docker Tag & Push)
                               v
               [ Nexus 3 (Docker Hosted Repo) ]
                         (port: 8083)
```

## Güncellenmiş Altyapı Dosyaları

1. docker-compose.yml
Nexus servisi (8081 arayüz ve 8083 Docker Registry portları) ve veri sürekliliği için nexus-data volume tanımı eklendi:

```yaml
services:
  jenkins:
    image: jenkins/jenkins:lts-jdk17
    container_name: jenkins
    user: root
    entrypoint: >
      /bin/bash -c "
      apt-get update && apt-get install -y docker.io &&
      chmod 666 /var/run/docker.sock &&
      /usr/bin/tini -- /usr/local/bin/jenkins.sh
      "
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins-home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - cicd-net

  sonarqube:
    image: sonarqube:community
    container_name: sonarqube
    ports:
      - "9000:9000"
    environment:
      - SONAR_JDBC_USERNAME=sonar
      - SONAR_JDBC_PASSWORD=sonar
      - SONAR_JDBC_URL=jdbc:postgresql://db:5432/sonar
      - SONAR_SEARCH_JAVAADDITIONALOPTS=-Xmx512m -Xms512m
    volumes:
      - sonarqube-data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    depends_on:
      - db
    networks:
      - cicd-net

  db:
    image: postgres:15
    container_name: postgres-sonar
    environment:
      - POSTGRES_USER=sonar
      - POSTGRES_PASSWORD=sonar
      - POSTGRES_DB=sonar
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - cicd-net

  nexus:
    image: sonatype/nexus3:latest
    container_name: nexus
    ports:
      - "8081:8081"
      - "8083:8083" # Docker Hosted Repository (HTTP Port Connector)
    volumes:
      - nexus-data:/nexus-data
    networks:
      - cicd-net

volumes:
  jenkins-home:
  sonarqube-data:
  sonarqube_extensions:
  sonarqube_logs:
  postgres-data:
  nexus-data:

networks:
  cicd-net:
    name: cicd-net
```

2. Jenkinsfile
Jenkins'in Nexus deposuna push yapabilmesi için Push Docker Image to Nexus aşaması, docker tag mantığı ve nexus-docker-creds kimlik bilgisi entegre edildi:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'python-flask-app'
        DOCKER_IMAGE = 'my-python-app:latest'
        NEXUS_REGISTRY = 'localhost:8083'
        WORK_DIR = 'day-08/git-stored-version' 
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Kod GitHub deposundan çekildi."
                sh 'ls -la'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    dir("${WORK_DIR}") {
                        withCredentials([string(credentialsId: 'sonar-token', variable: 'MY_SONAR_TOKEN')]) {
                            echo 'SonarQube Statik Kod Analizi Başlatılıyor...'
                            
                            sh 'chmod -R 777 .'
                            
                            sh """
                                docker run --rm \
                                  --net cicd-net \
                                  -e SONAR_TOKEN="\${MY_SONAR_TOKEN}" \
                                  --volumes-from jenkins \
                                  -w \${WORKSPACE}/${WORK_DIR} \
                                  sonarsource/sonar-scanner-cli \
                                  -Dsonar.host.url=http://sonarqube:9000 \
                                  -Dsonar.projectKey=${APP_NAME} \
                                  -Dsonar.sources=.
                            """
                        }
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir("${WORK_DIR}") {
                    echo 'Docker İmajı Build Ediliyor...'
                    sh 'docker build -t ${DOCKER_IMAGE} .'
                }
            }
        }

        stage('Push Docker Image to Nexus') {
            steps {
                echo 'Docker İmajı Nexus Repository Manager adresine yükleniyor...'
                script {
                    withCredentials([usernamePassword(credentialsId: 'nexus-docker-creds', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                        sh """
                            echo "Nexus'a login olunuyor..."
                            docker login -u \${NEXUS_USER} -p \${NEXUS_PASS} ${NEXUS_REGISTRY}
                            
                            echo "İmaj Nexus formatında etiketleniyor..."
                            docker tag ${DOCKER_IMAGE} ${NEXUS_REGISTRY}/${DOCKER_IMAGE}
                            
                            echo "İmaj Nexus'a pushlanıyor..."
                            docker push ${NEXUS_REGISTRY}/${DOCKER_IMAGE}
                        """
                    }
                }
            }
        }

        stage('Test & Verify') {
            steps {
                echo 'Uygulama İmajı Doğrulanıyor...'
                sh 'docker images | grep my-python-app'
            }
        }
    }

    post {
        always {
            echo 'Pipeline tamamlandı.'
        }
        success {
            echo 'Tebrikler! Kod analiz edildi, Docker imajı build edildi ve Nexus deposuna başarıyla yüklendi.'
        }
        failure {
            echo 'Hata! Pipeline bir adımda başarısız oldu.'
        }
    }
}
```

## ⚙️ Nexus Repository Manager Kurulum ve Yapılandırma Adımları
1. İlk Şifrenin Alınması:

```bash
docker exec -it nexus cat /nexus-data/admin.password
```
2. EULA (Lisans Sözleşmesi) Onayı: Nexus 3 arayüzünde ilk girişte çıkan End User License Agreement (EULA) onaylanmalıdır. Onaylanmazsa API erişimleri bloke olur.

3. Docker Hosted Repository Oluşturma:

  Recipe: docker (hosted) (Kesinlikle proxy seçilmemelidir)
  
  Name: docker-hosted
  
  HTTP Port: 8083 (✓ Create an HTTP connector at specified port)
  
  Docker Registry API Support: Enable Docker V1 API support (✓ İşaretli)
  
  Force basic authentication: ✓ İşaretli (Sürümde varsa işaretlenmeli)
  
  Deployment Policy: Allow redeploy

4. Security -> Realms Yapılandırması:

  Sol menüden Security -> Realms alanına gidilmeli ve Docker Bearer Token Realm aktifleştirilip sağdaki Active sütununa taşınmalıdır.

5. Security -> Anonymous Yapılandırması:

  Docker CLI'ın /v2/ API ping isteklerinde 403 Forbidden yerine 401 Unauthorized (Kimlik sor) yanıtı döndürmesi için Enable anonymous access (Anonim erişim) kapatılmalıdır    (Disable).

## 🐞 Kritik Çözüm Rehberi (Troubleshooting Ledger)
1. tag does not exist: localhost:8083/my-python-app:latest Hatası
Belirti: Pipeline imajı build etmesine rağmen push adımında imajı bulamadığını söyler.

Kök Neden: Docker CLI, uzak bir registry'e push yaparken imaj adının ön ekinin depoyla eşleşmesini bekler (localhost:8083/<repo-name>:<tag>). Lokalde imaj sadece my-python-app:latest olarak build edildiği için bulunamaz.

Çözüm: Pipeline içerisine docker push öncesine docker tag my-python-app:latest localhost:8083/my-python-app:latest komutu eklendi.

2. docker login Sırasında Sessiz 403 Forbidden Hatası (EULA Tuzağı)
   
  Belirti: Şifre, port ve depolama ayarları doğru olduğu halde docker login -u admin ... komutu sürekli 403 Forbidden döner.

  Kök Neden: Docker CLI gerçek hatayı gizleyip sadece status: 403 olarak raporlar. Arka planda ise Nexus 3.94+ sürümleri, EULA (End User License Agreement) sözleşmesi         arayüzden onaylanmadığı için tüm API ve V2 ping isteklerini engellemektedir.

  Çözüm (Hata Tespiti & Çözüm):
  Gerçek hatayı görmek için Docker CLI aradan çıkarılıp curl komutu kullanıldı:

  ```bash
  curl -i http://localhost:8083/v2/
  ```

  Çıktıda You must accept the End User License Agreement (EULA)... uyarısı görüldü.

  Tarayıcıdan http://localhost:8081/#admin/system/license adresine gidilerek sözleşme kabul edildi ve API engeli kaldırıldı.

3. Nexus Web Arayüzü Oturum (CSRF / Cookie) Çakışması
	
	Belirti: Kurulum sihirbazında şifre değiştirdikten hemen sonra arayüz sürekli login ekranına atar.

	Kök Neden: Eski oturum çerezleri ile yeni şifre sonrasında üretilen CSRF token'larının çakışması.

	Çözüm: Tarayıcının çerezleri temizlendi veya Gizli Sekme (Incognito) kullanılarak giriş yapıldı.

🏆 Günün Özeti
Günün sonunda yazdığımız kod Github'dan otomatik olarak alınıyor, SonarQube'de statik kod analizinden geçiyor, Docker tabanlı derleme ortamında konteyner imajı haline getiriliyor ve endüstri standardı Nexus Repository Manager üzerinde versiyonlanarak barındırılıyor!

# 🚀 Day 10: Nexus'tan Canlıya Güncel Sürüm Etiketli Ürünün Yayımlanması (CD Automation)

Bugün, CI/CD Pipeline(Dağıtım/Entegrasyon Hattı)'ımızın **Continuous Deployment (Sürekli Dağıtım)** halkasını tamamladık. Nexus Repository Manager üzerinde versiyonlanarak barındırılan Docker imajını, dinamik etiketleme (`build-${BUILD_NUMBER}`) ile canlı ortama otomatik olarak dağıtan (deploy eden) süreci inşa ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

* **Continuous Deployment (CD) Mantığı:** Derlenen ve testten geçen ürünün manuel müdahale olmadan hedef ortama (Production) çekilerek (`docker pull`) yayına alınması.
* **Dinamik Sürüm Etiketleme (Dynamic Tagging):** Her derlemede `latest` etiketinin yanı sıra `build-${BUILD_NUMBER}` kullanarak imajların versiyon takibini ve geri izlenebilirliğini sağlama.
* **Zero-Downtime / Container Replacement:** Canlı ortamda çalışan eski sürüm container'ın durdurulup silinmesi (`docker rm -f production-python-app || true`) ve yeni sürüm imaj ile ayağa kaldırılması.
* **Otomatik Sağlık Kontrolü (Health Check):** Dağıtım sonrası container içi ağ (`cicd-net`) üzerinden `curl` isteği atılarak uygulamanın ayakta olup olmadığının terminalden doğrulanması.

---

## 🔄 Day 10 Pipeline Yapılandırması (Jenkinsfile)

Aşağıdaki `Jenkinsfile`, kodun GitHub'dan çekilmesinden, `day-10` dizininde SonarQube analizinin yapılmasına[cite: 2], Nexus'a imaj yüklenmesinden[cite: 2] canlı ortamda (`production-python-app`) 5000 portunda yayınlanıp test edilmesine kadar olan uçtan uca süreci tanımlar[cite: 2]:

```groovy
pipeline {
    agent any

    environment {
        NEXUS_REGISTRY = 'localhost:8083'
        IMAGE_NAME     = 'my-python-app'
        APP_CONTAINER  = 'production-python-app'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Kod GitHub deposundan çekildi.'
                sh 'ls -la'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    dir('day-10') {
                        withCredentials([string(credentialsId: 'sonar-token', variable: 'MY_SONAR_TOKEN')]) {
                            echo 'SonarQube Statik Kod Analizi Başlatılıyor...'
                            sh 'chmod -R 777 .'
                            sh 'docker run --rm --net cicd-net -e SONAR_TOKEN=' + MY_SONAR_TOKEN + ' --volumes-from jenkins -w "' + WORKSPACE + '/day-10" sonarsource/sonar-scanner-cli -Dsonar.host.url=http://sonarqube:9000 -Dsonar.projectKey=my-python-app -Dsonar.sources=.'
                        }
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    dir('day-10') {
                        echo "Docker imajı derleniyor: ${NEXUS_REGISTRY}/${IMAGE_NAME}:build-${BUILD_NUMBER}"
                        sh "docker build -t ${NEXUS_REGISTRY}/${IMAGE_NAME}:build-${BUILD_NUMBER} ."
                        sh "docker tag ${NEXUS_REGISTRY}/${IMAGE_NAME}:build-${BUILD_NUMBER} ${NEXUS_REGISTRY}/${IMAGE_NAME}:latest"
                    }
                }
            }
        }

        stage('Push Docker Image to Nexus') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'nexus-docker-creds', passwordVariable: 'NEXUS_PASSWORD', usernameVariable: 'NEXUS_USER')]) {
                        echo 'Nexus Docker Registry oturumu açılıyor...'
                        sh "docker login -u ${NEXUS_USER} -p ${NEXUS_PASSWORD}${NEXUS_REGISTRY}"
                        
                        echo 'İmajlar Nexus deponuza yükleniyor...'
                        sh "docker push ${NEXUS_REGISTRY}/${IMAGE_NAME}:build-${BUILD_NUMBER}"
                        sh "docker push ${NEXUS_REGISTRY}/${IMAGE_NAME}:latest"
                    }
                }
            }
        }

        stage('Deploy to Production') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'nexus-docker-creds', passwordVariable: 'NEXUS_PASSWORD', usernameVariable: 'NEXUS_USER')]) {
                        echo 'Canlı ortam için Nexus login yapılıyor...'
                        sh "docker login -u ${NEXUS_USER} -p ${NEXUS_PASSWORD}${NEXUS_REGISTRY}"

                        echo 'Eski çalışan canlı container varsa durduruluyor ve siliniyor...'
                        sh "docker rm -f ${APP_CONTAINER} || true"

                        echo 'En güncel imaj Nexus depomuzdan çekiliyor...'
                        sh "docker pull ${NEXUS_REGISTRY}/${IMAGE_NAME}:build-${BUILD_NUMBER}"

                        echo 'Yeni canlı uygulama konteyneri ayağa kaldırılıyor...'
                        sh "docker run -d --name ${APP_CONTAINER} --net cicd-net -p 5000:5000${NEXUS_REGISTRY}/${IMAGE_NAME}:build-${BUILD_NUMBER}"
                    }
                }
            }
        }

        stage('Test & Verify Deployment') {
            steps {
                script {
                    echo 'Canlıya alınan uygulamanın Sağlık Kontrolü (Health Check) yapılıyor...'
                    sleep 5
                    // Konteyner içine girmek yerine doğrudan cicd-net ağındaki konteynere istek atıyoruz:
                    sh "curl -s -f http://production-python-app:5000/ || (echo 'Uygulama yanıt vermiyor!' && exit 1)"
                    echo 'Tebrikler! Uygulama canlı ortamda sorunsuz yanıt veriyor.'
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }
        success {
            echo 'BAŞARILI: Kod analiz edildi, imaj derlendi, Nexus depoya yüklendi ve canlı ortamda yayına alındı! 🎉'
        }
        failure {
            echo 'HATA: Pipeline süreçlerinden birinde bir aksaklık yaşandı.'
        }
    }
}
```
## 🛠️ Karşılaşılan Kritik Hatalar ve Çözüm Rehberi (Troubleshooting)

### 1. `Conflict. The container name "/production-app" is already in use` Hatası
* **Hatanın Nedeni:** Pipeline tekrar tetiklendiğinde aynı isimdeki container (`production-python-app`) sistemde aktif veya durmuş şekilde bulunduğu için Docker yeni container'ı başlatamaz[cite: 2].
* **Çözüm:** `Deploy to Production` adımında yeni container çalıştırılmadan hemen önce `docker rm -f ${APP_CONTAINER} || true` komutu eklenerek eski container'ın hata vermeden silinmesi sağlandı[cite: 2].

### 2. Canlı Ortam Sağlık Kontrolü (Health Check) İletişimi
* **Hatanın Nedeni:** Host portu üzerinden test yaparken ağ izolasyonu veya port yönlendirme gecikmeleri sebebiyle sahte hatalar alınması.
* **Çözüm:** Konteyner içine girmeden veya Host IP'sine gitmeden doğrudan `cicd-net` ağındaki servis adıyla (`http://production-python-app:5000/`) HTTP kontrolü gerçekleştirilerek pipeline içinde hızlı doğrulama sağlandı.

---

🏆 **Günün Özeti:** Kod değişikliğinin statik analize girdiği, `build-${BUILD_NUMBER}` ve `latest` olarak etiketlenip Nexus depomuzda versiyonlandığı ve `production-python-app` adıyla canlı ortama alınıp, otomatik sağlık kontrolünden geçtiği, uçtan uca bir Sürekli Dağıtım (CD) süreci başarıyla tamamlandı!

# 🚀 Gün 10-2: GitHub Webhook Eklenmesi ve Otomatik Tetikleme (CI Trigger)

Bugün, CI/CD Pipeline(Dağıtım/Entegrasyon Hattı)'ımızın otomasyonunu tamamlayarak **Sürekli Entegrasyon (CI)** sürecini gerçek anlamda başlattık. Kod depolarındaki (GitHub) değişiklikleri anlık olarak dinleyen ve Jenkins'teki pipeline'ı otomatik olarak başlatan Webhook entegrasyonunu kurduk.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Webhook Mantığı:** Versiyon kontrol sistemlerindeki (GitHub) olayların (push, merge), hedef sistemlere (Jenkins) HTTP istekleriyle anlık olarak bildirilmesi.
2. **Event-Driven CI/CD:** Manuel tetiklemeler (`Build Now`) yerine, kodun GitHub'a gönderildiği (push) anda pipeline'ın kendi kendini otomatik olarak başlatması.
3. **Troubleshooting (Hata Giderme):** Jenkins-GitHub iletişimindeki sessiz hataların log analiziyle çözülmesi, SonarQube ve Nexus'taki bellek (OOM) ve yetki kilitlenme (lock) sorunlarının kalıcı olarak giderilmesi.

---

## ⚙️ Webhook Yapılandırma Adımları

### 1. Jenkins Tarafı (Alıcı Ayarları)
Jenkins'in gelen Webhook isteklerini kabul etmesi ve doğru projeyi tetiklemesi için şu ayarlar yapıldı:
* İlgili Pipeline projesine (Örn: `cicd-pipeline`) girilip **Configure (Yapılandır)** menüsü açıldı.
* **Build Triggers (Tetikleyiciler)** sekmesi altında **"GitHub hook trigger for GITScm polling"** seçeneği işaretlendi.
* ⚠️ **Kritik Kural:** Jenkins'in branch ve repo ayarlarını önbelleğe alabilmesi için, webhook kurulduktan sonra pipeline en az **bir kez manuel olarak (`Build Now`) çalıştırıldı.**

### 2. GitHub Tarafı (Gönderici Ayarları)
GitHub'daki deponun, değişiklikleri anında Jenkins'e haber vermesi için şu ayarlar yapıldı:
* GitHub Reposu -> **Settings** -> **Webhooks** -> **Add webhook** yoluna gidildi.
* **Payload URL:** `http://<JENKINS_SUNUCU_IP>:8080/github-webhook/` *(Sonundaki `/` işareti önemlidir)*
* **Content type:** `application/json` olarak seçildi.
* **Which events would you like to trigger this webhook?:** `Just the push event` (Sadece push anında tetikle) seçilerek sınırlandırıldı.
* **Active** kutucuğu işaretlenip kaydedildi.

---

## 🐞 Karşılaşılan Kritik Hatalar ve Çözüm Rehberi (Troubleshooting)

Bu entegrasyon ve devamındaki tam otomatik pipeline koşusu sırasında karşılaşılan ve başarıyla çözülen kritik sorunlar:

### 1. GitHub Yeşil Tik Veriyor Ama Jenkins Tetiklenmiyor
* **Belirti:** GitHub'da Webhook teslimatı `HTTP 200 OK` (Poked) dönüyor ancak Jenkins arayüzünde yeni bir build başlamıyor.
* **Hatanın Nedeni:** Jenkins isteği başarıyla alıyor ancak hiçbir pipeline ile eşleştiremiyor. Bunun temel sebebi; Jenkins job ayarlarında "GitHub hook trigger" seçeneğinin işaretli olmaması, Git branch isminin uyuşmaması veya job'ın daha önce hiç manuel çalıştırılıp SCM bilgilerini indekslememiş olmasıdır.
* **Çözüm:** Job içindeki "GitHub hook trigger" aktifleştirildi ve pipeline bir kez manuel tetiklenerek webhook'un hedefi tanıması sağlandı.

### 2. SonarQube `Connection refused` ve `vm.max_map_count` Çökmesi
* **Belirti:** Pipeline'ın statik kod analizi adımında SonarQube aniden `Failed to query ES status` veya `Connection refused` hatası vererek kapanıyor.
* **Hatanın Nedeni:** SonarQube içindeki Elasticsearch motoru, host sistemin (Linux/WSL2) bellek haritalama limiti (`vm.max_map_count`) varsayılan veya düşük değerde olduğu için bellek hatası verip kendi kendini öldürüyor (`Hard stopping process`). 
* **Çözüm:** Host makinede `sudo sysctl -w vm.max_map_count=262144` komutu ile limit artırıldı ve SonarQube container'ı yeniden başlatıldı.

### 3. Nexus `Unix error code 2` ve Kilitlenme (Lock) Sorunu
* **Belirti:** Jenkins, Nexus imaj push adımında `500 Server Error` veya `connection refused` hatası veriyor. Container loglarında ise sürekli `Could not lock User prefs. Unix error code 2` ve `Couldn't get file lock` hataları akıyor.
* **Hatanın Nedeni:** Java 21 kullanan yeni Nexus sürümlerinin aradığı `.java/.userPrefs` tercih (preferences) dizinleri, volume bağlanırken otomatik oluşturulamadığı için Nexus EULA onayını kontrol edemiyor ve Docker Registry portunu dinlemeye geçemiyor.
* **Çözüm:** Container içerisine root yetkisiyle girilerek eksik dizinler manuel oluşturuldu ve sahiplik Nexus kullanıcısına (`200:200`) devredildi:
  ```bash
  docker exec -it -u 0 nexus mkdir -p /nexus-data/.java/.userPrefs
  docker exec -it -u 0 nexus chown -R 200:200 /nexus-data/.java
  docker exec -it -u 0 nexus chmod -R 755 /nexus-data/.java
  docker compose restart nexus
  ```
---
## 🏆 Günün Özeti
GitHub, Jenkins, SonarQube, Nexus ve canlı ortam arasındaki tüm teknik engeller, izin sorunları ve kilitlenmeler çözüldü. Artık geliştirici kodunu GitHub'a push ettiği an; analiz, derleme, versiyon etiketleme ve yayına alma işlemleri insan müdahalesi olmadan, tam otomatik ve hatasız olarak gerçekleşiyor!

# 🚀 Gün 10-3: ChatOps (Slack Entegrasyonu) ve Sunucu Performans İyileştirmeleri

Bugün, CI/CD süreçlerimize ChatOps kültürünü entegre ederek, pipeline'ın her adımından anında haberdar olmamızı sağlayan Slack bildirim otomasyonunu kurduk. Ayrıca, ağır Java servislerimizin (Jenkins, SonarQube, Nexus) bulut ortamında (AWS t2.medium) stabil çalışabilmesi için kritik sistem ve bellek (Swap) iyileştirmeleri gerçekleştirdik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **ChatOps Kültürü:** Geliştirme ve operasyon süreçlerinin (CI/CD) bir sohbet uygulaması (Slack) üzerinden anlık olarak takip edilmesi.
2. **Slack API & Jenkins Entegrasyonu:** Slack üzerinde özel bir bot (Custom App) oluşturarak güvenli kimlik doğrulama (Bot Token) ile Jenkins'in dış dünyaya mesaj atmasının sağlanması.
3. **Sistem Mühendisliği (AWS & Linux):** Fiziksel sınırları zorlayan sunucularda (OOM - Out of Memory riskine karşı) AWS EBS disk genişletme ve Linux sanal bellek (Swap) yönetimi.

---

## ⚙️ Slack ve Jenkins Yapılandırma Adımları

### 1. Slack Tarafı: Bot ve Token Oluşturma
* **Slack API** üzerinden sıfırdan bir uygulama (Blank App) oluşturuldu.
* Bota `chat:write` (mesaj gönderme) yetkisi verilerek çalışma alanına (Workspace) kuruldu ve `xoxb-` ile başlayan **Bot User OAuth Token** alındı.
* Slack kanalına (Örn: `#ci-cd-alerts`) gidilerek `/invite @BotAdi` komutu ile bot kanala davet edildi.

### 2. Jenkins Tarafı: Kimlik Doğrulama ve Sistem Ayarları
* **Slack Notification Plugin** kuruldu.
* Alınan bot token, Jenkins Credentials kasasına **"Secret text"** olarak (ID: `slack-token`) güvenli bir şekilde eklendi.
* **Manage Jenkins -> System** altındaki Slack ayarlarında; "Workspace" alanı boş bırakıldı ve modern bot entegrasyonu için **"Custom slack app bot user"** seçeneği işaretlendi.

### 3. Jenkinsfile Güncellemesi (Bildirim Kodları)
Pipeline'ın sonuna eklenen `post` bloğu ile süreç sonuçlarının Slack'e otomatik iletilmesi sağlandı:

```groovy
post {
    always {
        echo 'Pipeline execution completed.'
    }
    success {
        slackSend(channel: '#ci-cd-alerts', tokenCredentialId: 'slack-token', color: 'good', message: "✅ *BAŞARILI:* ${env.JOB_NAME} [Build #${env.BUILD_NUMBER}] canlı ortama başarıyla dağıtıldı!\nDetaylar: ${env.BUILD_URL}")
    }
    failure {
        slackSend(channel: '#ci-cd-alerts', tokenCredentialId: 'slack-token', color: 'danger', message: "🚨 *HATA:* ${env.JOB_NAME} [Build #${env.BUILD_NUMBER}] süreçlerinden birinde bir aksaklık yaşandı!\nDetaylar: ${env.BUILD_URL}")
    }
}
```
## 🐞 Karşılaşılan Kritik Hatalar ve Çözüm Rehberi (Troubleshooting)

### 1. Slack Entegrasyonunda `Illegal character in authority at index 8` Hatası
* **Belirti:** Jenkins'ten Slack'e test mesajı atarken boşluk karakteri hatası alındı.
* **Hatanın Nedeni:** Jenkins Slack eklentisinde "Workspace" alanına kısa URL yerine çalışma alanının görünen adının (boşluklu) yazılması.
* **Çözüm:** Adres çubuğundaki kısa URL (subdomain) kullanıldı (Örn: `devopstrainin-...`). (Daha sonra modern bot yapısına geçildiği için bu alan tamamen boş bırakılarak çözüldü).

### 2. Slack 404 Not Found ve "Failure" Hatası
* **Belirti:** Jenkins loglarında `Slack post may have failed. Response Code: 404` hatası belirdi ve kanala bildirim düşmedi.
* **Hatanın Nedeni:** Jenkins'in eski (Legacy) Webhook yöntemini kullanmaya çalışması ve `Jenkinsfile` içerisinde kanal adı / token bilgisinin eksik gönderilmesi.
* **Çözüm:** Jenkins sistem ayarlarından "Custom slack app bot user" aktifleştirildi. `Jenkinsfile` içerisindeki `slackSend` komutuna `channel` (başında `#` ile) ve `tokenCredentialId` parametreleri manuel olarak tanımlanarak hata giderildi.

### 3. AWS Sunucusunda "Operation not permitted" ve RAM (OOM) Çökmeleri
* **Belirti:** Nexus ve SonarQube gibi ağır Java servisleri çalışırken sistem kilitleniyor, eski swap alanı silinmek istendiğinde izin hatası veriyordu.
* **Hatanın Nedeni:** `t2.medium` sunucusunun fiziksel RAM'inin (4 GB) ve eski Swap alanının (2 GB) yetersiz kalması. İşletim sistemi swap dosyasını aktif kullandığı için silinmesine izin vermiyordu.
* **Çözüm (AWS EBS Resize & Swap Upgrade):**
  1. AWS konsolundan EC2 disk (EBS) kapasitesi ücretsiz katman sınırları dahilinde 20 GB'tan 30 GB'a yükseltildi.
  2. Linux tarafında `growpart` ve `resize2fs` komutlarıyla yeni disk alanı işletim sistemine tanıtıldı.
  3. Ağır Docker servisleri durdurularak (`docker compose stop`) RAM'de yer açıldı, `swapoff` ile eski sanal bellek güvenle kapatılıp silindi.
  4. `fallocate`, `chmod 600`, `mkswap` ve `swapon` komutları sırasıyla kullanılarak sisteme 4 GB'lık ferah bir Swap alanı tanımlandı.

# 🚀 Gün 11: Infrastructure as Code (IaC) Dünyasına Giriş - Terraform Temelleri

Bugün, DevOps kültürünün en önemli yapıtaşlarından biri olan "Infrastructure as Code" (Altyapı Kodlama) konseptine giriş yaptık. AWS konsolu üzerinden manuel olarak gerçekleştirdiğimiz sunucu oluşturma ve güvenlik ayarları yapılandırma işlemlerini, HashiCorp Terraform kullanarak tamamen otomatize ettik. 

Kurumsal ağ kısıtlamaları nedeniyle yerel (local) ortam yerine, halihazırda AWS üzerinde koşan mevcut Jenkins (Ubuntu) sunucumuzu bir "Yönetim Sunucusu (Management/Bastion Node)" olarak konumlandırdık.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **AWS IAM (Identity and Access Management):** Root hesap yerine otomasyon süreçleri için özel, yetkileri sınırlandırılmış (AdministratorAccess) bir IAM kullanıcısı ve Access/Secret Key oluşturulması.
2. **AWS CLI & Terraform Entegrasyonu:** Yönetim sunucusuna AWS CLI ve Terraform kurularak kimlik doğrulama (`aws configure`) işlemlerinin tamamlanması.
3. **HCL (HashiCorp Configuration Language) Sözdizimi:** `main.tf` dosyası oluşturularak AWS sağlayıcısı (Provider) ve kaynak (Resource) tanımlamalarının yapılması.
4. **Terraform Yaşam Döngüsü (Lifecycle):** Altyapının başlatılması (`init`), simüle edilmesi (`plan`), inşa edilmesi (`apply`) ve iş bitiminde temizlenmesi (`destroy`).
5. **Durum (State) Yönetimi:** Mevcut çalışan bir sunucu silinmeden, üzerine yeni bir Güvenlik Grubu (Security Group) eklenerek altyapının güncellenmesi.

---

## ⚙️ Uygulama Adımları

### 1. Kurulum ve AWS Kimlik Doğrulaması
Mevcut EC2 sunucusu üzerinde Terraform ve AWS CLI araçları kurularak IAM üzerinden alınan erişim anahtarları sisteme tanımlandı:
```bash
# AWS CLI Kurulumu ve Konfigürasyonu
sudo apt update && sudo apt install awscli -y
aws configure

# Terraform Kurulumu
wget -O- [https://apt.releases.hashicorp.com/gpg](https://apt.releases.hashicorp.com/gpg) | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] [https://apt.releases.hashicorp.com](https://apt.releases.hashicorp.com) $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform -y
```
### 🔑 Ek Adım: AWS IAM Kullanıcısı ve Erişim Anahtarlarının (Access/Secret Key) Oluşturulması

Terraform'un (veya herhangi bir otomasyon aracının) AWS üzerinde işlem yapabilmesi için Root (kök) hesap yerine, sınırları belirlenmiş bir IAM kullanıcısına ihtiyacı vardır. Güvenlik en iyi uygulamaları (best practices) gereği bu işlem şu adımlarla gerçekleştirilmiştir:

**1. IAM Kullanıcısının Oluşturulması:**
* AWS Management Console üzerinden **IAM** modülüne girildi ve sol menüden **Users (Kullanıcılar)** sekmesine geçilerek **Create user** butonuna tıklandı.
* Kullanıcı adı (Örn: `terraform-admin`) belirlendi. *(Not: Otomasyon aracının AWS web arayüzüne girmesine gerek olmadığı için "Provide user access to the AWS Management Console" seçeneği bilerek boş bırakıldı).*
* Yetkilendirme adımında **Attach policies directly (İlkeleri doğrudan ekle)** seçeneği işaretlendi. Terraform'un sunucu, ağ ve güvenlik grupları gibi kaynakları özgürce yaratıp silebilmesi için **`AdministratorAccess`** ilkesi (policy) eklendi ve kullanıcı oluşturuldu.

**2. Access Key ve Secret Key Üretilmesi:**
* Oluşturulan kullanıcının detay sayfasında **Security credentials (Güvenlik kimlik bilgileri)** sekmesine gidildi.
* Sayfanın alt kısımlarındaki **Access keys** bölümünden **Create access key** butonuna tıklandı.
* Kullanım senaryosu (Use case) olarak **Command Line Interface (CLI)** seçildi ve onay kutucuğu işaretlenerek ilerlendi.
* Ekranda güvenlik gereği yalnızca bir kez gösterilen **Access key ID** ve **Secret access key** değerleri kopyalanarak güvenli bir yere not edildi. Bu anahtarlar daha sonra sunucu üzerinde `aws configure` komutu ile sisteme tanıtıldı.

### 2. İlk Terraform Kodunun (main.tf) Yazılması
Proje dizininde oluşturulan `main.tf` dosyası ile AWS üzerinde `t3.small` tipinde bir Ubuntu sunucusu ve sadece 22. porttan (SSH) erişime izin veren bir Güvenlik Grubu tanımlandı:

```hcl
provider "aws" {
  region = "us-east-1" 
}

# Güvenlik Grubu Tanımlaması
resource "aws_security_group" "ssh_izni" {
  name        = "terraform-ssh-sg"
  description = "SSH baglantisina izin ver"

  ingress {
    description = "SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# EC2 Sunucu Tanımlaması (AWS üzerindeki instance bilgilerimize göre doldurulmuştur)
resource "aws_instance" "ilk_sunucum" {
  ami           = "ami-0b6d9d3d33ba97d99" 
  instance_type = "t3.small"
  
  vpc_security_group_ids = [aws_security_group.ssh_izni.id]

  tags = {
    Name = "Terraform-Ile-Gelen-Sunucu"
  }
}
```
### 3. Terraform Komutlarının Çalıştırılması
Yazılan kod, sırasıyla, aşağıdaki temel Terraform komutları kullanılarak AWS üzerinde canlıya alındı ve test edildikten sonra temizlendi:

* `terraform init`: Çalışma dizinini başlattı ve AWS eklentilerini (provider plugins) indirdi.

* `terraform plan`: Yazılan kodun AWS üzerinde yaratacağı değişikliklerin (1 adet EC2, 1 adet SG) simülasyonunu ve özetini sundu.

* `terraform apply`: Planlanan altyapıyı saniyeler içinde hatasız bir şekilde AWS üzerinde inşa etti.

* `terraform destroy`: Eğitim/test amacıyla ayağa kaldırılan tüm kaynakları, bağımlılık sırasına uygun şekilde (önce EC2, sonra Security Group) tamamen silerek gereksiz maliyet oluşmasını engelledi.

# 🚀 Gün 12: Terraform'da Değişkenler, Çıktılar ve Otomatik Kurulum (User Data)

Bugün, Terraform becerilerimizi bir üst seviyeye taşıyarak statik ve manuel (hardcoded) altyapı kodlamasından dinamik, modüler ve kendi kendini yapılandıran (bootstrapping) sistem mimarisine geçiş yaptık. Boş bir sunucu ayağa kaldırmak yerine, açılış sırasında içerisine otomatik olarak Nginx Web Sunucusu kuran bir yapı inşa ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Modüler Dosya Yapısı:** Tüm kodları `main.tf` içine yazmak yerine, endüstri standartlarına uygun olarak `variables.tf` (değişkenler) ve `outputs.tf` (çıktılar) dosyalarıyla projeyi parçalara ayırma.
2. **Değişken Yönetimi (Variables):** Sunucu tipi, AWS bölgesi gibi değerleri parametrik hale getirerek kodun tekrar kullanılabilirliğini artırma.
3. **Çıktı Yönetimi (Outputs):** Oluşturulan sunucunun Public IP adresini, AWS konsoluna girmeye gerek kalmadan terminal üzerinden otomatik olarak öğrenme.
4. **Bootstrapping (User Data):** Sunucu ilk defa başlatılırken çalıştırılacak shell komutlarını (`user_data`) Terraform koduna gömerek Nginx web sunucusunun otomatik kurulumunu sağlama.
5. **State (Durum) Mimarisi:** Terraform'un AWS üzerindeki kaynakları nasıl takip ettiğini sağlayan `terraform.tfstate` dosyasının önemini kavrama.

---

## ⚙️ Uygulama Adımları

### 1. Parametrik Yapının Kurulması (variables.tf)
Proje dizininde oluşturulan `variables.tf` dosyası ile AWS bölgesi ve sunucu tipi dinamik hale getirildi:

```hcl
variable "aws_region" {
  description = "AWS'de calisacagimiz bolge"
  default     = "us-east-1"
}

variable "sunucu_tipi" {
  description = "EC2 instance tipi"
  default     = "t3.small"
}

variable "ami_id" {
  description = "EC2 AMI id'si"
  default     = "ami-0b6d9d3d33ba97d99"
}
```
### 2. Çıktıların Tanımlanması (outputs.tf)
Altyapı ayağa kalktıktan sonra atanan dinamik IP adresini terminalde görebilmek için `outputs.tf` oluşturuldu:

```hcl
output "web_sunucu_ip" {
  description = "Nginx sunucusunun public IP adresi"
  value       = aws_instance.web_sunucum.public_ip
}
```

### 3. Ana Altyapı ve User Data (main.tf)
Web trafiğine (Port 80) izin veren güvenlik grubu ve açılış sırasında Nginx kurulumu yapan `user_data` bloğu eklendi:

```hcl
provider "aws" {
  region = var.aws_region
}

resource "aws_security_group" "web_sg" {
  name        = "terraform-web-sg"
  description = "SSH ve HTTP erisimine izin ver"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web_sunucum" {
  ami           = var.ami_id # us-east-1 için Ubuntu 22.04 
  instance_type = var.sunucu_tipi
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  # Sunucu ilk açıldığında otomatik Nginx kuran script
  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install nginx -y
              systemctl start nginx
              systemctl enable nginx
              echo "<h1>Terraform ile Otomatik Kurulan Web Sunucusuna Hos Geldiniz!</h1>" > /var/www/html/index.html
              EOF

  tags = {
    Name = "Terraform-Nginx-Sunucu"
  }
}
```

### 4. Çalıştırma, Test ve Temizlik
* **`terraform apply`** ile altyapı ayağa kaldırıldı ve terminal çıktısı olarak gelen IP adresi (örn: `Outputs: web_sunucu_ip = "3.23.xx.xx"`) tarayıcıda açılarak Nginx karşılama sayfası doğrulandı.
* Sistemin arka planda güncellediği `terraform.tfstate` dosyasının JSON yapısı incelenerek durum yönetimi (state management) anlaşıldı.
* İşlem sonunda **`terraform destroy`** komutu çalıştırılarak tüm test altyapısı güvenli ve otomatik bir şekilde temizlendi.

# 🚀 Gün 13: Configuration Management - Ansible ve Terraform Entegrasyonu

Bugün, sadece altyapı (donanım/ağ) kurmayı değil, kurulan bu altyapının içini otomatize etmeyi öğrendik. "Agentless (Ajansız)" yapısıyla öne çıkan Ansible'ı kullanarak, Terraform ile ayağa kaldırdığımız yepyeni bir sunucuya uzaktan bağlanıp Nginx web sunucusu kurulumunu gerçekleştirdik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Ansible Temelleri:** Yönetim sunucusuna (Control Node) Ansible kurularak ajan gerektirmeyen (Agentless) SSH tabanlı mimarinin kavranması.
2. **Kimlik Doğrulama (SSH Keys):** Otomasyon araçlarının birbiriyle şifresiz konuşabilmesi için RSA tabanlı SSH anahtarlarının (`ssh-keygen`) üretilmesi.
3. **Terraform ile Anahtar Yönetimi:** Üretilen Public Key'in `aws_key_pair` modülü ile AWS'ye yüklenerek yeni açılan sunuculara otomatik tanımlanması.
4. **Envanter (Inventory) Yönetimi:** Ansible'ın hangi sunuculara bağlanacağını ve hangi ayarları kullanacağını belirten `hosts` dosyasının (INI formatında) yapılandırılması.
5. **Playbook Yazımı (YAML):** Sistem yapılandırma adımlarının (paket güncelleme, kurulum, servis başlatma) `nginx.yml` playbook'u ile kodlanması.
6. **Sorun Giderme:** `terraform output` ile kaybolan çıktıların geri getirilmesi ve HCL (Terraform) sözdizimi ile YAML/INI dosya formatlarındaki boşluk/satır kurallarının öğrenilmesi.

---

## ⚙️ Uygulama Adımları

### 1. SSH Anahtarı Üretimi
Ansible'ın AWS'deki yeni sunucuya şifresiz girebilmesi için Yönetim Sunucusunda özel bir anahtar üretildi:
```bash
ssh-keygen -t rsa -b 2048 -f ~/.ssh/ansible_rsa -N ""
```

### 2. Terraform ile Altyapının İnşası (`main.tf`)
Önceki günlerden farklı olarak, üretilen SSH anahtarını AWS'ye tanıtan ve sunucuya bağlayan altyapı kodu yazıldı:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_key_pair" "ansible_key" {
  key_name   = "ansible-ssh-key"
  public_key = file("~/.ssh/ansible_rsa.pub")
}

resource "aws_security_group" "web_sg" {
  name = "tf-ansible-sg"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "hedef_sunucu" {
  ami                    = "ami-0b6d9d3d33ba97d99"
  instance_type          = "t3.small"
  key_name               = aws_key_pair.ansible_key.key_name
  vpc_security_group_ids = [aws_security_group.web_sg.id]
  
  tags = { 
    Name = "Ansible-Hedef-Sunucu" 
  }
}

output "hedef_ip" {
  value = aws_instance.hedef_sunucu.public_ip
}
```
*Kod `terraform init` ve `terraform apply` ile çalıştırılarak hedef IP adresi alındı.*

### 3. Ansible Envanterinin Hazırlanması (`hosts`)
Ansible'ın hedef sunucuyu ve bağlantı ayarlarını tanıması için profesyonel blok yapısıyla `hosts` dosyası oluşturuldu:

```ini
[webservers]
<TERRAFORM_CIKTISI_IP_ADRESI>

[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/ansible_rsa
```

### 4. Kurulum Tarifinin Yazılması (`nginx.yml`)
Uzak sunucuya Nginx kurup başlatacak Ansible Playbook dosyası YAML formatında hazırlandı:

```yaml
---
- name: Uzak Sunucuya Nginx Kurulumu
  hosts: webservers
  become: yes
  tasks:
    - name: Apt onbellegini guncelle
      apt:
        update_cache: yes

    - name: Nginx paketini kur
      apt:
        name: nginx
        state: present

    - name: Nginx servisini baslat ve aktif et
      service:
        name: nginx
        state: started
        enabled: yes
```

### 5. Playbook'un Çalıştırılması ve Test
SSH parmak izi (fingerprint) doğrulaması geçici olarak atlanarak Playbook hedef sunucuya uygulandı:
```bash
export ANSIBLE_HOST_KEY_CHECKING=False
ansible-playbook -i hosts nginx.yml
```
*İşlem sonucunda Terraform'un verdiği IP adresine tarayıcıdan gidilerek Nginx sayfasının başarıyla yayınlandığı doğrulandı.*

# 🚀 Gün 11-13 (Local): Docker Üzerinde Terraform ve Ansible Simülasyonu

Evdeki lokal sanal makine (WSL/Ubuntu) ortamımızda, bulut maliyetlerinden kaçınmak ve IaC pratiklerimizi test etmek için hedef sunucuyu **Docker konteyneri** olarak modelledik. Terraform ile bir Ubuntu konteyneri ayağa kaldırıp, Ansible ile içine Nginx kurarak süreçleri tamamen lokalde simüle ettik.

## ⚙️ Ön Gereksinimler

### 1. Terraform Kurulumu
Terraform'un her zaman en güncel sürümünü çekmek için HashiCorp'un resmi depo anahtarını sistemimize ekleyip kurulumu yapıyoruz:

```bash
# Gerekli bağımlılıkları yükle
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl

# HashiCorp GPG anahtarını indir ve sisteme ekle
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# HashiCorp deposunu kaynak listesine ekle
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Depoları güncelle ve Terraform'u kur
sudo apt-get update && sudo apt-get install terraform -y
```

### 2. Ansible Kurulumu

```bash
# PPA depolarını yönetebilmek için aracı kur
sudo apt-get update && sudo apt-get install -y software-properties-common

# Ansible resmi deposunu ekle
sudo add-apt-repository --yes --update ppa:ansible/ansible

# Ansible'ı kur
sudo apt-get install -y ansible
```

### 3.Docker Yetki Kontrolü
Terraform kodumuz arka planda docker sağlayıcısını kullanacağı için, makinenin üzerinde Docker kurulu olması ve mevcut kullanıcının Docker'ı sudo olmadan çalıştırabilmesi şart.

Terminalde docker ps komutunu çalıştırılır. Eğer permission denied hatası alınıyorsa, şu komutlarla yetki verilir:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

## 📁 1. Terraform Yapılandırması (`main.tf`)
Docker sağlayıcısını kullanarak hedef sunucu görevi görecek bir konteyner oluşturduk ve `null_resource` ile Ansible playbook'umuzu tetikledik.

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0.0"
    }
  }
}

provider "docker" {}

# Ubuntu imajını lokalimize indiriyoruz
resource "docker_image" "ubuntu" {
  name         = "ubuntu:latest"
  keep_locally = true
}

# EC2 yerine geçecek olan Docker Container'ımız
resource "docker_container" "hedef_sunucu" {
  image = docker_image.ubuntu.image_id
  name  = "local-target-server"

  # Container'ın hemen kapanmaması için sonsuz bir uyku döngüsüne sokuyoruz
  command = ["tail", "-f", "/dev/null"]
}

# Container oluştuktan sonra Ansible'ı tetikleyen entegrasyon bloğu
resource "null_resource" "run_ansible" {
  # Önce container'ın ayağa kalkmasını bekle
  depends_on = [docker_container.hedef_sunucu]

  provisioner "local-exec" {
    # Container hazır olduğunda playbook'u çalıştır
    command = "ansible-playbook -i inventory.ini playbook.yml"
  }
}
```

## 📁 2. Ansible Envanter Dosyası (inventory.ini)
Ansible'ın AWS'deki makinelere bağlanması için SSH anahtarları (PEM) kullanmıştık. Lokalde container kullandığımız için Ansible'ın harika bir özelliği olan ansible_connection=docker parametresini kullanacağız. Böylece SSH derdi olmadan doğrudan container'a bağlanabileceğiz. 

Terraform'un oluşturduğu konteynere(local-target-server), dışarıdan erişebilmesi için, Ansible'ı yönlendirdiğimiz envanter dosyası:

```ini
[webservers]
local-target-server ansible_connection=docker
```

## 📁 3. Ansible Playbook (playbook.yml)
Hedef konteynere bağlanıp Nginx kurulumunu otomatize eden yapılandırma dosyası.

```yaml
- name: Lokal sunucuya Nginx kurulumu
  hosts: webservers
  gather_facts: no # Başlangıçta Python olmadığı için fact toplamayı kapatıyoruz

  pre_tasks:
    - name: Ansible modülleri için Python3 kur (Ubuntu imajında varsayılan gelmez)
      raw: apt-get update && apt-get install -y python3
      changed_when: false

  tasks:
    - name: Nginx paketini kur
      apt:
        name: nginx
        state: present
        update_cache: yes
```

Bu dosyaları hazırladıktan sonra klasik Terraform döngümüzü çalıştırıyoruz:

```hcl
terraform init (Docker provider'ını indirir)
terraform apply -auto-approve
```

Terraform önce Ubuntu imajını çekecek, container'ı başlatacak, ardından local-exec sayesinde Ansible'ı tetikleyecek ve Ansible gidip o container'ın içine Nginx'i kuracak.

Terraform işlemi başarıyla bitirdikten sonra, Ansible'ın gerçekten o "yeni sunucuya" gidip Nginx kurup kurmadığını test edelim. Terraform'un yarattığı container'ın içine dışarıdan bir komut göndererek Nginx'in versiyonunu soralım:

```bash
docker exec local-target-server nginx -v
```

Çıktıda nginx version: nginx/1.18.0 (Ubuntu) gibi bir versiyon numarası görünüyorsa, otomasyon kusursuz çalışmış demektir!

İşte bulutta (AWS/EC2) yaptığımız işlemin, evdeki sanal makinede (Lokal/Docker) %100 aynı mantıkla çalışan hali tam olarak budur. 🎉

# 🚀 Gün 14: Orchestration - Kubernetes Temelleri ve Cluster Kurulumu

Bugün, DevOps piramidinin en önemli aşamalarından biri olan **Aşama 4: Orchestration (Kubernetes)** dünyasına giriş yaptık. Donanım kaynaklarını optimize etmek adına Terraform ile Kubernetes'e özel (t3.medium) yeni bir sunucu inşa ettik ve içerisine tek düğümlü bir cluster olan Minikube'u kurarak ilk Pod'umuzu dış dünyaya açtık.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Altyapı Gereksinimleri:** Kubernetes'in çalışabilmesi için gereken minimum donanım kaynaklarının (2 vCPU, 2+ GB RAM) analizi ve Terraform ile uygun sunucunun (t3.medium) otomatik inşası.
2. **K8s Bileşenleri:** Kubernetes mimarisindeki ana araçların görevleri:
    * **Docker:** Konteyner motoru (Driver).
    * **Kubectl:** Cluster ile iletişim kurmamızı sağlayan komut satırı aracı (Uzaktan kumanda).
    * **Minikube:** Geliştirme/öğrenme amaçlı tek düğümlü (Single-Node) yerel Kubernetes ortamı.
3. **Pod Kavramı ve Yönetimi:** Kubernetes'in en küçük yapı taşı olan Pod mimarisinin anlaşılması ve hem **Imperative** (komut satırından `kubectl run`) hem de **Declarative** (YAML/Manifest dosyası ile) olarak yönetilmesi.
4. **Networking (Service):** İzole ağda çalışan Pod'lara dış dünyadan (internet üzerinden) erişim sağlayabilmek için **NodePort** tipinde bir Service (Servis) objesi oluşturulması ve port yönlendirmesi (`port-forward`).

---

## ⚙️ Uygulama Adımları

EK NOT: Kubernetes kurulumu, AWS EC2 üzerinde değil, offline virtual ev makinesinde yapılacaksa veya EC2 minikube üzerinde varsayılan cluster kurulumu dışında bir kurulum yapılmak istenirse, aşağıdaki adımlar izlenir.

## Minikube Çok Düğümlü Cluster Senaryoları

> `--nodes` toplam düğüm sayısını belirtir: buna **1 control-plane (master)** dahildir.  
> Örneğin `--nodes=3`, 1 control-plane ve 2 worker oluşturur. Aşağıdaki örneklerde Docker driver ve `minikube` profili kullanılmıştır.

### 1. Çalışan tek control-plane’li cluster’a 1 worker ekleme

```bash
minikube node add -p minikube
kubectl --context=minikube get nodes -o wide
```
### 2. Çalışan tek control-plane’li cluster’a birden fazla worker ekleme
İki worker eklemek için:

```bash
minikube node add -p minikube
minikube node add -p minikube
kubectl --context=minikube get nodes -o wide
```
Daha fazla worker eklemek için minikube node add -p minikube komutunu gereken sayıda tekrarlayın.

### 3. Durdurulmuş cluster’ı başlatırken 1 worker oluşturma
Toplam iki düğüm: 1 control-plane ve 1 worker.

```bash
minikube start --driver=docker --nodes=2 -p minikube
kubectl --context=minikube get nodes -o wide
```
### 4. Durdurulmuş cluster’ı başlatırken birden fazla worker oluşturma
Örneğin toplam üç düğüm: 1 control-plane ve 2 worker.

```bash
minikube start --driver=docker --nodes=3 -p minikube
kubectl --context=minikube get nodes -o wide
```
kubectl get nodes çıktısında worker düğümlerinin ROLES alanı bazı sürümlerde <none> görünebilir; bu normaldir. Her worker için minikube node add işlemi cluster’a bir düğüm ekler.

### 1. K8s İçin Terraform Altyapısının Kurulması
Kubernetes'i rahat çalıştırabilmesi için `t3.medium` tipinde ve 20GB diskli bir sunucu Terraform ile inşa edildi. İlgili güvenlik grubunda SSH (22) ve NodePort uygulamaları için (30000-32767) port aralığı açıldı. Dün oluşturulan `ansible-ssh-key` sunucuya bağlandı.

### 2. K8s Sunucusuna Bağlantı ve Araç Kurulumları
Oluşturulan yeni sunucuya SSH ile bağlanılarak sırasıyla şu araçlar kuruldu:
* **Docker Motoru:** `sudo apt install docker.io` ile kurulup yetkilendirildi.
* **Kubectl:** İndirilip çalıştırılabilir yetkisi verilerek `/usr/local/bin` dizinine taşındı.
* **Minikube:** İndirilip sistem yoluna eklendi ve `minikube start --driver=docker` komutuyla Kubernetes cluster'ı ayağa kaldırıldı.
* *Kurulum `kubectl get nodes` komutu ile (Ready durumu) doğrulandı.*

### 3. Declarative Pod Oluşturulması (nginx-pod.yaml)
Kubernetes'e Nginx imajını kullanarak bir Pod oluşturmasını söyleyen Manifest dosyası yazıldı ve `kubectl apply -f` komutu ile uygulandı.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: yaml-nginx-pod
  labels:
    app: web
spec:
  containers:
  - name: nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
```

### 4. Dışarıya Açılma - Service Oluşturulması (nginx-service.yaml)
Pod'a dışarıdan (EC2 üzerinden) erişebilmek için 30080 portunu açan bir Service objesi yaratıldı:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### 5. Port Yönlendirme ve Test
Minikube'un Docker içindeki izole yapısını aşmak için EC2 ana makinesi ile Minikube servisi arasında köprü kuruldu:
```bash
kubectl port-forward --address 0.0.0.0 svc/nginx-service 30080:80
```
*İşlem sonucunda dış bilgisayardaki tarayıcıdan EC2'nin public IP adresi ve 30080 portu kullanılarak Nginx karşılama sayfasına başarıyla ulaşıldı.*


# 🚀 Gün 15: Orchestration - Kubernetes Deployment ve ReplicaSet Mimarisi

Bugün, Kubernetes üzerinde uygulamaların nasıl kesintisiz, ölçeklenebilir ve hatalara karşı dirençli hale getirildiğini öğrendik. Tekil ve "ölümlü" Pod'ları manuel yönetmek yerine, bu işi otomatize eden **Deployment** ve **ReplicaSet** objelerinin gücünü kullanarak "Sıfır Kesinti" (Zero-Downtime) prensibini uygulamalı olarak test ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Hiyerarşik K8s Mimarisi:** `Deployment -> ReplicaSet -> Pod` ilişkisinin kavranması ve uygulamaların doğrudan Pod yerine Deployment manifestoları ile yönetilmesinin önemi.
2. **Self-Healing (Oto-İyileştirme):** ReplicaSet'in, belirlenen sayıdaki Pod'un (örneğin 3 adet) her zaman ayakta kalmasını sağlama garantisi ve çöken/silinen Pod'ların saniyeler içinde otomatik olarak yeniden oluşturulması.
3. **Rolling Update (Sıfır Kesinti ile Güncelleme):** Uygulamanın yeni bir versiyonuna geçiş yaparken, eski Pod'ların tümünün aynı anda kapatılmayıp; yenileri ayağa kalktıkça eskilerinin kademeli olarak silinmesi mantığı.
4. **Rollback (Geri Alma) ve Hata Yönetimi:** Hatalı veya var olmayan bir imajın (`ImagePullBackOff`) canlıya alınmaya çalışıldığında Kubernetes'in süreci nasıl durdurduğu ve `rollout undo` komutu ile sistemin anında stabil eski sürüme nasıl döndürüldüğü.

---

## ⚙️ Uygulama Adımları

### 1. Deployment Objesinin Oluşturulması
Mevcut Terraform + Minikube altyapısı üzerinde `day-15` klasörü oluşturularak, 3 replikalı (kopya) bir Nginx Deployment'ı yazıldı:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx-container
        image: nginx:latest
        ports:
        - containerPort: 80
```
*Manifest `kubectl apply -f nginx-deployment.yaml` komutu ile uygulandı ve `kubectl get deploy,rs,pods` ile hiyerarşi gözlemlendi.*

### 2. Kaos Mühendisliği (Self-Healing Testi)
Sistemin tepkisini ölçmek için çalışan Pod'lardan biri bilinçli olarak silindi (`kubectl delete pod <POD_ISMI>`). ReplicaSet'in durumu anında fark edip saniyeler içinde eksilen Pod'un yerine yenisini ayağa kaldırdığı doğrulandı.

### 3. Sürüm Güncelleme (Rolling Update) Testi
Deployment dosyasındaki imaj etiketi `nginx:1.25.0` olarak değiştirilip K8s'e iletildi. `kubectl rollout status deployment/nginx-deployment` komutu ile kesintisiz geçiş süreci canlı olarak izlendi.

### 4. Hata Simülasyonu ve Rollback (Geri Alma)
Dosyaya kasıtlı olarak `nginx:olmayan-bozuk-surum` yazılarak hatalı bir sürüm çıkışı simüle edildi. K8s'in bozuk Pod'ları başlatamadığı için eski Pod'ları silmeyi durdurduğu gözlemlendi. Ardından hayat kurtaran şu komut ile sistem güvenli versiyona geri döndürüldü:
```bash
kubectl rollout undo deployment/nginx-deployment
```
*Geri dönüş sonrasında sistemin 3 stabil Pod ile hizmet vermeye devam ettiği `kubectl get pods` komutu ile doğrulandı.*

# 🚀 Gün 16: Orchestration - Helm (Kubernetes Paket Yöneticisi)

Bugün, Kubernetes üzerinde uygulamaları kurmanın, güncellemenin ve yönetmenin en modern ve standart yolu olan **Helm**'i öğrendik. Onlarca satırlık karmaşık YAML dosyalarını elle yazmak yerine, "Chart" adı verilen hazır paketleri kullanarak devasa sistemleri (Redis, Nginx vb.) tek komutla K8s ortamımıza nasıl entegre edeceğimizi ve kendi ihtiyaçlarımıza göre nasıl özelleştireceğimizi pratik ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Helm Mimarisini Anlama:** Linux'taki `apt` veya Node.js'teki `npm` gibi, Kubernetes ekosisteminin paket yöneticisi olan Helm'in temel çalışma mantığının kavranması.
2. **Repo (Depo) Yönetimi:** Endüstri standardı olan güvenilir Chart depolarının (Bitnami) K8s ortamına eklenmesi ve güncellenmesi.
3. **Hızlı Kurulum ve Temizlik:** Karmaşık yapıların (Örn: Redis) `helm install` ile tek komutla ayağa kaldırılması ve `helm uninstall` ile arkasında hiçbir kalıntı bırakmadan saniyeler içinde temizlenmesi.
4. **Özelleştirme (values.yaml):** Hazır şablonların, `values.yaml` dosyası kullanılarak kendi altyapı ihtiyaçlarımıza göre (Replika sayısı, NodePort ağ yapılandırması vb.) manipüle edilmesi.

---

## ⚙️ Uygulama Adımları

### 1. Helm Kurulumu ve Repo Yapılandırması
K8s (Minikube) sunucusuna Helm'in resmi kurulum scripti kullanılarak kurulum yapıldı ve sektör standartı olan Bitnami deposu eklendi:
```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh

helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

### 2. Standart Kurulum ve Kaldırma Testi (Redis)
Helm'in gücünü görmek için Redis veritabanı tek komutla K8s cluster'ına kuruldu ve ardından sistemden temizlendi:
```bash
helm install benim-redisim bitnami/redis
# Kurulan tüm objeler incelendikten sonra temizlendi:
helm uninstall benim-redisim
```

### 3. Özelleştirilmiş Nginx Kurulumu (values.yaml)
Nginx web sunucusunun varsayılan ayarlarını ezmek için `day-16` klasörü altında `my-nginx-values.yaml` adlı bir konfigürasyon dosyası oluşturuldu:
```yaml
replicaCount: 2
service:
  type: NodePort
```
Bu ayar dosyası `-f` parametresiyle Helm'e verilerek özelleştirilmiş kurulum gerçekleştirildi:
```bash
helm install ozel-sunucum bitnami/nginx -f my-nginx-values.yaml
```

### 4. Doğrulama ve Ağ Erişimi (Port-Forwarding)
Kurulumun ardından `kubectl get pods` ile 2 adet replikanın çalıştığı ve `kubectl get svc` ile servise rastgele bir NodePort atandığı doğrulandı. 
Son olarak dışarıdan erişim için EC2 ile Minikube arasına port köprüsü kurularak test edildi:
```bash
kubectl port-forward --address 0.0.0.0 svc/ozel-sunucum-nginx <ATANAN_RASTGELE_PORT>:80
```
*Test sonucunda tarayıcıdan EC2 Public IP adresi kullanılarak özelleştirilmiş Nginx sunucusuna başarıyla ulaşıldı.*

# 🚀 Gün 17: Orchestration - Kubernetes Ingress ve Ağ Yönetimi (Path-Based Routing)

Bugün, Kubernetes kümelerindeki uygulamaları dış dünyaya açmanın en profesyonel yolu olan **Ingress Controller** mimarisini öğrendik. Her uygulama için güvenlik duvarında ayrı bir port (`NodePort`) açmanın getirdiği karmaşa ve güvenlik risklerinden kurtularak; tüm trafiği tek bir noktadan alıp URL yollarına (Path) göre içerideki kapalı (`ClusterIP`) servislere yönlendiren "Trafik Polisi" yapısını inşa ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Ingress Mimarisi (L7 Yönlendirme):** Dışarıdan gelen HTTP/HTTPS isteklerinin, alan adına (Host) veya URL yoluna (Path) göre K8s içindeki doğru servislere nasıl yönlendirildiğinin kavranması.
2. **Minikube Addons (Eklentiler):** Minikube'un sunduğu yerleşik eklentiler sayesinde karmaşık Ingress Controller kurulumunun (Nginx Ingress) tek komutla aktifleştirilmesi.
3. **ClusterIP ile İç Güvenlik:** Uygulamaların dışarıdan doğrudan erişime kapatılarak sadece K8s iç ağında (ClusterIP) çalıştırılması ve dış dünyanın sadece Ingress ile muhatap edilmesi.
4. **Path-Based Routing (Yola Dayalı Yönlendirme):** Aynı IP/Port üzerinden gelen isteklerin `/elma` ve `/armut` gibi URL eklerine bakılarak farklı mikroservislere (Pod'lara) dağıtılması.

---

## ⚙️ Uygulama Adımları

### 1. Ingress Controller'ın Aktifleştirilmesi
Terraform ile kurulan K8s (Minikube) sunucusunda, Ingress trafiğini yönetecek Nginx Controller eklentisi yerleşik komutla aktif edildi:
```bash
minikube addons enable ingress
```
*Arka planda `ingress-nginx` namespace'i altında çalışan controller pod'ları `kubectl get pods -n ingress-nginx` ile doğrulandı.*

### 2. Mikroservislerin (Backend) Kurulumu
Birbirinden izole çalışan ve sadece K8s içinden erişilebilen (`ClusterIP` türünde) iki farklı web uygulaması (Elma ve Armut) tek bir YAML manifestosuyla (`uygulamalar.yaml`) sisteme yüklendi. 

**`uygulamalar.yaml` İçeriği:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elma-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elma
  template:
    metadata:
      labels:
        app: elma
    spec:
      containers:
      - name: elma
        image: hashicorp/http-echo
        args: ["-text=Elma sayfasina hosgeldiniz!"]
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: elma-service
spec:
  selector:
    app: elma
  ports:
  - port: 5678
    targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: armut-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: armut
  template:
    metadata:
      labels:
        app: armut
    spec:
      containers:
      - name: armut
        image: hashicorp/http-echo
        args: ["-text=Armut sayfasina hosgeldiniz!"]
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: armut-service
spec:
  selector:
    app: armut
  ports:
  - port: 5678
    targetPort: 5678
```

Manifest dosyasını uygulamak için şu komut kullanıldı:
```bash
kubectl apply -f uygulamalar.yaml
```

### 3. Ingress Yönlendirme Kurallarının Yazılması (`ingress.yaml`)
Gelen trafikleri ayırt edecek Ingress kuralları tanımlandı ve sisteme uygulandı. Bu yapılandırma ile K8s'e şu talimat verildi:
* Eğer istek `/elma` yoluna gelirse trafiği `elma-service`'e gönder.
* Eğer istek `/armut` yoluna gelirse trafiği `armut-service`'e gönder.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: meyve-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - http:
      paths:
      - path: /elma
        pathType: Prefix
        backend:
          service:
            name: elma-service
            port:
              number: 5678
      - path: /armut
        pathType: Prefix
        backend:
          service:
            name: armut-service
            port:
              number: 5678
```

### 4. Dış Erişim ve Test
Minikube'un izole ortamını EC2 sunucusuna bağlamak için Ingress Controller'ın 80 portu dışarıya köprülendi:
```bash
kubectl port-forward --address 0.0.0.0 -n ingress-nginx svc/ingress-nginx-controller 30080:80
```
*Test sonucunda, tarayıcı üzerinden EC2'nin 30080 portuna bağlanılarak URL sonuna eklenen `/elma` ve `/armut` yolları ile doğru mikroservislere ulaşıldığı başarıyla teyit edildi.*

# 🚀 Gün 18: Orchestration - Kubernetes ConfigMap ve Secrets (Yapılandırma ve Şifre Yönetimi)

Bugün, uygulamalarımızın yapılandırma ayarlarını ve hassas verilerini (şifreler, API anahtarları) Docker imajlarından ve Pod manifestolarından soyutlamayı öğrendik. Modern "12-Factor App" prensiplerine uygun olarak, tehlikesiz ayarlar için **ConfigMap**, şifreli veriler için ise **Secret** objelerini kullanarak bu verileri uygulamamıza (Pod'a) ortam değişkeni (Environment Variable) olarak güvenle enjekte ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Yapılandırma Yönetimi (ConfigMap):** Veritabanı URL'si, dil seçenekleri gibi gizlilik gerektirmeyen konfigürasyonların merkezi bir K8s objesi olarak yönetilmesi.
2. **Hassas Veri Yönetimi (Secrets):** Veritabanı parolaları gibi hassas verilerin `Base64` formatında kriptolanarak K8s sisteminde güvenli bir şekilde (Opaque türünde) saklanması.
3. **Pod İçi Enjeksiyon:** Oluşturulan ConfigMap ve Secret objelerindeki verilerin, `env` ve `valueFrom` parametreleri ile Pod içerisindeki konteynerlere ortam değişkeni (Environment Variable) olarak dinamik şekilde aktarılması.
4. **Otomatik Çözümleme (Decoding):** Secret içinde Base64 olarak saklanan şifrenin, Pod içine aktarılırken Kubernetes tarafından otomatik olarak çözülmesi (decode) ve uygulamanın şifreyi açık metin olarak okuyabilmesi.

---

## ⚙️ Uygulama Adımları

### 1. ConfigMap Oluşturulması
Uygulamanın tehlikesiz ayarlarını tutmak için `configmap.yaml` dosyası oluşturuldu ve K8s'e uygulandı:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: uygulama-ayarlari
data:
  VERITABANI_URL: "mysql-sunucusu.local"
  DIL: "tr_TR"
```

### 2. Şifreleme ve Secret Oluşturulması
Hassas veri olan veritabanı şifresi (`cokgizlisifrem123`) terminal üzerinden Base64 formatına dönüştürülerek (`echo -n "cokgizlisifrem123" | base64`) `secret.yaml` dosyası hazırlandı:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: veritabani-sifresi
type: Opaque
data:
  DB_SIFRE: Y29rZ2l6bGlzaWZyZW0xMjM=
```

### 3. Değerlerin Pod'a Enjekte Edilmesi
Hazırlanan ConfigMap ve Secret objelerini içine çekecek bir test Pod'u (`test-pod.yaml`) yaratıldı:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-test-pod
spec:
  containers:
  - name: test-container
    image: alpine
    command: ["sleep", "3600"]
    env:
    - name: KULLANILACAK_URL
      valueFrom:
        configMapKeyRef:
          name: uygulama-ayarlari
          key: VERITABANI_URL
    - name: KULLANILACAK_SIFRE
      valueFrom:
        secretKeyRef:
          name: veritabani-sifresi
          key: DB_SIFRE
```

### 4. Başarım Testi ve Doğrulama
Pod ayağa kalktıktan sonra `kubectl exec -it config-test-pod -- sh` komutuyla Pod'un terminaline girildi. 
İçeride `echo $KULLANILACAK_URL` ve `echo $KULLANILACAK_SIFRE` komutları çalıştırılarak, Kubernetes'in Base64 şifresini otomatik çözdüğü ve verileri konteynere başarıyla aktardığı doğrulandı.

# 🚀 Gün 19: Orchestration - Kubernetes Kalıcı Depolama (Persistent Volume & PVC)

Bugün, Kubernetes üzerinde çalışan uygulamaların (özellikle veritabanlarının) "ölümlü" (ephemeral) yapısından kaynaklanan veri kaybı riskini nasıl ortadan kaldıracağımızı öğrendik. Depolama (Disk) ile İşlem (Pod) katmanlarını birbirinden ayırarak, uygulamanın çökmesi veya silinmesi durumunda bile verilerin güvenle saklanmasını sağlayan **PV** ve **PVC** mimarisini uygulamalı olarak test ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Kalıcı Depolama İhtiyacı:** Pod'ların varsayılan olarak verileri geçici tuttuğunun ve silindiklerinde verilerin de tamamen kaybolduğunun (Stateless yapı) anlaşılması.
2. **Persistent Volume (PV):** K8s kümesindeki veya buluttaki (AWS EBS vb.) fiziksel depolama alanının (disk) sisteme bir kaynak olarak tanıtılması.
3. **Persistent Volume Claim (PVC):** Uygulamaların (Pod'ların) diske doğrudan değil, bir talep fişi (PVC) aracılığıyla bağlanarak "Bana X GB alan tahsis et" demesinin mantığının kavranması.
4. **Kıyamet Senaryosu (Data Persistence):** Oluşturulan PVC'nin Pod'a `volumeMounts` ile bağlanması ve Pod silinip yeniden yaratıldığında bile diske yazılan verilerin hayatta kalmasının (Stateful yapı) test edilmesi.

---

## ⚙️ Uygulama Adımları

### 1. Persistent Volume (PV) Oluşturulması
Minikube'un kendi içindeki bir dizini (`/mnt/data`) diskmiş gibi kullanarak 1 GB kapasiteli bir PV objesi yaratıldı ve K8s'e uygulandı:
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  hostPath:
    path: "/mnt/data"
```

### 2. Talep Fişinin (PVC) Hazırlanması
Uygulamanın PV'yi kullanabilmesi için bir Persistent Volume Claim (`pvc.yaml`) oluşturuldu. Manifest uygulandıktan sonra diskin durumunun `Bound` (Eşleşti) olduğu teyit edildi:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
```

### 3. Pod'un Diske Bağlanması ve Veri Yazımı
Oluşturulan PVC'yi kullanan bir Nginx Pod'u (`pod.yaml`) ayağa kaldırıldı. Burada diskin `/usr/share/nginx/html` dizinine bağlanması sağlandı:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: veri-test-pod
spec:
  containers:
    - name: web
      image: nginx
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: kalici-disk
  volumes:
    - name: kalici-disk
      persistentVolumeClaim:
        claimName: my-pvc
```
Pod çalıştıktan sonra `kubectl exec` ile içine girilerek disk alanına bir HTML dosyası yazıldı:
```bash
kubectl exec -it veri-test-pod -- sh -c "echo 'BU VERI ASLA SILINMEZ!' > /usr/share/nginx/html/index.html"
```

### 4. Kıyamet Testi (Veri Kaybı Simülasyonu)
Veri kaybını test etmek için `veri-test-pod` objesi kasıtlı olarak silindi (`kubectl delete pod`). Aynı Pod manifest dosyasıyla tekrar yaratıldığında ve içi kontrol edildiğinde, diske yazılan verinin kaybolmadığı başarıyla ispatlandı:
```bash
kubectl exec -it veri-test-pod -- cat /usr/share/nginx/html/index.html
# Başarılı Çıktı: BU VERI ASLA SILINMEZ!
```

# 🚀 Gün 20: Orchestration - Kubernetes Namespaces ve Resource Limits (İzole Ortamlar ve Kaynak Yönetimi)

Bugün, tek bir Kubernetes kümesini (cluster) birden fazla takımın veya ortamın (Dev, Test, Prod) güvenle ve çakışmadan kullanabilmesi için K8s kaynak yönetimini öğrendik. Ayrıca "Gürültücü Komşu" (Noisy Neighbor) problemini önlemek adına, Pod'lara donanım sınırları (CPU ve RAM kotaları) koyarak altyapı güvenliğini ve stabilitesini sağladık.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Namespaces (Sanal Kümeler):** Aynı fiziksel K8s kümesi içinde birbirinden tamamen izole sanal alanlar yaratarak, kaynakların ve objelerin (Pod, Service, Secret vb.) birbirine karışmasını engelleme.
2. **Resource Requests (Garanti Edilen Kaynaklar):** Kubernetes'e "Bu Pod'un çalışabilmesi için sistemde en az şu kadar boş CPU ve RAM olmalı, yoksa Pod'u başlatma (Pending)" deme mantığı.
3. **Resource Limits (Kaynak Sınırları):** Kötü yazılmış bir kodun bellek sızıntısı (Memory Leak) yaparak tüm sunucuyu çökertmesini engellemek için Pod'a üst sınırlar koyma ve sınırı aşarsa Pod'un sistem tarafından öldürülmesi (OOMKilled) mekanizması.
4. **Namespace Bazlı Sorgulama:** Varsayılan olarak `default` alanında çalışan `kubectl` komutlarını, `-n` parametresi ile spesifik izole alanlara yönlendirme.

---

## ⚙️ Uygulama Adımları

### 1. Sanal Kümelerin (Namespaces) Oluşturulması
Farklı ortamları simüle etmek için Geliştirme (`dev-ortami`) ve Canlı (`prod-ortami`) adında iki farklı namespace yaratıldı:
```bash
kubectl create namespace dev-ortami
kubectl create namespace prod-ortami
# Oluşturulan alanlar şu komutla teyit edildi:
kubectl get namespaces
```

### 2. Kaynak Sınırları Tanımlanmış Pod Manifestosu
`dev-ortami` namespace'inde çalışacak ve maksimum 128MB RAM / 0.5 CPU kullanabilecek şekilde sınırlandırılmış bir Nginx manifestosu (`sinirli-pod.yaml`) hazırlandı:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kucuk-nginx
  namespace: dev-ortami
spec:
  containers:
  - name: web
    image: nginx
    resources:
      requests:
        memory: "64Mi"   # K8s'ten garanti istenen minimum RAM
        cpu: "250m"      # K8s'ten garanti istenen minimum CPU (250 millicores = 0.25 CPU)
      limits:
        memory: "128Mi"  # Pod'un aşamayacağı maksimum RAM limiti
        cpu: "500m"      # Pod'un aşamayacağı maksimum CPU limiti (0.5 CPU)
```
*(Bu manifest dosyası `kubectl apply -f sinirli-pod.yaml` komutu ile sisteme uygulandı).*

### 3. İzole Alanda Gözlem ve Doğrulama
Pod, varsayılan alanda olmadığı için standart `get pods` komutuyla görünmedi. Belirli bir namespace'i sorgulamak ve atanan sınırları doğrulamak için şu komutlar kullanıldı:
```bash
# Sadece dev-ortami içindeki podları listeler:
kubectl get pods -n dev-ortami

# Pod'a atanan kotaları ve sınırları (Limits/Requests) detaylıca inceler:
kubectl describe pod kucuk-nginx -n dev-ortami
```
*Çıktıda CPU ve Memory için belirlenen `Requests` ve `Limits` değerlerinin K8s tarafından başarıyla işlendiği doğrulandı.*

# 🚀 Gün 21: Orchestration - Kubernetes Liveness ve Readiness Probes (Sağlık Kontrolleri)

Bugün, Kubernetes'in uygulamalarımızı sadece "çalışıyor" (PID 1) olarak görmesinin ötesine geçerek, uygulamanın "gerçekten sağlıklı ve hizmet vermeye hazır" olup olmadığını nasıl anladığını öğrendik. Uygulamaları körü körüne çalıştırmak yerine **Liveness** ve **Readiness** sondaları (probes) ekleyerek sistemin kendi kendini denetleyen otonom bir yapıya dönüşmesini sağladık. 

Ayrıca, SRE (Site Reliability Engineering) bakış açısıyla her hatada "otomatik reset" atmanın tehlikelerini ve sektördeki öncü firmaların bu durumla nasıl başa çıktığını analiz ettik.

---

## 🎯 Günün Öğrenim Hedefleri ve Kazanımları

1. **Readiness Probe (Hazır Olma Durumu):** Uygulamanın müşteri trafiği almaya hazır olup olmadığını denetleyen mekanizma. Başarısız olursa K8s Pod'u öldürmez, sadece Service'ten (yönlendirmeden) çıkararak trafiği keser.
2. **Liveness Probe (Hayatta Kalma Durumu):** Uygulamanın kilitlenip kilitlenmediğini (deadlock) denetleyen mekanizma. Başarısız olursa K8s acımasızca Pod'u öldürür ve yeniden başlatır.
3. **CrashLoopBackOff Analizi:** K8s'in sürekli çöken bir Pod'u "Exponential Backoff" (artan bekleme süreleri) mantığıyla nasıl yönettiğinin gözlemlenmesi.

---

## ⚙️ Uygulama Adımları

### 1. Kaos Simülasyonu (Probes Manifestosu)
İlk 30 saniye boyunca sağlıklı çalışan, ardından içindeki sağlık dosyasını (`/tmp/saglikli.txt`) silerek içeriden bozulan bir test Pod'u (`probes.yaml`) yaratıldı:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: saglik-testi-podu
spec:
  containers:
  - name: app
    image: busybox
    args:
    - /bin/sh
    - -c
    - "touch /tmp/saglikli.txt && sleep 30 && rm -f /tmp/saglikli.txt && sleep 600"
    
    # Doktor 1: Trafik Almaya Hazır Mı?
    readinessProbe:
      exec:
        command: ["cat", "/tmp/saglikli.txt"]
      initialDelaySeconds: 5
      periodSeconds: 5
      
    # Doktor 2: Uygulama Yaşıyor Mu?
    livenessProbe:
      exec:
        command: ["cat", "/tmp/saglikli.txt"]
      initialDelaySeconds: 5
      periodSeconds: 5
```

### 2. Canlı İzleme ve K8s Müdahalesi
Manifesto K8s'e uygulandıktan sonra `kubectl get pods -w` komutu ile Pod'un yaşam döngüsü saniye saniye izlendi.
* İlk aşamada problar başarılı oldu ve Pod `1/1 Running` (Trafik alıyor) durumuna geçti.
* 30. saniyenin sonunda dosya silinince önce Readiness patladı ve durum `0/1 Running` oldu (Trafik kesildi).
* Hemen ardından Liveness patladı ve K8s müdahale ederek Pod'u **RESTART** etti. Sistem kendi kendini iyileştirdi.

---

## 💡 SRE (Site Reliability Engineering) ve Endüstri Standartları

Körü körüne "Liveness Probe" eklemek ve sürekli reset atmak sistemleri felakete (Cascading Failure) sürükleyebilir. Endüstri standartlarında şu kurallar uygulanır:

1. **Sorumlulukların Ayrımı (Altın Kural):** Dış bağımlılıklar (Veritabanı, Redis vb.) *asla* Liveness Probe ile kontrol edilmez. Veritabanı yavaşladığında tüm Pod'ların aynı anda resetlenmesini önlemek için bu kontroller sadece Readiness Probe'a bırakılır.
2. **Gözlemlenebilirlik (Observability):** Sürekli restart eden Pod'lar (CrashLoopBackOff) kaderine terk edilmez. Prometheus/Grafana gibi araçlarla izlenerek, üst üste restart durumunda DevOps ekibine otomatik PagerDuty/Slack alarmları düşürülür.
3. **Otomatik Rollback:** Sürekli çöken ve sağlık problarını geçemeyen yeni versiyonlar, CI/CD araçları (ArgoCD, Jenkins) tarafından fark edilerek saniyeler içinde bir önceki stabil versiyona otomatik döndürülür.

## 📅 Day 22: AWS EKS Kurulumu, IAM Yapılandırması, Node Group ve FinOps (Maliyet Yönetimi)

> 🎯 **Günün Amacı:** Terraform kullanarak AWS üzerinde sıfırdan bir VPC kurgulamak, EKS (Elastic Kubernetes Service) cluster'ının ihtiyaç duyduğu özel IAM (Kimlik ve Erişim Yönetimi) rollerini manuel oluşturmak, Node Group'ları ayağa kaldırmak ve bulut maliyetlerini yönetmek (FinOps) için AWS Bütçe Alarmı yapılandırmak.

### 📚 Özet Ders Notu

Kubernetes kümesini (EKS) AWS üzerinde hazır bir sihirbazla kurmak yerine, perde arkasında nelerin çalıştığını anlamak için tüm altyapıyı bileşenlerine ayırdık. Bu laboratuvarda; EKS kümesinin AWS servisleriyle konuşabilmesi için **Cluster IAM Rolünü**, Worker Node'ların (EC2) ağ ve container kayıt defterine (ECR) erişebilmesi için **Node IAM Rolünü** ve kaynak tüketimini yönetecek olan **Node Group** yapılandırmasını ayrı Terraform dosyaları olarak kodladık. İşimiz bittiğinde ise FinOps prensipleri gereği tüm altyapıyı tek komutla temizleyip maliyet kontrolünü sağladık.

---

### 🛠️ Hands-On Lab: EKS Altyapısı, IAM Roller ve FinOps Pratiği

#### 1. Terraform Ağ ve Sağlayıcı Yapılandırması (`provider.tf` & `vpc.tf`)

Mimarimizi yüksek erişilebilirlik (HA) adına iki farklı Availability Zone'a yaydık.

**`provider.tf`**
```hcl
provider "aws" {
  region = "us-east-1"
} 
```
**`vpc.tf`**
```
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "devops-journey-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]

  # Worker Node'ların internete çıkabilmesi için NAT Gateway
  enable_nat_gateway = true
  single_nat_gateway = true 
  
  tags = {
    "kubernetes.io/cluster/devops-journey-cluster" = "shared"
  }
}
```

#### 2. IAM Rolleri ve İzinlerin Oluşturulması (iam.tf)
EKS'in ve EC2 sunucularının (Worker Nodes) AWS içinde yetkilendirilebilmesi için gerekli olan rol ve politikalar:

```
# 1. EKS Cluster için IAM Rolü (Control Plane)
resource "aws_iam_role" "eks_cluster_role" {
  name = "eks-cluster-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "eks.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.eks_cluster_role.name
}

# 2. Worker Node'lar için IAM Rolü (EC2 Instances)
resource "aws_iam_role" "eks_node_role" {
  name = "eks-node-group-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

# Worker Node'ların ihtiyaç duyduğu 3 temel AWS politikası
resource "aws_iam_role_policy_attachment" "eks_worker_node_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.eks_node_role.name
}

resource "aws_iam_role_policy_attachment" "eks_cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.eks_node_role.name
}

resource "aws_iam_role_policy_attachment" "eks_container_registry_readonly" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.eks_node_role.name
}
```

#### 3. EKS Cluster Oluşturulması (eks-cluster.tf)
Oluşturduğumuz IAM rolünü kullanarak EKS Control Plane'i (Yönetim Düzlemini) ayağa kaldırıyoruz:

```
resource "aws_eks_cluster" "devops_journey_cluster" {
  name     = "devops-journey-cluster"
  role_arn = aws_iam_role.eks_cluster_role.arn
  version  = "1.30"

  vpc_config {
    subnet_ids = module.vpc.private_subnets
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]
}
```

#### 4. EKS Node Group Oluşturulması (eks-node-group.tf)  
Uygulamalarımızın (Pod'larımızın) üzerinde koşacağı fiziksel kaynakları (t3.medium) ve scaling (ölçeklendirme) kapasitesini tanımlıyoruz:

```
resource "aws_eks_node_group" "general" {
  cluster_name    = aws_eks_cluster.devops_journey_cluster.name
  node_group_name = "general-node-group"
  node_role_arn   = aws_iam_role.eks_node_role.arn
  subnet_ids      = module.vpc.private_subnets

  scaling_config {
    desired_size = 1
    max_size     = 2
    min_size     = 1
  }

  instance_types = ["t3.medium"]

  # IAM rol atamaları tamamlanmadan Node Group oluşturulmasın!
  depends_on = [
    aws_iam_role_policy_attachment.eks_worker_node_policy,
    aws_iam_role_policy_attachment.eks_cni_policy,
    aws_iam_role_policy_attachment.eks_container_registry_readonly,
  ]
}
```

#### 5. Altyapıyı Ayağa Kaldırma (Deployment Adımları)
Tüm TF dosyalarımızı derlemek ve AWS üzerinde inşa etmek için:

```
terraform init
terraform plan
terraform apply --auto-approve
```

#### 6. EKS'e Bağlanma ve Doğrulama
Cluster ayağa kalktıktan sonra kubectl ile yönetebilmek için makinemizi yapılandırıyoruz:

```
aws eks update-kubeconfig --region us-east-1 --name devops-journey-cluster
kubectl get nodes
```

#### 7. FinOps: Altyapı Temizliği (Teardown)
Maliyet yazmaması için test bittiğinde kaynaklar anında silinmelidir:

```
terraform destroy --auto-approve
```

## 💡 Troubleshooting: 
Eğer AWS Management Console'dan manuel silme yaptıysanız ve terraform destroy hata verirse, dizindeki .terraform klasörünü ve terraform.tfstate dosyalarını silerek state hafızasını sıfırlayabilirsiniz.

#### 8. AWS Bütçe Alarmı (Billing Alarms) Kurulumu
AWS Console -> Billing and Cost Management -> Budgets

Monthly cost budget (Aylık maliyet bütçesi) seçildi.

Limit $10 olarak belirlendi ve uyarı e-postası eklendi.

## 📅 Day 23: ArgoCD ile GitOps Mimarisine Giriş

> 🎯 **Günün Amacı:** CI/CD pipeline'ımızın dağıtım (Deployment) aşamasını evrimleştirerek GitOps felsefesine geçiş yapmak ve Kubernetes yönetiminde endüstri standardı olan ArgoCD'nin kurulumunu Minikube üzerinde tamamlamak.

### 📚 Özet Ders Notu
GitOps Nedir?: Sistemin istenen durumu (Desired State) ile mevcut durumunun (Actual State) tek ve mutlak doğruluğunun (Single Source of Truth) Git reposu olarak kabul edildiği operasyonel modeldir.

Push vs. Pull Deployments:

Geleneksel (Push): Jenkins'in dışarıdan Kubernetes'e bağlanarak yetkilerle komut koşturması.

GitOps (Pull): Jenkins'in sadece Git reposunu güncellemesi, K8s içindeki ArgoCD'nin bu Git reposunu dinleyerek değişiklikleri içeri (pull) çekip uygulaması.

Güvenlik İzolasyonu: K8s cluster'ının dış dünyadan komut alma zorunluluğu ortadan kalktı; yetkiler dışarı sızdırılmadan cluster içerisinden yönetilmeye başlandı.

### 🛠️ Hands-On Lab: ArgoCD Kurulumu ve Arayüz Erişimi

#### 1. ArgoCD'yi Cluster'a Kurma
ArgoCD bileşenlerinin K8s içinde kendi özel alanında (namespace) çalışması için ortamı hazırladık:

```bash
# argocd namespace oluşturma
kubectl create namespace argocd

# Resmi ArgoCD manifest'lerinin uygulanması
kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)

# Pod'ların Running statüsüne geçmesini bekleme
kubectl get pods -n argocd -w
```

#### 2. İlk Giriş ve Port Yönlendirme (Port-Forwarding)
Arayüze erişebilmek için varsayılan olarak gizlenmiş admin şifresini çıkardık ve yerel ağımıza yönlendirdik:

```bash
# İlk admin şifresini Secret içinden çıkartma
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# UI'a erişim için Port-Forward başlatma
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

## 🌐 Arayüz Erişimi: 
Tarayıcıdan https://localhost:8080 adresine gidildi. Kullanıcı adı admin, şifre ise terminalden kopyalanan değer olarak kullanıldı.

# 🚀 Day-24: Jenkins, Nexus, SonarQube ve ArgoCD ile Uçtan Uca GitOps Pipeline

Bu aşamada, geleneksel **Push-Based** dağıtım modelinden modern **Pull-Based (GitOps)** mimarisine geçiş yapılmıştır. Jenkins artık doğrudan Kubernetes kümesine müdahale etmez; bunun yerine yeni Docker imajını derler, Nexus'a yükler ve GitHub'daki Kubernetes manifest (`deployment.yaml`) dosyasını günceller. Küme içerisindeki **ArgoCD**, GitHub'daki bu değişikliği algılayarak uygulamayı otomatik olarak senkronize eder.

---

## 🔄 Mimari Akış (GitOps Workflow)

1. **Checkout:** Kaynak kod GitHub deposundan çekilir.
2. **SonarQube Analysis:** Kod kalitesi ve güvenlik zafiyetleri taranır.
3. **Build Docker Image:** Uygulama `build-<BUILD_NUMBER>` dinamik etiketiyle imaj haline getirilir.
4. **Push to Nexus:** İmaj yerel Nexus Docker Registry (`localhost:8083`) üzerine yüklenir.
5. **Update Manifest (GitOps):** Jenkins, `sed` komutu ile `day-24/deployment.yaml` içindeki imaj etiketini günceller ve `[skip ci]` etiketiyle GitHub'a pushlar.
6. **ArgoCD Sync:** ArgoCD, GitHub'daki manifest değişikliğini yakalar ve Minikube üzerinde yeni pod'ları ayağa kaldırır.

---

## 📄 Nihai `Jenkinsfile`

```groovy
pipeline {
    agent any

    environment {
        // ArgoCD'nin değişiklikleri algılaması için dinamik etiket (BUILD_NUMBER)
        IMAGE_NAME = 'my-python-app'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        DOCKER_IMAGE = "${IMAGE_NAME}:${IMAGE_TAG}"
        
        // Jenkins'in imajı pushlayacağı adres (WSL/Host üzerinden)
        NEXUS_PUSH_REPO = "localhost:8083"
        PUSH_IMAGE = "${NEXUS_PUSH_REPO}/${DOCKER_IMAGE}"
        
        // Minikube'un (ArgoCD) imajı çekeceği adres (Container içinden Host'a erişim)
        NEXUS_PULL_REPO = "host.minikube.internal:8083"
        PULL_IMAGE = "${NEXUS_PULL_REPO}/${DOCKER_IMAGE}"

        // Çalışma dizini
        WORK_DIR = 'day-24/'
        
        // GitOps Entegrasyonu
        GITHUB_REPO = "[github.com/devopsjrtr/devops-journey.git](https://github.com/devopsjrtr/devops-journey.git)"
        GIT_CREDENTIAL_ID = "github-gitops-token"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Kod GitHub deposundan çekildi."
                sh 'ls -la'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    dir("${WORK_DIR}") {
                        withCredentials([string(credentialsId: 'sonar-token', variable: 'MY_SONAR_TOKEN')]) {
                            echo 'SonarQube Statik Kod Analizi Başlatılıyor...'
                            sh 'chmod -R 777 .'
                            sh 'docker run --rm --net cicd-net -e SONAR_TOKEN=' + MY_SONAR_TOKEN + ' --volumes-from jenkins -w "' + WORKSPACE + '/day-24" sonarsource/sonar-scanner-cli -Dsonar.host.url=http://sonarqube:9000 -Dsonar.projectKey=my-python-app -Dsonar.sources=.'
                        }
                    }
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                dir("${WORK_DIR}") {
                    echo "Docker İmajı Build Ediliyor: ${DOCKER_IMAGE}"
                    sh "docker build -t ${DOCKER_IMAGE} ."
                }
            }
        }
        
        stage('Push Docker Image to Nexus') {
            steps {
                echo 'Docker İmajı Nexus Repository Manager adresine yükleniyor...'
                script {
                    withCredentials([usernamePassword(credentialsId: 'nexus-docker-creds', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                        echo "Nexus'a login olunuyor..."
                        sh "echo \${NEXUS_PASS} | docker login -u \${NEXUS_USER} --password-stdin ${NEXUS_PUSH_REPO}"

                        echo "İmaj Nexus formatında etiketleniyor..."
                        sh "docker tag ${DOCKER_IMAGE} ${PUSH_IMAGE}"
                        
                        echo "İmaj Nexus'a pushlanıyor..."
                        sh "docker push ${PUSH_IMAGE}"
                    }
                }
            }
        }       
 
        stage('Test & Verify') {
            steps {
                echo 'Uygulama İmajı Doğrulanıyor...'
                sh "docker images | grep ${IMAGE_NAME}"
            }
        }

        stage('Update Manifest & Push to GitHub (GitOps)') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${GIT_CREDENTIAL_ID}", passwordVariable: 'GIT_PASSWORD', usernameVariable: 'GIT_USERNAME')]) {
                    echo "Jenkins Git kimliği tanımlanıyor..."
                    sh "git config user.email 'jenkins@devops-journey.local'"
                    sh "git config user.name 'Jenkins CI'"

                    echo "day-24/deployment.yaml içindeki imaj versiyonu güncelleniyor..."
                    sh "sed -i 's|image: ${NEXUS_PULL_REPO}/${IMAGE_NAME}:.*|image: ${PULL_IMAGE}|g' day-24/deployment.yaml"

                    echo "Değişiklik commit ediliyor ve GitHub'a pushlanıyor..."
                    sh "git add day-24/deployment.yaml"
                    sh "git commit -m 'ci: Update deployment image to ${IMAGE_TAG} [skip ci]'"
                    
                    sh "git push https://\${GIT_USERNAME}:\${GIT_PASSWORD}@${GITHUB_REPO} HEAD:main"
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline tamamlandı.'
        }
        success {
            echo "Tebrikler! Kod alındı, analiz edildi, imaj Nexus'a aktarıldı ve ArgoCD manifestosu güncellendi."
        }
        failure {
            echo 'Hata! Pipeline bir adımda başarısız oldu.'
        }
    }
}
```

---

## 🛠️ Karşılaşılan Hatalar ve Çözümleri (Troubleshooting Rehberi)

Kurulum ve entegrasyon sürecinde lokal altyapı (WSL + Minikube + Docker) ve Groovy sözdizimi kaynaklı karşılaşılan hatalar ve uygulanan çözümler aşağıda belgelenmiştir:

### 1. Groovy Kesme İşareti (Single Quote) Sözdizimi Hatası
* **Hata:** `WorkflowScript: 112: unexpected char: '''`
* **Sebep:** `post` bloğundaki `echo` mesajı tek tırnak (`'`) ile başlatılıp metin içinde Türkçe kesme işareti (`Nexus'a`) kullanıldığında Groovy dizgenin erken bittiğini varsaydı.
* **Çözüm:** İçinde kesme işareti barındıran `echo` metinleri çift tırnak (`"..."`) içine alındı.

### 2. Git Pathspec (Dosya Yolu) Uyuşmazlığı
* **Hata:** `fatal: pathspec 'k8s/deployment.yaml' did not match any files`
* **Sebep:** `sed` komutu `day-24/deployment.yaml` dosyasını güncellerken, `git add` komutunun eski klasör yapısına (`k8s/deployment.yaml`) bakması.
* **Çözüm:** `git add day-24/deployment.yaml` olarak dosya yolu eşitlendi.

### 3. WSL & Minikube Ağ İzolasyonu (Split-Horizon DNS Sorunu)
* **Hata 1 (Minikube tarafında):** `dial tcp [::1]:8083: connect: connection refused` (Minikube `localhost:8083` adresini kendi container içi sanıp Nexus'a ulaşamadı).
* **Hata 2 (Jenkins tarafında):** `lookup host.minikube.internal: no such host` (Adres `host.minikube.internal:8083` yapıldığında Jenkins bu özel Minikube DNS kaydını çözemedi).
* **Çözüm:** `Jenkinsfile` içinde **Split-Repo** stratejisi uygulandı:
  * Jenkins imajı pushlarken `NEXUS_PUSH_REPO = "localhost:8083"` adresini kullandı.
  * `deployment.yaml` içine yazılan adres ise Minikube'un host makineye erişebileceği `NEXUS_PULL_REPO = "host.minikube.internal:8083"` olarak ayarlandı.

### 4. Çok Satırlı Shell (`"""`) ve Parantez/Tırnak Çakışmaları
* **Hata:** `Syntax error: "(" unexpected` ve `expecting '}', found ''`
* **Sebep:** Çok satırlı `sh """..."""` blokları içinde hem Groovy değişkenleri (`${VAR}`) hem de maskelenmiş ortam değişkenlerinin (`\${NEXUS_PASS}`) tek tırnaklı Türkçe metinlerle birleşmesi alt kabukta (subshell) kırılmaya yol açtı. Ayrıca `stages` bloğunun kapanış parantezi eksik kaldı.
* **Çözüm:** 
  * Çok satırlı `sh` blokları yerine tek satırlık izole `sh "..."` komutlarına geçildi.
  * Şifre güvenliği için `--password-stdin` yapısına geçildi: `sh "echo \${NEXUS_PASS} | docker login -u \${NEXUS_USER} --password-stdin ${NEXUS_PUSH_REPO}"`.
  * Eksik olan `stages` kapanış parantezi (`}`) eklendi.

### 5. HTTP (Insecure Registry) ve Nexus Yetkilendirme Hatası (`ImagePullBackOff`)
* **Hata:** `http: server gave HTTP response to HTTPS client` ve ardından gelen yetki reddi (`ErrImagePull` / `ImagePullBackOff`).
* **Sebep:** Kubernetes varsayılan olarak imaj depolarıyla HTTPS üzerinden konuşmaya zorlar; ancak yerel Nexus HTTP üzerinden çalışmaktadır. Ayrıca Nexus imaj çekmek için kimlik doğrulaması beklemektedir.
* **Çözüm:**
  1. Minikube, yerel HTTP registry'sine güvenecek şekilde yeniden başlatıldı:
     ```bash
     minikube stop
     minikube start --insecure-registry="host.minikube.internal:8083"
     ```
  2. Kubernetes'in Nexus'tan imaj çekerken kimlik doğrulaması yapabilmesi için `docker-registry` tipinde bir Secret oluşturuldu ve varsayılan `ServiceAccount` üzerine yamandı:
     ```bash
     kubectl create secret docker-registry nexus-creds \
       --docker-server=host.minikube.internal:8083 \
       --docker-username=admin \
       --docker-password=<NEXUS_PASSWORD>

     kubectl patch serviceaccount default -p '{"imagePullSecrets": [{"name": "nexus-creds"}]}'
     ```

### 6. Bonus: ArgoCD Admin Şifresini Kurtarma / Sıfırlama ve Uygulama Erişimi
* **ArgoCD İlk Kurulum Şifresini Okuma:**
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
  ```
* **Uygulamaya Windows Tarayıcısından Erişim (Port-Forward):**
  ```bash
  kubectl port-forward svc/my-app-svc 30050:5000
  ```
  Tarayıcı üzerinden `http://localhost:30050` adresine gidilerek uygulamanın çalıştığı doğrulandı.

# 📊 Day-25: Kubernetes Üzerinde Gözlemlenebilirlik (Prometheus, Grafana ve Loki / PLG Stack)

Uçtan uca GitOps CI/CD pipeline'ımızın tamamlanmasının ardından, küme içerisindeki kaynak tüketimini izlemek (**Monitoring**) ve uygulama loglarını merkezi olarak toplamak (**Logging**) amacıyla **PLG Stack (Promtail - Loki - Grafana)** ve **Prometheus** mimarisi kurulmuştur.

---

## 🏗️ Mimari Seçim: Neden ELK (Elasticsearch-Logstash-Kibana) Yerine PLG Stack?

Geleneksel **ELK Stack** mimarisinde Elasticsearch tüm log metinlerini tam indeksler (Full-Text Index) ve yüksek miktarda sistem kaynağı (minimum 4-8 GB RAM) tüketir. Lokal Minikube ortamında Jenkins, Nexus, SonarQube ve ArgoCD ile birlikte çalıştığında bellek yetersizliğine (`OOMKilled`) yol açmaması ve modern Cloud-Native standartlarına uyum sağlaması adına **Grafana Loki** tercih edilmiştir.

| Katman | Kullanılan Araç | Görevi |
| :--- | :--- | :--- |
| **Metrik Toplama** | **Prometheus** | Pod durumu, CPU ve RAM gibi metrikleri zaman serisi (Time Series) olarak toplar. |
| **Log Toplama** | **Promtail** | Her node üzerinde DaemonSet olarak çalışır; pod loglarını (`stdout`) okuyup Loki'ye iletir. |
| **Log Depolama** | **Grafana Loki** | Logların tamamını indekslemek yerine sadece etiketlerini (`app=my-app`) indeksleyerek düşük kaynak tüketimiyle saklar. |
| **Görselleştirme** | **Grafana** | Hem Prometheus metriklerini hem de Loki loglarını tek bir arayüzde (Single Pane of Glass) birleştirir. |

---

## 🚀 Kurulum Adımları (Helm ile)

### 1. Hazırlık ve Helm Repolarının Eklenmesi
İzleme araçlarının uygulama pod'larıyla (`default`) karışmaması için izole bir `monitoring` namespace'i oluşturulmuş ve resmi Helm depoları eklenmiştir:

```bash
mkdir -p ~/devops-journey/day-25 && cd ~/devops-journey/day-25

# Helm depolarının eklenmesi ve güncellenmesi
helm repo add prometheus-community [https://prometheus-community.github.io/helm-charts](https://prometheus-community.github.io/helm-charts)
helm repo add grafana [https://grafana.github.io/helm-charts](https://grafana.github.io/helm-charts)
helm repo update

# İzole namespace oluşturulması
kubectl create namespace monitoring
```

### 2. Prometheus ve Grafana Kurulumu (`kube-prometheus-stack`)
Prometheus, Grafana, Alertmanager ve Kubernetes metrik toplayıcılarını (`node-exporter`, `kube-state-metrics`) tek pakette kuran `kube-prometheus-stack` yüklenmiştir:

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring
```

### 3. Loki ve Promtail Kurulumu (`loki-stack`)
Mevcut Grafana kurulumunu kullanmak üzere (`grafana.enabled=false`) sadece Loki ve Promtail bileşenleri aktif edilerek kurulmuştur:

```bash
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set grafana.enabled=false \
  --set prometheus.enabled=false \
  --set promtail.enabled=true
```

### 4. Grafana Arayüzüne Erişim
Grafana `admin` şifresi Kubernetes Secret objesinden okunmuş ve servis `port-forward` ile dışarı açılmıştır:

```bash
# Admin şifresini görüntüleme (Varsayılan: prom-operator)
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo

# Port yönlendirme (http://localhost:3000)
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

* **Loki Veri Kaynağı (Data Source) Tanımı:** Grafana arayüzünde **Connections -> Data sources -> Add new data source -> Loki** adımları izlenerek URL alanına küme içi adres olan `http://loki:3100` (veya FQDN olarak `http://loki.monitoring.svc.cluster.local:3100`) tanımlanmıştır.

---

## 🖥️ Özel Gösterge Paneli (Custom Dashboard) Yapılandırması

Uygulamanın hem donanım metriklerini hem de canlı loglarını tek ekranda izlemek için **`My-App GitOps Observability Dashboard`** adında özel bir panel oluşturulmuştur.

### Panel 1: Aktif Pod Sayısı (Durum Göstergesi)
* **Data Source:** `Prometheus`
* **Görselleştirme Tipi:** `Stat` *(Sağ üstteki `Time series` yanındaki `Change` butonuna tıklanarak seçilir)*
* **Panel Başlığı:** `Aktif Pod Sayısı (Ready)`
* **PromQL Sorgusu:**
  ```promql
  sum(kube_pod_status_ready{namespace="default", pod=~"my-app-.*", condition="true"})
  ```
* **Thresholds (Eşik Değerleri - Absolute Mode):**
  * 🟢 **`2`** -> `Green` (Grafana'da girilen sayı `>= 2` anlamına gelir; 2 ve üzeri sağlıklı pod olduğunda kutu yeşil yanar).
  * 🔴 **`Base`** -> `Red` (Pod sayısı 2'nin altına düştüğünde kutu kırmızıya döner).

### Panel 2: Pod Bellek (RAM) Kullanımı
* **Data Source:** `Prometheus`
* **Görselleştirme Tipi:** `Time series`
* **Panel Başlığı:** `my-app Pod RAM Kullanımı`
* **Standard Options -> Unit:** `Data -> bytes (IEC)` veya `megabytes`
* **PromQL Sorgusu:**
  ```promql
  sum(container_memory_working_set_bytes{namespace="default", pod=~"my-app-.*", container!="", container!="POD"}) by (pod)
  ```

### Panel 3: Pod CPU Kullanımı
* **Data Source:** `Prometheus`
* **Görselleştirme Tipi:** `Time series`
* **Panel Başlığı:** `my-app Pod CPU Kullanımı (Core)`
* **PromQL Sorgusu:**
  ```promql
  sum(rate(container_cpu_usage_seconds_total{namespace="default", pod=~"my-app-.*", container!="", container!="POD"}[2m])) by (pod)
  ```

### Panel 4: Canlı Uygulama Logları (Loki)
* **Data Source:** `Loki`
* **Görselleştirme Tipi:** `Logs`
* **Panel Başlığı:** `my-app Canlı Uygulama Logları (Loki)`
* **LogQL Sorgusu:**
  ```logql
  {app="my-app"}
  ```
* **Ek Ayarlar (Logs Options):** `Time` (Zaman damgası), `Unique labels` (Pod etiketi) ve `Wrap lines` (Satır kaydırma) aktif edilmiştir.

---

## 🛠️ Karşılaşılan Hatalar ve Çözümleri (Troubleshooting Rehberi)

### 1. Loki Veri Kaynağı Test Hatası (`Unable to connect with Loki`)
* **Hata:** Grafana'da Loki URL'si (`http://loki:3100`) yazılıp **Save & test** butonuna basıldığında `"Unable to connect with Loki. Please check the server logs for more details."` hatası alındı.
* **Teşhis:**
  1. `kubectl get pods,svc -n monitoring | grep loki` ile pod ve servislerin aktif olduğu doğrulandı.
  2. Küme içinden geçici bir pod ile Loki'nin sağlık uç noktası test edildi ve `ready` yanıtı döndüğü görüldü:
     ```bash
     kubectl run test-curl --rm -i --tty --image=curlimages/curl -n monitoring -- curl -v http://loki:3100/ready
     ```
  3. **Explore** sekmesinden Loki seçildiğinde `app` ve `namespace` etiketlerinin ve uygulama loglarının sorunsuz aktığı tespit edildi.
* **Sebep:** `kube-prometheus-stack` ile kurulan güncel Grafana sürümü (v10.4+/v11+), "Save & test" butonuna basıldığında Loki'nin yeni API uç noktalarını (`/loki/api/v1/format_query` vb.) sorgulamaktadır. Ancak `grafana/loki-stack` Helm chart'ı varsayılan olarak eski **Loki `v2.6.1`** imajını kurduğu için bu uç noktada `404 Not Found` dönmekte ve arayüzde sahte (false-positive) bir bağlantı hatası göstermektedir.
* **Çözüm:**
  * **Yöntem A (Hızlı Kullanım):** Hata sadece test butonundaki sürüm uyuşmazlığından kaynaklandığı ve ayarlar kaydedildiği için doğrudan **Explore** ve **Dashboard** ekranlarında `{app="my-app"}` sorgusuyla loglar izlenmeye devam edildi.
  * **Yöntem B (Kalıcı İmaj Güncellemesi):** İstenildiği takdirde Loki imajını güncel API uç noktalarını destekleyen `2.9.10` sürümüne yükselterek test ekranındaki uyarı tamamen giderilebilir:
    ```bash
    helm upgrade loki grafana/loki-stack -n monitoring \
      --set grafana.enabled=false \
      --set prometheus.enabled=false \
      --set promtail.enabled=true \
      --set loki.image.tag=2.9.10
    ```

### 2. Grafana Yeni Arayüzünde (UI) Görselleştirme Tipi Arama Karmaşası
* **Sorun:** Panel düzenleme ekranında sağ üstteki büyüteç (`🔍`) ikonuna tıklanıp `Stat` veya `Logs` aratıldığında sonuç çıkmaması.
* **Sebep:** Sağ üstteki büyüteç ikonu grafik tiplerini değil, mevcut panelin altındaki ayar başlıklarını (`Title`, `Tooltip`, `Legend`, `Thresholds`) filtrelemektedir.
* **Çözüm:** Görselleştirme tipini değiştirmek için büyüteç ikonuna değil, doğrudan **`Time series`** yazısının hemen yanındaki mavi **`Change`** bağlantısına tıklanarak açılan menüden `Stat` ve `Logs` görünümleri seçildi.

### 3. Grafana Thresholds (Eşik Değeri) Mantığının Yapılandırılması
* **Sorun:** Aktif pod sayısı `2` ve üzeri olduğunda yeşil, `2`'nin altına düştüğünde kırmızı yanması için büyüktür/küçüktür (`>=`) ifadesinin nasıl girileceği.
* **Çözüm:** Grafana'da **Thresholds** alanı her sayısal adımı otomatik olarak **"bu değer ve üzeri" ($\ge$)** şeklinde yorumlar. Bu doğrultuda:
  * Taban (**Base**) rengi **Red (Kırmızı)** yapıldı (0 ve 1 değerlerini kapsar).
  * Üst eşik kutusuna doğrudan **`2`** yazılıp rengi **Green (Yeşil)** olarak ayarlandı (2 ve üzeri tüm değerleri kapsar).
