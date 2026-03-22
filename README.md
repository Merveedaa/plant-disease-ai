# 🌱 AI Plant Disease Detection & Decision Support System

Bu proje, derin öğrenme (Deep Learning) tekniklerini kullanarak bitki hastalıklarını teşhis eden ve teşhis sonrası çiftçilere/kullanıcılara aksiyon planı sunan uçtan uca bir çözümdür.

## 🚀 Öne Çıkan Özellikler
- **Çift Çıkışlı Model Mimarisi:** Model, aynı anda hem bitki türünü (Tomato, Apple, vb.) hem de hastalık türünü (Early Blight, Scab, vb.) tahmin eder.
- **Gelişmiş Karar Destek Sistemi:** Teşhis edilen hastalığa özel aciliyet durumu, ilaçlama önerileri (Fungisit/Bakterisit) ve kültürel önlemler (budama, sulama zamanı) sunar.
- **Derin Öğrenme Performansı:** EfficientNetB0 mimarisi üzerine inşa edilmiş, ELU ve ReLU aktivasyon fonksiyonları ile optimize edilmiştir.
- **Veri Artırımı (Data Augmentation):** Modelin ezberlemesini önlemek için rastgele döndürme, yakınlaştırma ve kontrast ayarları kullanılmıştır.

## 🧠 Teknik Detaylar
- **Framework:** TensorFlow & Keras
- **Mimari:** EfficientNetB0 (Transfer Learning)
- **Optimizasyon:** Adam Optimizer ve L2 Regularization
- **Görselleştirme:** Tahmin sonuçları, olasılık barları ve interaktif HTML çıktıları ile sunulur.

## 📊 Kapsanan Bitki Türleri
Apple, Blueberry, Cherry, Corn, Grape, Orange, Peach, Pepper, Potato, Raspberry, Soybean, Squash, Strawberry, Tomato.

## 🎯 Projenin Amacı
Tarım sektöründe erken teşhis imkanı sağlayarak yanlış ilaç kullanımını azaltmak, verimliliği artırmak ve gıda güvenliğine katkıda bulunmaktır.
