# İST377 - Parametrik Olmayan İstatistiksel Yöntemler Projesi

Bu proje, **İST377 Parametrik Olmayan İstatistiksel Yöntemler** dersi kapsamında hazırlanmıştır. Çalışmanın temel amacı; normallik varsayımının sağlanmadığı durumlarda, **R** ve **SPSS** kullanarak bağımsız ve bağımlı gruplar üzerinde konum ve eğilim testlerini gerçekleştirmek ve sonuçları karşılaştırmaktır.

## 📂 Proje İçeriği

Bu repo, aynı analiz senaryolarının iki farklı istatistiksel araç ile uygulanmasını içerir:
1.  **R Programlama Dili:** Veri manipülasyonu, görselleştirme ve testler (`Ödev_R.pdf`).
2.  **SPSS:** İstatistiksel analiz ve raporlama (`Ödev_SPSS.pdf`).

## 📊 Kullanılan Veri Setleri

Projede iki ana veri seti kullanılmıştır:

* **Ames Housing Veri Seti (Bağımsız Gruplar):**
    * Kullanılan Değişken: `SalePrice` (Konut Satış Fiyatı).
    * Odaklanılan Mahalleler: *CollgCr, Edwards, NAmes*.
    * Amaç: Farklı mahallelerdeki ev fiyatlarının medyan değerleri arasında anlamlı fark olup olmadığını test etmek.
* **ChickWeight Veri Seti (Bağımlı Gruplar & Eğilim):**
    * Kullanılan Değişkenler: `Weight` (Ağırlık) ve `Time` (Zaman).
    * Odaklanılan Günler: *0. Gün, 10. Gün, 21. Gün*.
    * Amaç: Zaman ilerledikçe civcivlerin ağırlık değişimini ve büyüme trendini analiz etmek.

## yöntem ve Analiz Adımları

Analiz süreci her iki platformda da aşağıdaki adımları takip etmiştir:

### 1. Varsayım Kontrolleri
Verilerin parametrik testlere uygun olup olmadığını belirlemek için normallik testleri yapılmıştır.
* **Yöntemler:** Histogramlar, Q-Q Plot (R), Kutu Grafikleri ve Shapiro-Wilk / Kolmogorov-Smirnov testleri.
* **Bulgu:** Verilerin normal dağılmadığı ve sağa çarpık olduğu tespit edilerek parametrik olmayan yöntemlere karar verilmiştir.

### 2. Uygulanan Hipotez Testleri

| Analiz Türü | Uygulanan Test (Non-Parametrik) | Amaç |
| :--- | :--- | :--- |
| **Tek Örneklem** | İşaret Testi & Wilcoxon İşaretli Sıra | *NAmes* mahallesi medyan fiyatının belirli bir değere (140k$) eşitliğinin testi. |
| **İki Bağımsız Örneklem** | **Mann-Whitney U** | *CollgCr* ve *Edwards* mahalleleri arasındaki fiyat farkının incelenmesi. |
| **İki Bağımlı Örneklem** | **Wilcoxon İşaretli Sıra** | Civcivlerin 0. ve 10. gün ağırlıkları arasındaki değişimin testi. |
| **K-Bağımsız Örneklem** | **Kruskal-Wallis** (+ Dunn Post-Hoc) | Üç mahalle (*Edwards, NAmes, CollgCr*) arasındaki fiyat farklarının karşılaştırılması. |
| **K-Bağımlı Örneklem** | **Friedman Testi** (+ Wilcoxon Post-Hoc) | Civcivlerin 0, 10 ve 21. gün ağırlıklarının karşılaştırılması. |
| **Eğilim (Trend) Analizi** | **Mann-Kendall** (R) / **Spearman** (SPSS) | Ağırlık artışının zamanla monoton bir eğilim gösterip göstermediğinin analizi. |

## 🛠️ Teknolojiler ve Kütüphaneler

Bu projede kullanılan temel araçlar:

* **R & RStudio**
    * `tidyverse` (dplyr, ggplot2, readr): Veri manipülasyonu ve görselleştirme için.
    * `rstatix`: İstatistiksel testler ve özet istatistikler için.
    * `ggpubr`: Yayın kalitesinde grafikler (Histogram, Boxplot, Q-Q) oluşturmak için.
    * `Kendall`: Mann-Kendall trend testi için.
* **IBM SPSS Statistics 26**
    * Descriptive Statistics, Non-Parametric Tests (Legacy Dialogs & Model Viewer).

## 📈 Sonuçlar

* **Bağımsız Gruplar:** Mahalleler arasında konut fiyatları açısından istatistiksel olarak anlamlı farklar bulunmuştur (*p < 0.05*). CollgCr en yüksek, Edwards en düşük fiyat düzeyine sahiptir.
* **Bağımlı Gruplar:** Civcivlerin ağırlıklarında zamanla istatistiksel olarak anlamlı bir artış gözlemlenmiştir.
* **Eğilim:** Mann-Kendall (tau=1) ve Spearman korelasyon sonuçlarına göre zaman ile ağırlık arasında mükemmel düzeyde pozitif bir trend vardır.

---
*Hazırlayan: Emre Balkış*
