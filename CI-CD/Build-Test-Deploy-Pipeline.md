# Build – Test – Deploy Pipeline (CI/CD)

## 1. Giriş

Modern yazılım geliştirme süreçlerinde kodun yalnızca geliştirilmesi değil, test edilmesi ve güvenli bir şekilde kullanıma sunulması da önemlidir. Bu süreçleri daha hızlı, tutarlı ve güvenilir hâle getirmek için CI/CD (Continuous Integration / Continuous Delivery / Continuous Deployment) yaklaşımları kullanılır.

CI/CD, yazılım geliştirme yaşam döngüsündeki tekrarlayan adımları otomatikleştirir. Böylece hatalar daha erken tespit edilir, manuel işlemler azalır ve yazılımın yayınlanma süreci standartlaşır.

## 2. Build – Test – Deploy Pipeline Nedir?

Build – Test – Deploy Pipeline, kaynak kodun alınmasından uygulamanın hedef ortama aktarılmasına kadar uzanan adımların tanımlı bir iş akışı içinde yürütülmesidir.

### 2.1. Build (Derleme ve Paketleme)

Build aşamasında kaynak kod, çalıştırılabilir veya dağıtılabilir bir çıktıya dönüştürülür. Projenin teknolojisine bağlı olarak derleme, bağımlılıkların kurulması, statik kontroller ve paketleme işlemleri bu aşamada gerçekleştirilebilir.

**Amaç:** Kodun derlenebilir ve sonraki aşamalarda kullanılabilir olduğunu doğrulamaktır.

### 2.2. Test (Test Etme)

Build çıktısı otomatik kontrollerden geçirilir. Projenin kapsamına göre birim testleri (unit tests), entegrasyon testleri (integration tests), statik analiz ve güvenlik kontrolleri uygulanabilir.

Testler başarısız olduğunda pipeline genellikle durdurulur. Böylece hatalı bir değişikliğin sonraki aşamalara veya canlı ortama ilerlemesi engellenir.

**Amaç:** Yazılımın beklenen davranışı gösterdiğini doğrulamak ve hataları erken aşamada yakalamaktır.

### 2.3. Deploy (Dağıtım / Yayına Alma)

Kontrolleri başarıyla geçen uygulama, belirlenen hedef ortama aktarılır. Bu ortam geliştirme (development), ön üretim (staging) veya canlı (production) ortamı olabilir.

Dağıtım; bir sunucuya dosya aktarma, konteyner imajı yayınlama veya bulut platformunda yeni sürümü devreye alma gibi farklı şekillerde gerçekleştirilebilir.

**Amaç:** Doğrulanmış yazılım sürümünü kontrollü ve tekrarlanabilir biçimde hedef ortamda kullanılabilir hâle getirmektir.

## 3. Continuous Integration (CI) – Sürekli Entegrasyon

Continuous Integration, geliştiricilerin kod değişikliklerini sık aralıklarla ortak bir kod deposuna entegre etmesi ve bu değişikliklerin otomatik olarak derlenip test edilmesi yaklaşımıdır.

Örneğin bir geliştirici GitHub deposuna `push` yaptığında veya bir Pull Request oluşturduğunda CI iş akışı tetiklenebilir. İş akışı kodu çalışma ortamına alır, gerekli bağımlılıkları yükler, build ve test adımlarını çalıştırır ve sonuçları raporlar.

### CI Sürecinin Temel Adımları

1. Geliştirici kod değişikliğini depoya gönderir veya Pull Request açar.
2. Otomasyon iş akışı tetiklenir.
3. Kaynak kod çalışma ortamına alınır.
4. Bağımlılıklar kurulur ve proje derlenir.
5. Otomatik testler ve tanımlı kalite kontrolleri çalıştırılır.
6. Sonuç başarılı veya başarısız olarak raporlanır.

### CI Kullanmanın Avantajları

- Hataların geliştirme sürecinin erken aşamalarında bulunmasına yardımcı olur.
- Entegrasyon problemlerini azaltır.
- Kod kalitesini ve ekip içi görünürlüğü artırır.
- Tekrarlanan manuel test adımlarını azaltır.
- Pull Request'lerin daha güvenilir biçimde değerlendirilmesini sağlar.

**Örnek:** Python projesinde her `push` ve Pull Request sonrasında `pytest` testlerinin otomatik çalıştırılması bir CI uygulamasıdır.

## 4. Continuous Deployment (Sürekli Dağıtım)

Continuous Deployment, otomatik build, test ve gerekli kalite kontrollerini başarıyla geçen değişikliklerin ek bir manuel yayın onayı olmadan otomatik biçimde canlı ortama aktarılması yaklaşımıdır.

Bu süreçte kod değişikliği depoya gönderilir, pipeline çalışır ve tüm kontroller başarılı olduğunda yeni sürüm production ortamına dağıtılır. Dağıtımın güvenli olması için ortam değişkenleri, erişim yetkileri, gizli anahtarlar, izleme ve geri alma (rollback) mekanizmaları doğru yapılandırılmalıdır.

### Continuous Deployment Sürecinin Temel Adımları

1. Geliştirici değişikliği GitHub'a gönderir.
2. CI iş akışı build ve test adımlarını çalıştırır.
3. Gerekli kalite ve güvenlik kontrolleri tamamlanır.
4. Tüm kontroller başarılıysa dağıtım adımı başlatılır.
5. Uygulama canlı ortama aktarılır.
6. Yayın sonrası sağlık kontrolleri ve izleme yapılır.

### Continuous Deployment Avantajları

- Güncellemelerin kullanıcılara daha hızlı ulaştırılmasını sağlar.
- Manuel dağıtım kaynaklı hata riskini azaltır.
- Yayın sürecinin tekrarlanabilir ve izlenebilir olmasına yardımcı olur.
- Küçük ve sık değişikliklerle sürüm yönetimini kolaylaştırır.

### Continuous Delivery ile Continuous Deployment Arasındaki Fark

- **Continuous Delivery:** Yazılım her zaman yayınlanmaya hazır durumda tutulur. Canlı ortama geçiş için çoğunlukla manuel bir onay veya yayın kararı gerekir.
- **Continuous Deployment:** Başarılı kontrollerin ardından canlı ortama dağıtım otomatik olarak gerçekleştirilir; ayrıca manuel yayın onayı gerekmez.

## 5. CI ve CD Arasındaki Farklar

| Kriter | Continuous Integration (CI) | Continuous Deployment |
|---|---|---|
| Temel amaç | Kod değişikliklerini sık entegre etmek ve doğrulamak | Doğrulanmış değişiklikleri otomatik olarak canlıya almak |
| Otomasyon kapsamı | Build ve test süreçleri | Build, test ve production dağıtımı |
| Tipik tetikleyici | Push veya Pull Request | Başarılı pipeline ve dağıtım koşulları |
| Temel çıktı | Test edilmiş, doğrulanmış kod | Canlı ortamda yayınlanmış sürüm |
| Sağladığı fayda | Hataları erken tespit etmek | Yayın süresini ve manuel işlemleri azaltmak |

## 6. GitHub Actions ile CI/CD

GitHub Actions, GitHub depolarında yazılım geliştirme iş akışlarını otomatikleştirmek için kullanılan bir platformdur. Workflow dosyaları YAML biçiminde `.github/workflows/` dizininde tutulur.

GitHub Actions ile kod gönderildiğinde testler çalıştırılabilir, uygulama derlenebilir ve uygun yapılandırma yapıldığında başarılı sonuçlardan sonra dağıtım gerçekleştirilebilir.

### Örnek: Python için CI Workflow

Depoda aşağıdaki dosya oluşturulur: `.github/workflows/ci.yml`

```yaml
name: Python CI Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Repository Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Tests
        run: |
          python -m pytest
```

### Workflow Açıklaması

- **name:** İş akışının adını belirler.
- **on:** Workflow'u tetikleyecek olayları tanımlar.
- **push:** Belirtilen dala kod gönderildiğinde workflow'u çalıştırır.
- **pull_request:** Belirtilen dala yönelik Pull Request açıldığında veya güncellendiğinde workflow'u çalıştırır.
- **runs-on:** Job'un çalışacağı sanal ortamı belirtir.
- **actions/checkout:** Depodaki kodu runner ortamına getirir.
- **actions/setup-python:** Belirtilen Python sürümünü hazırlar.
- **Install Dependencies:** `requirements.txt` içindeki bağımlılıkları yükler.
- **Run Tests:** `pytest` ile testleri çalıştırır.

**Önemli:** Bu örnek temel bir Continuous Integration workflow'udur. Build/test kontrollerini çalıştırır; canlı ortama deploy adımı içermez. Ayrıca çalışması için depoda `requirements.txt` dosyasının ve `pytest` tarafından keşfedilebilen testlerin bulunması gerekir.

## 7. Pipeline'ın Genel Akışı

```text
        Developer
            |
            v
       Code Changes
            |
            v
       GitHub Push
            |
            v
          BUILD
            |
            v
           TEST
            |
            v
      Tests Successful?
         /       \\
       No         Yes
       |           |
       v           v
   Pipeline      DEPLOY
     Failed        |
                   v
             Production
                   |
                   v
           Application Live
```

Bu akışta testler başarısız olduğunda dağıtım yapılmaz. Başarılı olduğunda ise tanımlanan dağıtım politikalarına göre sonraki aşamaya geçilir.

## 8. Güvenlik ve İyi Uygulamalar

CI/CD süreçleri yazılım teslimatını hızlandırırken güvenlik ve operasyonel kontrollerle desteklenmelidir.

- Gizli anahtarlar, parolalar ve erişim token'ları kaynak kodda tutulmamalı; GitHub Secrets veya uygun bir secret yönetim sistemi kullanılmalıdır.
- Workflow'lara yalnızca ihtiyaç duydukları minimum izinler verilmelidir.
- Üçüncü taraf Actions bağımlılıkları güvenilir kaynaklardan seçilmeli ve mümkün olduğunda commit SHA ile sabitlenmelidir.
- Canlı ortama dağıtım öncesinde gerekli testler, güvenlik kontrolleri ve ortam korumaları uygulanmalıdır.
- Yayın sonrası uygulama izlenmeli; sorunlarda geri alma planı bulunmalıdır.

## 9. Sonuç ve Kazanımlar

Build – Test – Deploy pipeline yapısı, yazılımın oluşturulması, doğrulanması ve hedef ortama aktarılması süreçlerini düzenli bir iş akışında birleştirir.

Continuous Integration, kod değişikliklerinin sık entegre edilmesini ve otomatik testlerle doğrulanmasını sağlar. Continuous Deployment ise başarılı kontrollerin ardından değişikliklerin canlı ortama otomatik aktarılmasını mümkün kılar.

Bu yaklaşımların başlıca kazanımları şunlardır:

- Kod değişiklikleri otomatik olarak build ve test süreçlerinden geçer.
- Hatalar daha erken tespit edilir.
- Tekrarlanan manuel işlemler azalır.
- Yazılım kalitesi ve süreçlerin izlenebilirliği artar.
- Güncellemeler daha hızlı ve tutarlı biçimde yayınlanabilir.
- Dağıtım süreçleri standartlaştırılır.

**Özetle:** CI/CD, yazılım geliştirme ile yayınlama arasındaki süreci otomatikleştirerek daha hızlı, güvenilir ve sürdürülebilir yazılım teslimatına katkı sağlar. Build – Test – Deploy pipeline ise bu yaklaşımın temel iş akışını oluşturur.