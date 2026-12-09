# Şarap Kalitesi – Keras ile İkili Sınıflandırma

[Wine Quality](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset) veri setiyle (kırmızı şarap, 11 fizikokimyasal özellik) şarabın **iyi (kalite ≥ 6)** olup olmadığını tahmin eden çalışma. Keras sinir ağı, lojistik regresyon ve Random Forest ile karşılaştırılır.

## Yöntem

* Veri inceleme, tekrar eden satırların silinmesi, kalite ile korelasyon ve kutu grafikleri
* Çarpık değişkenlere `log1p` dönüşümü
* Stratified **eğitim (%60) / doğrulama (%20) / test (%20)** ayırma; `StandardScaler` yalnızca eğitim verisinden öğrenilir
* Karşılaştırma modelleri: Lojistik Regresyon, Random Forest
* Keras: iki gizli katman + `BatchNormalization` + `Dropout`, `EarlyStopping(val_loss)` ve `ModelCheckpoint`
* Doğrulama seti üzerinde hiperparametre araması (katman yapısı, dropout, öğrenme oranı)
* Test setinde accuracy, precision, recall, F1, ROC-AUC, karmaşıklık matrisi; Random Forest değişken önemleri

## Dosyalar

* `Wine_Quality_Keras.ipynb` – analiz ve modelleme
* `WineQT.csv` – veri seti

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook Wine_Quality_Keras.ipynb
```
