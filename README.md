# İST377 - Parametrik Olmayan İstatistiksel Yöntemler Projesi

[cite_start]Bu proje, **İST377 Parametrik Olmayan İstatistiksel Yöntemler** dersi kapsamında hazırlanmıştır[cite: 2, 368]. [cite_start]Çalışmanın temel amacı; normallik varsayımının sağlanmadığı durumlarda, **R** ve **SPSS** kullanarak bağımsız ve bağımlı gruplar üzerinde konum ve eğilim testlerini gerçekleştirmek ve sonuçları karşılaştırmaktır.

## 📂 Proje İçeriği

Bu repo, aynı analiz senaryolarının iki farklı istatistiksel araç ile uygulanmasını içerir:
1.  [cite_start]**R Programlama Dili:** Veri manipülasyonu, görselleştirme ve testler (`Ödev_R.pdf`)[cite: 4].
2.  [cite_start]**SPSS:** İstatistiksel analiz ve raporlama (`Ödev_SPSS.pdf`)[cite: 370].

## 📊 Kullanılan Veri Setleri

Projede iki ana veri seti kullanılmıştır:

* **Ames Housing Veri Seti (Bağımsız Gruplar):**
    * Kullanılan Değişken: `SalePrice` (Konut Satış Fiyatı).
    * [cite_start]Odaklanılan Mahalleler: *CollgCr, Edwards, NAmes*[cite: 14, 379].
    * Amaç: Farklı mahallelerdeki ev fiyatlarının medyan değerleri arasında anlamlı fark olup olmadığını test etmek.
* **ChickWeight Veri Seti (Bağımlı Gruplar & Eğilim):**
    * Kullanılan Değişkenler: `Weight` (Ağırlık) ve `Time` (Zaman).
    * Odaklanılan Günler: *0. [cite_start]Gün, 10. Gün, 21. Gün*[cite: 84, 500].
    * Amaç: Zaman ilerledikçe civcivlerin ağırlık değişimini ve büyüme trendini analiz etmek.

## yöntem ve Analiz Adımları

Analiz süreci her iki platformda da aşağıdaki adımları takip etmiştir:

### 1. Varsayım Kontrolleri
Verilerin parametrik testlere uygun olup olmadığını belirlemek için normallik testleri yapılmıştır.
* [cite_start]**Yöntemler:** Histogramlar, Q-Q Plot (R), Kutu Grafikleri ve Shapiro-Wilk / Kolmogorov-Smirnov testleri[cite: 24, 394].
* [cite_start]**Bulgu:** Verilerin normal dağılmadığı ve sağa çarpık olduğu tespit edilerek parametrik olmayan yöntemlere karar verilmiştir[cite: 81, 497].

### 2. Uygulanan Hipotez Testleri

| Analiz Türü | Uygulanan Test (Non-Parametrik) | Amaç |
| :--- | :--- | :--- |
| **Tek Örneklem** | İşaret Testi & Wilcoxon İşaretli Sıra | [cite_start]*NAmes* mahallesi medyan fiyatının belirli bir değere (140k$) eşitliğinin testi[cite: 113, 583]. |
| **İki Bağımsız Örneklem** | **Mann-Whitney U** | [cite_start]*CollgCr* ve *Edwards* mahalleleri arasındaki fiyat farkının incelenmesi[cite: 116, 587]. |
| **İki Bağımlı Örneklem** | **Wilcoxon İşaretli Sıra** | [cite_start]Civcivlerin 0. ve 10. gün ağırlıkları arasındaki değişimin testi[cite: 124, 598]. |
| **K-Bağımsız Örneklem** | **Kruskal-Wallis** (+ Dunn Post-Hoc) | [cite_start]Üç mahalle (*Edwards, NAmes, CollgCr*) arasındaki fiyat farklarının karşılaştırılması[cite: 133, 614]. |
| **K-Bağımlı Örneklem** | **Friedman Testi** (+ Wilcoxon Post-Hoc) | [cite_start]Civcivlerin 0, 10 ve 21. gün ağırlıklarının karşılaştırılması[cite: 144, 634]. |
| **Eğilim (Trend) Analizi** | **Mann-Kendall** (R) / **Spearman** (SPSS) | [cite_start]Ağırlık artışının zamanla monoton bir eğilim gösterip göstermediğinin analizi[cite: 156, 651]. |

## 🛠️ Teknolojiler ve Kütüphaneler

Bu projede kullanılan temel araçlar:

* **R & RStudio**
    * [cite_start]`tidyverse` (dplyr, ggplot2, readr): Veri manipülasyonu ve görselleştirme için[cite: 181].
    * `rstatix`: İstatistiksel testler ve özet istatistikler için.
    * [cite_start]`ggpubr`: Yayın kalitesinde grafikler (Histogram, Boxplot, Q-Q) oluşturmak için[cite: 193].
    * `Kendall`: Mann-Kendall trend testi için.
* **IBM SPSS Statistics 26**
    * [cite_start]Descriptive Statistics, Non-Parametric Tests (Legacy Dialogs & Model Viewer)[cite: 368].

## 📈 Sonuçlar

* [cite_start]**Bağımsız Gruplar:** Mahalleler arasında konut fiyatları açısından istatistiksel olarak anlamlı farklar bulunmuştur (*p < 0.05*)[cite: 122, 596]. [cite_start]CollgCr en yüksek, Edwards en düşük fiyat düzeyine sahiptir[cite: 19].
* [cite_start]**Bağımlı Gruplar:** Civcivlerin ağırlıklarında zamanla istatistiksel olarak anlamlı bir artış gözlemlenmiştir[cite: 130, 612].
* [cite_start]**Eğilim:** Mann-Kendall (tau=1) ve Spearman korelasyon sonuçlarına göre zaman ile ağırlık arasında mükemmel düzeyde pozitif bir trend vardır[cite: 168, 678].

---
*Hazırlayan: Emre Balkış*
