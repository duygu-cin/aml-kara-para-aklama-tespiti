# Bankacılıkta Kara Para Aklama Tespiti

Workintech Veri Analisti Programı bitirme projesi. Bankanın uyum ekibinin kara para aklama işlemlerini daha hızlı bulmasına yardım etmek için 5 milyon banka işlemini analiz ettim ve her işleme risk puanı veren bir model kurdum.

## Veri
- **Kaynak:** IBM Transactions for Anti Money Laundering (AML), HI-Small versiyonu (Kaggle)
- **Kapsam:** 5.078.336 işlem, 518.581 hesap, 1–18 Eylül 2022 (sentetik veri)
- **Aklama oranı:** 5.177 işlem, yaklaşık 1.000 işlemde 1

## İş Soruları
1. Aklama ne kadar yaygın?
2. Aklama işlemleri hangi özelliklerle ayırt edilebilir?
3. Aklama nasıl tespit edilebilir?

## Yöntem ve Araçlar
- **Python (Pandas):** veri okuma, temizleme, yeni değişkenler
- **SQL (DuckDB):** gruplama ve oran analizleri
- **Scikit-learn:** lojistik regresyon modeli
- **Kaggle Notebook**

**Veri temizleme:** Tekrar eden 9 satır silindi. 11–18 Eylül verisi gerçekçi değildi (günlük işlem 500 binden 140'a düşüyor, işlemlerin %60'ı aklama), bu yüzden analizde ve modelde 1–10 Eylül kullanıldı.

## Bulgular
| Bulgu | Sonuç |
|---|---|
| Ödeme yöntemi | ACH'de aklama oranı 7 kat; aklamaların %87'si ACH ile |
| Tutar | Tipik aklama 5.970 $, normal işlem 901 $ (6,6 kat) |
| Hafta sonu | Aklama oranı 2,7 kat |
| Hesap davranışı | Normal hesap 1, aklamaya karışan hesap 3 farklı kişiye para gönderiyor |
| Para birimi | Suudi riyalinde oran 4 kat; döviz çevrimli işlemlerde aklama yok |
| Aklama kalıpları | 8 kalıp, 370 girişim; aklama tek işlemde değil, işlem zincirlerinde |

## Model
- **Model:** Lojistik regresyon (29 değişken)
- **Eğitim / test:** 1–7 Eylül eğitim, 8–10 Eylül test (1,3 milyon işlem)
- **Dengesiz veri:** Tüm aklamalar ve 10 katı normal işlem ile örnekleme
- **Sonuç:** Model 1.495 aklamanın 864'ünü yakaladı (recall %58). En riskli 3.000 işlem incelendiğinde 164 aklama bulundu; rastgele seçimde bu sayı 3 (yaklaşık 50 kat).
- **Modelin en güçlü işaretleri:** hesabın kaç farklı kişiye para gönderdiği, ACH ve yüksek tutar

## Öneri
Uyum ekibi alarmları risk puanına göre sıralayıp en riskli işlemlerden başlarsa, aynı emekle çok daha fazla aklama yakalar.

## Sınırlılıklar
Veri sentetik. Modelin isabet oranı düşük; yanlış alarm aklama tespitinde bilinen bir sorun. Model bu sorunu çözmüyor ama ekibin zamanını en riskli işlemlere yönlendiriyor.
