# Tıbbi Sigorta Maliyeti Analizi

**Yazar:** Emir Emanet  
**Öğrenci No:** 24 LITT 031  
**Ders:** Veri Analizinde Bilgisayar Programlama 2

🔗 **Canlı Rapor:** https://KULLANICI-ADI.github.io/sigorta-analizi/

> Yukarıdaki URL'yi kendi GitHub kullanıcı adınla değiştir.

## Hakkında

1338 kişilik bir veri seti üzerinden yaş, cinsiyet, BMI, sigara durumu ve bölge gibi özelliklerin yıllık sağlık sigortası maliyeti üzerindeki etkilerinin analizi. Sigaranın sigorta maliyeti üzerindeki dramatik etkisi raporun ana bulgusudur.

## İçerik

- Tanımsal istatistikler (`describe`, `value_counts`, `groupby`, korelasyon)
- 8 farklı grafik:
  - Histogram, boxplot, scatter, bar (matplotlib/seaborn)
  - Korelasyon ısı haritası
  - 2 etkileşimli Plotly grafiği
- BMI ve yaş kategorileri oluşturuldu (veri hazırlığı)
- Bulgular ve sınırlılıklar bölümü

## Veri Kaynağı

Kaggle — Medical Cost Personal Datasets  
https://www.kaggle.com/datasets/mirichoi0218/insurance

## Yerel Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook notebook/rapor.ipynb
```

## Klasör Yapısı

```
sigorta-analizi/
├── data/
│   └── insurance.csv
├── notebook/
│   └── rapor.ipynb
├── docs/
│   └── index.html        # GitHub Pages bunu yayınlar
├── requirements.txt
├── .gitignore
└── README.md
```
