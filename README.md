#  Cat Ease - Klasifikasi & Deteksi Penyakit Kulit Kucing

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)


**Cat Ease** adalah proyek penelitian dan pengembangan sistem berbasis Machine Learning (Deep Learning) yang dirancang untuk membantu pemilik kucing mengenali indikasi penyakit kulit pada kucing secara cepat melalui pemrosesan citra (gambar).

Proyek ini mengevaluasi dan mengimplementasikan model Convolutional Neural Network (CNN) pre-trained untuk klasifikasi kondisi kulit kucing, yang terintegrasi dengan REST API dan aplikasi mobile.

---

##  Fitur & Capability

* **Klasifikasi Kondisi Kulit Kucing:** Mengidentifikasi 4 kelas kondisi kulit:
  *  **Scabies**
  *  **Ringworm**
  *  **Flea Allergy**
  *  **Sehat (Healthy)**
* **Threshold Confidence Guard:** Dilengkapi batas keyakinan (confidence score) sebesar **90%** untuk meminimalisir kesalahan klasifikasi (*false positive*).
* **Lightweight & High Responsiveness:** Model dioptimalkan agar ringan dan memiliki waktu inferensi yang cepat (di bawah 3 detik) pada perangkat mobile.

---

##  Metodologi & Hasil Evaluasi Model

Penelitian ini membandingkan kinerja dari 3 arsitektur pre-trained model CNN berbasis CRISP-DM:

| Arsitektur Model | Akurasi Evaluasi | Ukuran File | Status Implementasi |
| :--- | :---: | :---: | :---: |
| **ResNet50** | **91.67%** | - | Evaluasi |
| **EfficientNetB0** | 88.33% | - | Evaluasi |
| **MobileNetV2** | 84.17% | **12.96 MB** | **Model Final (Production)** |

> **Catatan:** Meskipun ResNet50 meraih akurasi tertinggi, **MobileNetV2** dipilih sebagai model final untuk komputasi di sisi server/mobile karena ukuran filenya yang sangat efisien (12.96 MB) serta performa responsif.

---

## 🛠️ Tech Stack

* **Machine Learning / Deep Learning:** Python, TensorFlow, Keras, OpenCV, NumPy


---

