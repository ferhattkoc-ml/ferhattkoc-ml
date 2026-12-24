<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
  <img src="docs/banner-light.svg" alt="Ferhat Koç: Data, ML, AI" width="900">
</picture>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)

**Şu an iş arıyorum: veri analizi, BI, ML / AI mühendisliği.**<br>
[ferhatkoc154@gmail.com](mailto:ferhatkoc154@gmail.com)

</div>

İstatistik mezunuyum (2026, SDÜ). Veriyi toplamayı, ölçmeyi ve sonucu abartmadan anlatmayı seviyorum. Projelerimde kuralları sonuçlardan önce yazarım; bir sonuç fazla güzel çıkarsa önce bölmeyi ve veriyi sorgularım.

## Son projeler

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/ferhattkoc-ml/sise-seviye-tahmini"><img src="https://raw.githubusercontent.com/ferhattkoc-ml/sise-seviye-tahmini/main/docs/final_test_tahminler.jpg" alt="Şişede su seviyesi tahmini"></a>

**[Şişede su seviyesi](https://github.com/ferhattkoc-ml/sise-seviye-tahmini)**<br>
Kamerayla şişedeki suyun mililitresini tahmin ettim. Modelin seviyeyi değil sahneyi ezberlediğini fark edip veriyi yeniden topladım; görmediği şişe ve yerde 57,5 ml hata (hep ortalamayı söyleyen tahmin: 100 ml).<br>
<sub>PyTorch · YOLO · OpenCV</sub>

</td>
<td width="50%" valign="top">

<a href="https://github.com/ferhattkoc-ml/barkod-tespit"><img src="https://raw.githubusercontent.com/ferhattkoc-ml/barkod-tespit/main/docs/ornek_cikti.jpg" alt="Barkod tespiti ve okuma"></a>

**[Barkod tespit ve okuma](https://github.com/ferhattkoc-ml/barkod-tespit)**<br>
Code128 barkodu YOLO ile bulup OpenCV ile düzeltip okuyan hat. Sentetik veriyle eğitildi, telefonla çektiğim gerçek fotoğraflarda ölçüldü (80 barkodun 57'si okundu, düz okuyucu 16).<br>
<sub>YOLO11n · OpenCV · zxing-cpp</sub>

</td>
</tr>
</table>

| Proje | Ne |
|---|---|
| [bist-fiyat-kalite-paneli](https://github.com/ferhattkoc-ml/bist-fiyat-kalite-paneli) | 630 hissenin 2,2 milyon satırlık fiyat verisinde kural tabanlı kalite analizi (Python, 9 birim test) ve Power BI paneli (17 DAX ölçüsü) |
| [agent-eval-harness](https://github.com/ferhattkoc-ml/agent-eval-harness) | Araç çağıran yapay zekâ ajanları için test altyapısı: izler, değerlendiriciler, onay kapısı, regresyon tabanları |
| [book-analytics-etl-scd2](https://github.com/ferhattkoc-ml/book-analytics-etl-scd2) | SCD Type 2, doğrulama katmanı ve çalışma günlüğü olan ETL hattı |
| [arac_fiyat_tahmin](https://github.com/ferhattkoc-ml/arac_fiyat_tahmin) | CatBoost + SHAP ile ikinci el araç fiyat tahmini (R² 0,97), SDÜ İstatistik lisans araştırma projeleri bölüm birincisi |

## Quantum Analiz

Borsa İstanbul için kural tabanlı, açıklanabilir bir karar destek uygulaması geliştirdim: Python/FastAPI arka ucu, veri hattı, doğrulama süreci ve mobil arayüz (React Native + Expo), hepsini tek başıma. İlkesi: "Piyasa tahmin edilmez, okunur." Ürün şu an yayında değil; destek bulamadığım için beklemeye aldım. Mimarisi ve doğrulama yaklaşımı [quantum-analiz](https://github.com/ferhattkoc-ml/quantum-analiz) ve [validation-methodology](https://github.com/ferhattkoc-ml/validation-methodology) depolarında açık.

Diğerleri: [multi-agent-systems](https://github.com/ferhattkoc-ml/multi-agent-systems) (insan onaylı çoklu ajan paneli), [ames-housing-regression-comparison](https://github.com/ferhattkoc-ml/ames-housing-regression-comparison) (regresyon karşılaştırması).

## Nasıl çalışırım

- Eşikleri ve ölçüm kurallarını sonuçları görmeden yazarım, modeli görmediği veride sınarım.
- Bilinen hataları kasten ekleyip doğrulama katmanının yakalayıp yakalamadığına bakarım.
- Güvenilir bir değerlendirme yapamadığım yerde sonuç üretmem, sınırı açıkça yazarım.

<sub>Python, PyTorch, OpenCV, YOLO, scikit-learn, pandas, SQL, FastAPI, PostgreSQL, Power BI, React Native, TypeScript, AWS</sub>
