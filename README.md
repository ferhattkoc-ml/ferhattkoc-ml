# Ferhat Koç

Data / ML / AI mühendisi, İstatistik mezunu (2026), Bursa.

Borsa İstanbul için kural tabanlı, açıklanabilir bir karar destek uygulaması olan Quantum Analiz'i geliştirdim. Python/FastAPI arka ucunu, veri hattını, doğrulama sürecini ve mobil arayüzü (React Native + Expo) tek başıma yazdım. İlkesi: "Piyasa tahmin edilmez, okunur."

## Projeler

| Proje | Ne |
|---|---|
| [sise-seviye-tahmini](https://github.com/ferhattkoc-ml/sise-seviye-tahmini) | Kamerayla şişedeki suyun mililitresini tahmin etme: klasik görüntü işleme, ResNet18 ve hibrit. Modelin sahneyi ezberlediğini fark edip veriyi sahneye göre ayırdım; görmediği şişe ve yerde 57,5 ml hata (hep ortalamayı söyleyen tahmin: 100 ml) |
| [barkod-tespit](https://github.com/ferhattkoc-ml/barkod-tespit) | Code128 barkodu YOLO ile bulup OpenCV ile düzeltip okuyan hat. Sentetik veriyle eğitildi, gerçek telefon fotoğraflarında ölçüldü |
| [bist-fiyat-kalite-paneli](https://github.com/ferhattkoc-ml/bist-fiyat-kalite-paneli) | 630 hissenin 2,2 milyon satırlık fiyat verisinde kural tabanlı veri kalitesi analizi (Python, 9 birim test) ve Power BI paneli (17 DAX ölçüsü) |
| [agent-eval-harness](https://github.com/ferhattkoc-ml/agent-eval-harness) | Araç çağıran ajanlar için test altyapısı: izler, değerlendiriciler, onay kapısı, regresyon tabanları, gerçek model karşılaştırması |
| [book-analytics-etl-scd2](https://github.com/ferhattkoc-ml/book-analytics-etl-scd2) | SCD Type 2, doğrulama katmanı ve çalışma günlüğü olan ETL hattı |
| [arac_fiyat_tahmin](https://github.com/ferhattkoc-ml/arac_fiyat_tahmin) | AudiPredict AI: CatBoost + SHAP ile ikinci el araç fiyat tahmini (R² 0,97). SDÜ İstatistik lisans araştırma projeleri bölüm birincisi |

Diğerleri: [quantum-analiz](https://github.com/ferhattkoc-ml/quantum-analiz) (analitik motorun mimari vitrini), [multi-agent-systems](https://github.com/ferhattkoc-ml/multi-agent-systems) (insan onaylı çoklu ajan paneli), [validation-methodology](https://github.com/ferhattkoc-ml/validation-methodology) (skor modellerini doğrulama disiplini, sentetik veri), [ames-housing-regression-comparison](https://github.com/ferhattkoc-ml/ames-housing-regression-comparison) (regresyon karşılaştırması).

## Yaklaşımım

- Sonuçları görmeden önce eşikleri ve ölçüm kurallarını yazarım, modeli görmediği veride sınarım.
- Bilinen hataları kasten ekleyip doğrulama katmanının yakalayıp yakalamadığına bakarım.
- İlk sonuç fazla güzel çıkarsa önce bölmeyi ve veriyi sorgularım.
- Güvenilir bir değerlendirme yapamadığı yerde sistem skor üretmez.

## Teknolojiler

Python, PyTorch, OpenCV, YOLO, scikit-learn, pandas, SQL, FastAPI, PostgreSQL, Power BI, React Native, TypeScript, AWS

## İletişim

ferhatkoc154@gmail.com
