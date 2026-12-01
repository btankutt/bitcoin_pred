# BTC/USD için Prophet ve ARIMA

Aynı fiyat geçmişine 30 gün yerine 120 gün baktığında bir sonraki günün tahmini nasıl değişir? Bu Python projesi, CoinGecko'dan alınan günlük BTC/USD verileri üzerinde Prophet ve ARIMA modellerini çalıştırır. Her modelin farklı eğitim pencereleriyle ürettiği sonuçları tek bir JSON dosyasında karşılaştırabilirsin.

[Örnek tahmini incele](prediction/2026_07_16_predictions.json) · [Kullanılan günlük veriyi aç](https://github.com/btankutt/bitcoin_pred/blob/e960fd7783be2046a6e629cf569b3c81909af374/data/BTC_USD_364days.csv) · [Model kodunu oku](src/quick_predict.py)

## Örnek çıktıyı oku

16 Temmuz 2026 örneğinde son fiyat gözlemi 15 Temmuz'a aittir. Dosyadaki `prediction_date` modelin hedef gününü, `created_at` ise dosyanın üretildiği zamanı gösterir. Bu örnek 25 Kasım'da geçmiş verilerle üretildi.

| JSON alanı | Ne gösterir? |
| --- | --- |
| `data_info.latest_price` | Girdi serisindeki son BTC/USD fiyatı |
| `prophet.windows` ve `arima.windows` | Her modelin 30, 60, 90 ve 120 günlük pencereler için tahmini ve kullandığı tarih aralığı |
| `prophet.ensemble` ve `arima.ensemble` | Her modelin pencere tahminlerinin ağırlıklı ortalaması. Pencereler sırasıyla %40, %30, %20 ve %10 ağırlık alır. |
| `combined_ensemble.prediction` | İki modelin ağırlıklı sonuçlarının aritmetik ortalaması |

## Aynı CSV ile çalıştır

Python 3.12 sanal ortamında, depo kökünden aşağıdaki komutları çalıştır. Örnek CSV yukarıdaki veri bağlantısından da indirilebilir. Model, verilen dosyayı okuyarak çalışır.

~~~sh
python -m pip install -r requirements.txt
python src/quick_predict.py data/BTC_USD_364days.csv --json
~~~

`--json` seçeneği pencere sonuçlarını standart çıktıya, çalışma günlüklerini standart hataya yazar. Başka bir veri kesitiyle denemek için [veri dizinindeki](data/) bir CSV'nin yolunu kullan. En son kaydedilen dosyanın adı [metadata.json](data/metadata.json) içindeki `filename` alanındadır.

## Arayüz ve otomasyon

- **Streamlit** arayüzünü `python -m streamlit run main.py` komutuyla açabilirsin. Yan menüden veri özeti, ARIMA ve Prophet görünümlerine geçebilirsin. Açılış ekranı fiyat verilerini Binance'ten ister. [Arayüz kodu](src/main_ui.py)
- **GitHub Actions** için iki iş akışı tanımlıdır. Biri CoinGecko verisini CSV'ye kaydeder. Diğeri seçilen CSV üzerinde modelleri çalıştırır ve tarihli JSON çıktısı üretir. [Veri toplama](.github/workflows/bitcoin.yml) · [Tahmin üretme](.github/workflows/predict.yml)

[Lisans · Apache 2.0](LICENSE)
