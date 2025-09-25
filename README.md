# Brain-Tumor-Classification
Bu proje,Derin Öğrenme teknikleri kullanarak MRI (Manyetik Rezonans Görüntüleme) taramalarından elde edilen beyin tümörü görüntülerini otomatik olarak sınıflandırmayı amaçlar. Model, Glioma, Menenjiyom, Hipofiz tümörlerini tespit etme ve sağlıklı (Notümör) görüntüleri ayırt etme yeteneği açısından değerlendirilmiştir. Erken ve doğru teşhis, beyin tümörü tedavisinin başarısında kritik rol oynar. 
Bu projenin temel amacı, en yaygın beyin tümörü türleri olan Glioma, Menenjiyom, Hipofiz ve Tümörsüz sınıfları arasında güvenilir ayrım yapmasını sağlamaktır.
# Dataset
Veriseti 7023 MRI beyin görüntüsünden oluşan 4 sınıflı (Glioma, Menenjiyom, Hipofiz ve Tümörsüz) brain tumor mri datasettir.
# Proje
Bu projede, beynin MR görüntülerinden tümör türlerini otomatik olarak sınıflandırmak için Derin Öğrenme yaklaşımı benimsenmiştir.

1. Veri Hazırlığı ve Ön İşleme
Veri Seti: Proje, MR görüntülerinden oluşan bir veri seti üzerinde eğitilmiştir. Bu veri seti, dört ana kategoriye ayrılmıştır: glioma, meningioma, pituitary ve notumor.

Görüntü İşleme: Tüm görüntüler, model girişine uygun hale getirilmek için yeniden boyutlandırılmış (örneğin 224x224 piksel), normalleştirilmiş ve gerekli durumlarda veri artırma (data augmentation) teknikleri (rastgele döndürme, kaydırma, çevirme) uygulanmıştır. Bu, modelin genelleme yeteneğini artırmak için kritik bir adımdır.

2. Model Mimarisi
Temel Mimari: Görüntü sınıflandırma görevleri için en başarılı yaklaşımlardan biri olan Evrişimli Sinir Ağları (CNN) kullanılmıştır.
3. Eğitim ve Değerlendirme
Optimizasyon: Model, Keras/TensorFlow çatısı altında bir optimizasyon algoritması (muhtemelen Adam veya RMSprop) kullanılarak eğitilmiştir.

Kayıp Fonksiyonu: Çok sınıflı bir problem olduğu için Kategorik Çapraz Entropi (Categorical Cross-Entropy) kayıp fonksiyonu kullanılmıştır.

Değerlendirme: Eğitimi tamamlanan model, 1311 test örneği üzerinde tahminler yaparak bağımsız bir test veri setinde değerlendirilmiştir. Performans, Doğruluk (Accuracy), Kesinlik (Precision), Duyarlılık (Recall) ve F1-Skoru metrikleri üzerinden analiz edilmiştir.

 Model Performansı ve Sonuçların Analizi
Eğitilen model, 1311 test örneği üzerinde değerlendirilmiş ve genel olarak yüksek bir başarı göstermiştir.

Genel Başarı Metrikleri
Metrik	Değer
Doğruluk (Accuracy)	0.85
F1-Skoru (Ağırlıklı)	0.84
Proje linki: https://www.kaggle.com/code/pembegulozsarac/brain-tumor-cnn-classification
