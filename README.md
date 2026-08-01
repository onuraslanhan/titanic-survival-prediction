# Titanic Survival Prediction (Titanic Yolcu Hayatta Kalma Tahmini)

Bu proje, Scikit-Learn ve Pandas kütüphaneleri kullanılarak Titanic veri seti üzerinde hayatta kalma durumunu tahmin eden bir **Lojistik Regresyon (Logistic Regression)** makine öğrenmesi uygulamasıdır.

## 🚀 Projenin Amacı
Yolcuların demografik bilgileri (yaş, cinsiyet, yolcu sınıfı vb.) dikkate alınarak bir yolcunun Titanic felaketinden sağ kurtulup kurtulamayacağını modellemek ve tahmin etmek.

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler
* Python
* Pandas (Veri manipülasyonu ve temizliği)
* Scikit-Learn (Model eğitimi, ölçeklendirme ve değerlendirme)

## 📊 Adım Adım Veri Bilimi Süreci
1. **Veri Yükleme:** Titanic veri seti `pandas.read_csv` ile projeye aktarıldı.
2. **Eksik Veri Yönetimi:** `Age` (yaş) sütunundaki eksik değerler veri kaybını önlemek için medyan (ortanca) değeri ile dolduruldu.
3. **Özellik Seçimi (Feature Engineering):** Analize katkı sağlamayacak gereksiz sütunlar (`Name`, `Ticket`, `PassengerId`, `Embarked`, `Cabin`) veri setinden çıkarıldı.
4. **Kategorik Dönüşüm:** Cinsiyet (`Sex`) sütunu `pd.get_dummies` kullanılarak sayısal forma dönüştürüldü.
5. **Eğitim ve Test Ayrımı:** Veri seti %80 eğitim ve %20 test olacak şekilde bölündü.
6. **Ölçeklendirme:** `StandardScaler` ile veriler standartlaştırıldı.
7. **Modelleme:** Lojistik Regresyon modeli kuruldu ve eğitildi.

## 📈 Sonuç ve Başarı Oranı
Model test verileri ile değerlendirilmiş ve yaklaşık **%80 (0.7988)** başarı oranına (`accuracy score`) ulaşılmıştır.

## 🏆 Kaggle Yarışması
Bu proje, Kaggle'ın resmi "Titanic - Machine Learning from Disaster" yarışmasına gönderilmiştir.
