# 🚲 Global Bisiklet Perakendecisi — Kârlılık ve Müşteri Analizi

🌐 [English](README.md) | **Türkçe**

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://bike-store-sales-2iknvtygxykutdufslmnsr.streamlit.app/)

**▶️ Canlı panel:** https://bike-store-sales-2iknvtygxykutdufslmnsr.streamlit.app/

Çok uluslu bir bisiklet perakendecisinin (6 ülkede Bisiklet · Aksesuar · Giyim)
**113.036 satış kaydı** üzerinde uçtan uca analiz. 1.000 birebir tekrar eden satır
çıkarıldıktan sonra **112.036 satır** kalıyor. Proje, baştan sona yeniden üretilebilen
bir **Jupyter notebook** ile etkileşimli bir **Streamlit paneli** içeriyor. İkisi de aynı
veri hattından beslendiği için her çıktıdaki rakamlar birebir aynı.

> **Tek cümlelik hikâye:** *Ciro ile kâr aynı yerden gelmiyor.*
> **Bisikletler** cironun yaklaşık %72'sini ~%33 marjla getiriyor. **Aksesuarlar** ise
> çok daha düşük fiyatla satılıyor ama marjları ~%59. Stratejik kaldıraç "daha çok
> bisiklet satmak" değil, **bisikletin yanına ek ürün satmak (çapraz satış)**.

---

## 📌 Öne çıkan rakamlar (temizlenmiş veri setinin tamamı)

| Gösterge | Değer |
|---|---:|
| Ciro | **84,83 milyon $** |
| Kâr | **32,05 milyon $** |
| Brüt marj | **%37,8** |
| İşlem satırı | **112.036** |
| Satılan adet | **1.333.705** |
| Satır başına ortalama ciro | **757 $** |
| Liste fiyatına göre indirim (ciro ağırlıklı) | **%10,4** |
| Pazar · ürün | **6 ülke · 130 ürün** |

---

## 🧭 Bu analizi farklı kılan: önce veri bütünlüğü denetimi

Kaggle'daki bu popüler veri setinin analizlerinin çoğu, sessizce **yıldan yıla büyüme**
raporluyor. Oysa o büyümeyi verinin kendisi **yapay olarak üretiyor**. Bu proje, tek bir
iş sonucu çıkarmadan önce bunu kanıtlıyor.

![Takvim denetimi](reports/figures/01_calendar_forensics.png)

Ham dosyanın adli denetimi, takvimin **doğal değil, şablondan üretilmiş** olduğunu
gösteriyor:

- **2014 ve 2016 temmuzda bitiyor**, bu yılların ikinci yarısı tamamen boş.
- Aylık sipariş sayıları `2013 ≡ 2015`, `2014 ≡ 2016` ve `2011 ≡ 2012` için
  **birebir aynı**. Gerçek bir işletme iki yıl arayla aynı aylık hacmi tekrar etmez.

**Karar:** Veri bir **kesit** ("iş portföyü") olarak analiz ediliyor. Zaman yalnızca
yılları birleştirilmiş ve eksik aylar için düzeltilmiş **ay bazlı mevsimsellik** olarak
inceleniyor, asla bir trend olarak değil. *İyi analiz, gösterdiği kadar iddia etmeyi
reddettiği şeylerle de ilgilidir.*

Parasal sütunlar ise güvenilir: `Revenue = Cost + Profit` ve
`Cost = Unit_Cost × Quantity` eşitlikleri satırların **%100'ünde** tutuyor.

---

## 🔑 Temel bulgular

### 1 · Ciroyu bisikletler, marjı aksesuarlar getiriyor

![Kategori kârlılığı](reports/figures/02_category_profitability.png)

Aksesuarların marjı **~%59**, bisikletlerinki **~%33**. Aksesuarlar bisikletle aynı
müşteri ziyaretinde satıldığı için getirisi en yüksek kaldıraç **ek ürün satış oranı**:
bisiklet satışı anında kask, lastik/iç lastik, matara ve matara kafesi, bagaj.

### 2 · Hacim ile marj arasındaki denge yapısal

![Hacim ve marj](reports/figures/03_volume_margin_quadrant.png)

Her baloncuk bir alt kategori. İki motor **karşıt köşelerde** duruyor: yüksek fiyatlı,
düşük marjlı bisikletler (sağ alt) ve düşük fiyatlı, yüksek marjlı aksesuarlar (sol üst).
Bir kategori yöneticisinin ürün yelpazesini planlarken bakması gereken harita bu.

### 3 · Kâr birkaç üründe toplanıyor (Pareto)

![Ürün Pareto](reports/figures/04_product_pareto.png)

**Ürünlerin ~%38'i kârın %80'ini getiriyor.** Uzun kuyruğa yönelmeden önce stok
derinliğini ve bulunabilirliği kanıtlanmış ana ürünlerde tutmak gerekiyor.

### 4 · Coğrafya bir marj farkını gizliyor

![Coğrafya](reports/figures/06_geography_country.png)

**ABD ve Avustralya** cironun ~%58'ini oluşturuyor ama marjları belirgin biçimde
ayrışıyor: **ABD %39,6** ile %37,8'lik ortalamanın üzerinde, **Avustralya ise yalnızca
%31,8** (Fransa da %34,1 ile ortalamanın altında). **Kanada (%46,8)** ve **Birleşik
Krallık (%41,5)** daha küçük ama daha kârlı pazarlar. Öneri: ABD hacmini korumak,
Avustralya'nın marjını düzeltmek ve yüksek marjlı pazarları bilinçli olarak büyütmek.

### 5 · İndirimler en düşük marjlı ürünlere en sert vuruyor

![İndirim analizi](reports/figures/08_discount_analysis.png)

Kayıtlı ciro genel olarak liste fiyatının **%10,4 altında** (ciro ağırlıklı; satırların
basit ortalaması %9,6). En derin indirimler **en düşük marjlı bisikletlere** gidiyor.
Bu, yüksek fiyatlı ürünlerde taban marj belirlemek için net bir gerekçe.

### 6 · Savunulabilir bir mevsimsellik eğrisi (çekincelerle)

![Mevsimsellik](reports/figures/09_seasonality.png)

Her ayın ortalaması yalnızca o ayın dolu olduğu yıllar üzerinden alınınca eksik aylardan
gelen yanlılık ortadan kalkıyor ve makul bir **4. çeyrek tatil sezonu artışı** görünüyor.
Temmuzdaki düşüş, şablondan kaynaklanan bir yapay iz olarak işaretlendi. Eğri yön
gösterir ama kesin değildir.

---

## 🖥️ Etkileşimli panel

6 sekmeli bir Streamlit uygulaması (Kârlılık · Müşteriler · Coğrafya · Fiyat ve İndirim ·
Mevsimsellik · Veri Kalitesi). Ülke, kategori, cinsiyet ve yaş grubuna göre canlı
filtreler var.

**🔗 Canlı deneyin:** https://bike-store-sales-2iknvtygxykutdufslmnsr.streamlit.app/

Ya da kendi bilgisayarınızda çalıştırın:

```bash
pip install -r requirements.txt
streamlit run app/app.py
```

---

## 📂 Proje yapısı

```
bike-store-sales/
├── sales_data.csv                  # ham Kaggle verisi (indirildiği haliyle)
├── src/
│   ├── data_prep.py                # tek doğruluk kaynağı: temizlik + özellikler + KPI'lar
│   └── viz.py                      # ortak renk paleti ve sayı biçimlendiriciler
├── notebooks/
│   └── bike_store_analysis.ipynb   # analizin tamamı, çalıştırılmış haliyle (GitHub'da görüntülenir)
├── app/
│   └── app.py                      # etkileşimli Streamlit paneli
├── reports/figures/                # dışa aktarılan grafikler (bu README'de kullanılanlar)
├── data/sales_clean.csv            # veri hattının ürettiği dosya (git'e eklenmez)
├── requirements.txt
├── README.md                       # İngilizce
└── README.tr.md                    # Türkçe
```

---

## 🔁 Yeniden üretilebilirlik

Notebook'taki, uygulamadaki ve bu README'deki her grafik ve gösterge
**`src/data_prep.py`** üzerinden hesaplanıyor. Elle yazılmış rakam yok, bu yüzden
çıktılar birbirinden kopamaz.

```bash
# temizlenmiş veri setini yeniden üret, denetim raporunu ve KPI'ları yazdır
python src/data_prep.py

# notebook'u baştan sona yeniden çalıştır
jupyter nbconvert --to notebook --execute --inplace notebooks/bike_store_analysis.ipynb
```

---

## ⚠️ Sınırlamalar

- **Müşteri ya da sipariş kimliği yok.** Bu yüzden davranışsal analizler (RFM, müşteri
  yaşam boyu değeri, elde tutma, kohort, sepet analizi) yapılamıyor; demografik bilgiler
  *işlem* düzeyinde.
- **Şablondan üretilmiş, kısmen eksik takvim.** Yıldan yıla trend iddiası yok.
- `Unit_Price` bir **liste fiyatı**. "İndirim", liste fiyatı ile kayıtlı ciro arasındaki
  modellenmiş fark; kayıtlı bir kampanya kodu değil.
- Veri seti **sentetik / eğitim amaçlı** bir örnek (AdventureWorks kökenli). Bulgular
  gerçek ticari sonuçları değil, analiz yöntemini gösteriyor.

---

## 🛠️ Kullanılan teknolojiler

`Python` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `plotly` · `streamlit` · `Jupyter`

**Veri kaynağı:** [Sales Data — Kaggle](https://www.kaggle.com/datasets/serhatabuk/sales-data-csv)

---

## 📄 Lisans

[MIT Lisansı](LICENSE) ile yayınlanmıştır.
