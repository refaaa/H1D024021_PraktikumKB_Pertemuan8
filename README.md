# Praktikum Pertemuan 8 – Convolutional Neural Network (CNN)

## Deskripsi Program
Program ini digunakan untuk melakukan klasifikasi gambar batu, gunting, dan kertas menggunakan metode Convolutional Neural Network (CNN) dengan TensorFlow dan Keras. Model dilatih untuk mengenali pola gambar berdasarkan dataset yang digunakan.

---

## Alur Program

Program berjalan melalui beberapa tahapan utama sebagai berikut:

1. Memuat Dataset : Dataset gambar dimuat dari folder yang berisi class `rock`, `paper`, dan `scissors`.

2. Pra-pemrosesan Data : Data gambar diproses menggunakan `ImageDataGenerator` dan dibagi menjadi data training serta validation.

3. Pembuatan Model CNN : Model CNN dibuat menggunakan layer `Conv2D`, `MaxPooling2D`, `Flatten`, dan `Dense`.

4. Proses Training : Model dilatih menggunakan dataset gambar untuk mempelajari pola tiap class.

5. Evaluasi dan Visualisasi :
   - Menampilkan nilai accuracy dan loss
   - Menampilkan grafik hasil training model

6. Prediksi Model : Model digunakan untuk melakukan prediksi pada data gambar validation.

---

## Hasil Pelatihan
Hasil pelatihan menampilkan:
- Nilai accuracy
- Nilai loss
- Grafik training dan validation
- Hasil prediksi gambar rock, paper, dan scissors

Model CNN berhasil mengenali dan mengklasifikasikan gambar dengan tingkat akurasi yang baik.

--
## Dataset
Dataset yang digunakan pada praktikum ini berasal dari Kaggle:

[Rock Paper Scissors Dataset](https://www.kaggle.com/datasets/drgfreeman/rockpaperscissors/download)

---

## Grafik Hasil Training

![Grafik Training](https://drive.google.com/uc?export=view&id=1_wsVHHipAjhIj7Q0uLSKrhJLDSklXJkt)
