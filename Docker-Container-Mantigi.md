# Docker ve Container Mantığı

## 1. Giriş

Yazılım geliştirme süreçlerinde karşılaşılan önemli problemlerden biri, geliştirilen uygulamaların farklı bilgisayarlarda veya sunucularda aynı şekilde çalışmamasıdır.

Bir uygulama geliştiricinin bilgisayarında sorunsuz çalışırken başka bir ortamda gerekli kütüphanelerin, bağımlılıkların veya yapılandırmaların eksik olması nedeniyle çalışmayabilir.

Bu sorunu çözmek amacıyla kullanılan teknolojilerden biri Docker'dır.

Docker, uygulamaların ihtiyaç duyduğu bağımlılıklarla birlikte paketlenmesini ve farklı ortamlarda tutarlı bir şekilde çalıştırılmasını sağlayan bir platformdur.

## 2. Container Nedir?

Container (Konteyner), bir uygulamanın çalışması için ihtiyaç duyduğu dosyaları, kütüphaneleri, bağımlılıkları ve yapılandırmaları içeren izole bir çalışma ortamıdır.

Container teknolojisi sayesinde farklı uygulamalar birbirlerinden ayrılmış ortamlarda çalıştırılabilir. Böylece uygulamaların birbirlerinin çalışma ortamlarını etkilemesi ve bağımlılık çakışmaları yaşaması azaltılır.

Container'lar ana işletim sisteminin çekirdeğini (Kernel) paylaşarak çalışır. Bu özellikleri sayesinde geleneksel sanal makinelere kıyasla daha az kaynak tüketirler.

### Container Kullanımının Avantajları

- Uygulamaların birbirinden izole ortamlarda çalışmasını sağlar.
- Bağımlılık çakışmalarını azaltır.
- Uygulamaların taşınabilirliğini artırır.
- Kaynakların daha verimli kullanılmasına yardımcı olur.
- Uygulamaların hızlı bir şekilde başlatılmasını sağlar.

## 3. Docker Image ve Container Arasındaki Fark

Docker teknolojisinde Image ve Container kavramları temel öneme sahiptir.

### 3.1. Docker Image

Docker Image, Container oluşturmak için kullanılan salt okunur bir şablondur.

İçerisinde uygulamanın çalışması için gerekli dosyalar, kütüphaneler, bağımlılıklar ve yapılandırmalar bulunabilir.

Image doğrudan çalışan bir uygulama değildir. Container oluşturmak için kullanılır.

### 3.2. Docker Container

Docker Container, bir Docker Image üzerinden oluşturulan çalışma ortamıdır.

Uygulamanın çalıştırıldığı ortam olarak görev yapar. Bir Image üzerinden birden fazla Container oluşturulabilir.

### 3.3. Image ve Container Karşılaştırması

| Özellik | Image | Container |
|---|---|---|
| Tanım | Şablon | Çalışma ortamı |
| İşlev | Container oluşturur | Uygulamayı çalıştırır |
| Yapı | Salt okunur katmanlardan oluşur | Yazılabilir bir katmana sahiptir |
| Kullanım | Kaynak görevi görür | Uygulamanın çalışmasını sağlar |
| Sayı | Tek bir Image bulunabilir | Bir Image üzerinden birden fazla Container oluşturulabilir |

**Örnek:**

Bir kek tarifi Image olarak düşünülebilir. Bu tarif kullanılarak hazırlanan kek ise Container'dır.

Aynı tariften birden fazla kek hazırlanabildiği gibi aynı Docker Image üzerinden de birden fazla Container oluşturulabilir.

## 4. Docker ve Virtual Machine (VM) Arasındaki Farklar

Virtual Machine (Sanal Makine), fiziksel bir bilgisayarın donanım kaynaklarını kullanarak oluşturulan sanal bilgisayardır.

Örneğin VirtualBox kullanılarak Windows işletim sistemi üzerinde Kali Linux çalıştırılabilir.

Docker ise farklı bir çalışma mantığına sahiptir. Container'lar ana işletim sisteminin çekirdeğini paylaşır. Her Container için ayrı bir işletim sistemi çekirdeği çalıştırılmaz.

### 4.1. Docker ve VM Karşılaştırması

| Özellik | Docker Container | Virtual Machine |
|---|---|---|
| İşletim sistemi | Host kernel'ini paylaşır | Kendi işletim sistemi çekirdeği bulunur |
| Kaynak tüketimi | Genellikle daha az | Genellikle daha fazla |
| Başlatılma süresi | Genellikle çok hızlı | Genellikle daha yavaş |
| Boyut | Genellikle daha küçüktür | Genellikle daha büyüktür |
| İzolasyon | İşletim sistemi seviyesinde | Donanım sanallaştırma seviyesinde |
| Kullanım amacı | Uygulamaları çalıştırmak | Farklı işletim sistemleri çalıştırmak |

### 4.2. Temel Çalışma Mantıkları

**Virtual Machine mimarisi:**

```text
Fiziksel Donanım
       |
   Hypervisor
       |
  +----+----+
  |         |
 VM 1      VM 2
  |         |
Guest OS  Guest OS
  |         |
Uygulama  Uygulama
```

**Docker Container mimarisi:**

```text
Fiziksel Donanım
       |
Host Operating System
       |
    Docker Engine
       |
  +----+----+
  |         |
Container  Container
  |         |
Uygulama   Uygulama
```

Docker'ın önemli avantajlarından biri, her uygulama için ayrı bir işletim sistemi çalıştırma ihtiyacını ortadan kaldırmasıdır.

Bu nedenle Container'lar genellikle daha hafif ve hızlıdır.

Ancak Docker ve VM birbirinin tamamen alternatifi değildir. İhtiyaca göre birlikte de kullanılabilirler.

## 5. Docker Kullanmanın Avantajları

Docker, yazılım geliştirme ve dağıtım süreçlerinde birçok avantaj sağlar.

### 5.1. Taşınabilirlik

Uygulamaların farklı bilgisayarlarda ve sunucularda benzer çalışma ortamıyla çalıştırılmasını sağlar.

### 5.2. Ortam Tutarlılığı

Geliştirme, test ve üretim ortamları arasındaki farklılıkları azaltır.

### 5.3. Kaynak Verimliliği

Her uygulama için ayrı bir işletim sistemi çalıştırmaya gerek kalmadığından sistem kaynaklarının daha verimli kullanılmasına yardımcı olur.

### 5.4. Hızlı Dağıtım

Container'lar hızlı bir şekilde oluşturulabilir, başlatılabilir ve durdurulabilir.

### 5.5. Ölçeklenebilirlik

İhtiyaç duyulduğunda aynı uygulamanın birden fazla Container örneği çalıştırılabilir.

## 6. Docker'ın Çözdüğü Temel Problem

Yazılım geliştirme süreçlerinde sık karşılaşılan sorunlardan biri:

**"Benim bilgisayarımda çalışıyordu."**

Bu problem genellikle bilgisayarlar arasındaki yazılım sürümü, bağımlılık ve yapılandırma farklılıklarından kaynaklanır.

Örneğin:

- Geliştiricinin bilgisayarında Python 3.13 yüklüdür.
- Sunucuda Python 3.10 kullanılmaktadır.
- Uygulamanın ihtiyaç duyduğu bir kütüphane sunucuda bulunmamaktadır.
- Ortam değişkenleri doğru yapılandırılmamıştır.

Bu farklılıklar uygulamanın çalışmasını engelleyebilir.

Docker, uygulamayı ihtiyaç duyduğu bağımlılıklarla birlikte paketleyerek bu tür sorunların azaltılmasına yardımcı olur.

Böylece uygulamanın farklı ortamlarda tutarlı bir şekilde çalıştırılması kolaylaşır.

## 7. Sonuç

Docker ve Container teknolojisi, modern yazılım geliştirme ve dağıtım süreçlerinde önemli bir yere sahiptir.

Uygulamaların ihtiyaç duyduğu bağımlılıklarla birlikte paketlenmesi, farklı ortamlarda çalıştırılmasını kolaylaştırır.

Docker Image ve Container kavramlarının doğru anlaşılması, Docker teknolojisinin temel mantığını kavramak açısından önemlidir.

Docker'ın sunduğu taşınabilirlik, ortam tutarlılığı, hızlı dağıtım ve kaynak verimliliği gibi avantajlar yazılım geliştirme süreçlerini daha düzenli ve yönetilebilir hâle getirir.

Sonuç olarak Docker, yazılım dünyasında sıkça karşılaşılan "Benim bilgisayarımda çalışıyordu." problemini azaltmaya yardımcı olan önemli bir teknolojidir.

---

## 8. Öğrenilen Temel Kavramlar

| Kavram | Açıklama |
|---|---|
| Docker | Uygulamaları ve bağımlılıklarını paketleyip çalıştırmaya yarayan platform |
| Container | Uygulamanın çalıştığı izole ortam |
| Image | Container oluşturmak için kullanılan şablon |
| VM | Sanal bilgisayar |
| Kernel | İşletim sisteminin donanım ve yazılım arasındaki temel yönetim katmanı |
| Hypervisor | Sanal makinelerin oluşturulmasını ve yönetilmesini sağlayan yazılım katmanı |

## Kaynaklar

- [Docker Official Documentation](https://docs.docker.com/)
- [Docker Overview](https://docs.docker.com/get-started/docker-overview/)
- [Docker Get Started](https://docs.docker.com/get-started/)