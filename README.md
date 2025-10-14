# Beyin Tümörü Sınıflandırması Projesi - Akbank Derin Öğrenme Bootcamp

Bu proje, Akbank Derin Öğrenme Bootcamp'i kapsamında geliştirilmiştir. Proje, MR görüntülerinden beyin tümörlerini dört farklı sınıfa (glioma, meningioma, pituitary, notumor) ayıran bir Konvolüsyonel Sinir Ağı (CNN) modeli içermektedir.

## Projenin Amacı 

Bu projenin temel amacı, derin öğrenme teknikleri kullanarak beyin MR görüntülerinden tümör tespiti ve sınıflandırması yapmaktır. Geliştirilen CNN modelinin, yüksek doğrulukla farklı tümör tiplerini ayırt etmesi hedeflenmektedir.

## Veri Seti 

Projede "Brain Tumor MRI Dataset" kullanılmıştır. Veri seti, 4 farklı sınıfta toplam 7,022 adet MR görüntüsü içermektedir.

***Sınıflar:** Glioma, Meningioma, Pituitary (Hipofiz), No Tumor (Tümörsüz) 
**Veri Seti Linki:** [https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset)

## Kullanılan Yöntemler 

**Veri Ön İşleme:** Görüntüler 224x224 piksel olarak yeniden boyutlandırılmış ve normalize edilmiştir[cite: 19].
**Veri Artırma (Data Augmentation):** Overfitting'i önlemek ve modelin genelleme yeteneğini artırmak için eğitim verilerine döndürme, yatay çevirme, zoom gibi çeşitli artırma teknikleri uygulanmıştır.
Model Mimarisi:** Projede sıralı (Sequential) bir CNN modeli kullanılmıştır. Model; Konvolüsyon (Conv2D), Havuzlama (MaxPooling2D), Seyreltme (Dropout) ve Tam Bağlantılı (Dense) katmanlardan oluşmaktadır. Aktivasyon fonksiyonu olarak ReLU ve Softmax kullanılmıştır.

## Elde Edilen Sonuçlar

Geliştirilen model, test verisi üzerinde **%85 doğruluk (accuracy)** ve **%84 ağırlıklı F1-Skoru** elde etmiştir. Sınıflandırma raporu ve karışıklık matrisi (confusion matrix) modelin her bir sınıftaki başarımını detaylı olarak göstermektedir.

## Kaggle Notebook Linki 

Projenin tüm adımlarını içeren Kaggle notebook'una aşağıdaki linkten ulaşabilirsiniz:
https://www.kaggle.com/code/pembegulozsarac/brain-tumor-cnn-classification
