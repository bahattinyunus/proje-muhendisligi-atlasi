
# Proje Mühendisliği Atlası 🗺️

Açık kaynaklı (FOSS) ve alternatif proje yönetimi yazılımlarının derinlemesine analiz edildiği, "Hangi iş için hangi araç?" sorusuna yanıt veren; rakip analizleri, pratik kullanım rehberleri, eğitim içerikleri ve metodolojik alıntılarla desteklenmiş kapsamlı başvuru merkezi.

Bu atlas; MS Project, Jira veya Asana gibi yüksek maliyetli ve kapalı kaynaklı endüstri standartlarının yerine kullanılabilecek özgür alternatifleri keşfetmek, yapılandırmak ve sistem disipliniyle yönetmek isteyen mühendisler, sistem mimarları ve bağımsız geliştiriciler için tasarlanmıştır.

---

## 📊 Hangi İş İçin Hangisi Uygun? (Hızlı Seçim Matrisi)

Projenin epistemolojik ve operasyonel yapısı, seçilecek aracı doğrudan belirler. Yanlış araç seçimi, süreç yönetiminde sistemsel sürtünmeye (friction) neden olur.

| Proje Tipi / İhtiyaç | Önerilen Araç | Nedeni | Rakip Olduğu Ticari Yazılım |
| :--- | :--- | :--- | :--- |
| **Donanım, Ar-Ge, Sıkı Takvim** (WBS, Kritik Yol, Bağımlılıklar) | **ProjectLibre** | Gelişmiş Gantt şeması, kaynak yönetimi ve MS Project ile tam uyumluluk. | MS Project / Primavera |
| **Yazılım Geliştirme, Çevik Ekipler** (Sprint, Bug Takibi) | **OpenProject** | Agile/Scrum panoları, entegre wiki yapısı ve yol haritası yönetimi. | Jira / Confluence |
| **Kişisel Gelişim, Hafif Ekipler** (Hızlı Görev/Kart Yönetimi) | **Focalboard** | Esnek ve hafif veritabanı mantığıyla çalışan yerel Kanban panoları. | Trello / Notion |
| **Girişimler & Ürün Yönetimi** (Strateji + KPI + Görev) | **Leantime** | Fikir aşamasından üretime, stratejik planlama ve amaç odaklı yönetim. | Asana / Monday |

---

## 🛠️ Odak Noktası: ProjectLibre Kılavuzu

ProjectLibre, masaüstü proje yönetiminde MS Project'in en güçlü açık kaynaklı alternatifidir. Geleneksel (Waterfall) ve hibrit projelerin yönetiminde bir zorunluluktur.

### 🎯 Temel Özellikleri ve Yetenekleri
* **İş Kırılım Yapısı (WBS):** Projeyi yönetilebilir en küçük alt bileşenlerine ve iş paketlerine ayırma.
* **Gantt Şeması:** Görevlerin zamansal akışını, öncül-ardıl (Predecessor-Successor) ilişkilerini görselleştirme.
* **Kritik Yol Analizi (CPM):** Projenin toplam süresini belirleyen ve gecikmeye tahammülü olmayan kritik görev zincirini otomatik hesaplama.
* **Kaynak Optimizasyonu (Resource Leveling):** İnsan, donanım veya bütçe gibi sınırlı kaynakların aşırı yüklenmesini engelleme.

### 🚀 Nasıl Kullanılır? (İlk Adımlar)
1. **Görevleri Tanımlayın:** Ana ve alt görevleri WBS mantığına göre hiyerarşik olarak dizin (Girinti/Çıkıntı oklarını kullanarak).
2. **Bağımlılıkları Kurun:** Bir görevin başlaması diğerinin bitmesine bağlıysa, `Öncüller (Predecessors)` sütununa ilgili görev numarasını girin.
3. **Kaynak Atayın:** `Kaynaklar (Resources)` sekmesinden projede çalışacak kişileri veya donanımları tanımlayıp görevlere atayın.
4. **Temel Çizgi (Baseline) Alın:** Projeye başlamadan önce `File -> Save Baseline` diyerek ilk planınızı kilitleyin. Böylece projenin ilerleyen aşamalarında plandan ne kadar saptığınızı görebilirsiniz.

👉 Detaylı dökümantasyon, kısayollar ve sektörel `.pod` şablonları için [`/projectlibre`](./projectlibre) klasörünü ziyaret edin.

---

## 🔍 Rakip Analizleri & Karşılaştırmalı Mühendislik

### MS Project vs ProjectLibre
* **Maliyet/Erişilebilirlik:** MS Project yüksek lisans bedelleri gerektirirken, ProjectLibre tamamen ücretsiz ve açık kaynaklıdır; Linux, macOS ve Windows'ta yerel olarak çalışır.
* **Veri Uyumluluğu:** ProjectLibre, MS Project `.mpp` dosyalarını doğrudan açabilir ve kendi çıktılarını bu formatta dışa aktarabilir.
* **Arayüz ve Performans:** MS Project modern şerit (ribbon) arayüzüne sahipken, ProjectLibre daha klasik ancak sistem kaynaklarını tüketmeyen, hafif ve amaca yönelik bir arayüz sunar.

---

## 🧠 Metodolojik Alıntılar & Temel Bilgiler

> "Proje yönetimi, sadece görevleri ardı ardına dizmek değil; belirsizliği, eldeki sınırlı kaynaklarla (zaman, insan, bütçe) yönetilebilir kılma sanatıdır."
> — *Atlas Notları*

> "Gantt şeması bir plan değil, sadece o planın belirli bir andaki statik fotoğrafıdır. Önemli olan, iş kırılım yapısının (WBS) mantıksal ve hiyerarşik doğruluğudur."
> — *Mühendislik Esasları*

> "Ölçemediğiniz şeyi yönetemezsiniz. Projenin başında 'Temel Çizgi' (Baseline) belirlemeyen bir ekip, hedefe ulaşıp ulaşmadığını asla bilemez."
> — *Sistem Yönetimi Üzerine Alıntılar*

---

## 📚 Eğitim Önerileri ve Müfredat İçerikleri

### 1. Seviye: Metodoloji ve Teori (Zorunlu Altyapı)
* **Öneri İçerik:** *PMI PMBOK (Project Management Body of Knowledge) Esasları*
* **Öğrenilecek Kavramlar:** Kapsam Yönetimi, Kazanılmış Değer Analizi (Earned Value Management - EVM), Risk Matrisleri.

### 2. Seviye: Uygulamalı Araç Eğitimleri
* **ProjectLibre ile Uygulamalı Planlama:**
  * Sadece arayüz butonlarını değil; kaynak histogramı okumayı ve aşırı kaynak yüklemesini (Resource Overallocation) çözmeyi öğrenin.
  * **Önerilen Pratik:** Kendinize ait bir Edge-AI optimizasyonu veya donanım projesini adım adım WBS'e dökün.

---

## 🤝 Katkıda Bulunun (Build in Public)

Bu atlas, deneyimleri ve pratik mühendislik çözümlerini paylaşarak büyür.
1. Depoyu fork edin.
2. Yeni bir analiz veya şablon için branch açın (`git checkout -b ozellik/yeni-analiz`).
3. Değişikliklerinizi commit edin (`git commit -m 'Ekle: ProjectLibre WBS şablonu'`).
4. Pull Request açarak atlasın genişlemesine katkı sağlayın!

---

## 📜 Lisans

Bu proje [MIT Lisansı](LICENSE) altında korunmaktadır.

```

---

ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>Proje Mühendisliği Atlası 🗺️ — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/proje-muhendisligi-atlasi#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/proje-muhendisligi-atlasi#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
