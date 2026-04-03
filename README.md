# 🐦 AI Flappy Bird: Head-Tracking Control (MediaPipe Task API)

Bu proje, geleneksel oyun kontrollerini (klavye/fare) bir kenara bırakıp, **Yapay Zeka** ve **İnsan-Bilgisayar Etkileşimi (HCI)** prensiplerini kullanarak geliştirilmiş bir **Flappy Bird** uyarlamasıdır. Oyun, kullanıcının burun koordinatlarını (Nose-tracking) takip ederek kafa hareketleriyle gerçek zamanlı yönetilmektedir.

---

## 🚀 Projenin Öne Çıkan Özellikleri

- **Modern Task API Altyapısı:** MediaPipe'ın en güncel (v0.10+) Task API yapısı kullanılarak düşük gecikmeli (low-latency) landmark tespiti sağlanmıştır.
- **Dinamik Kafa Takibi:** Kullanıcının burnu (Landmark 0) bir "joystick" gibi kurgulanmış, kafa yüksekliği kuşun dikey eksendeki konumuyla eşlenmiştir.
- **Smoothing (Yumuşatma) Algoritması:** Anlık kafa titremelerini ve kamera gürültüsünü absorbe eden, kuşu hedef noktaya belirli bir sönümleme (Linear Interpolation) ile yaklaştıran UX odaklı bir mantık uygulanmıştır.
- **Hibrit Görüntüleme:** Kullanıcı, oyunun arka planında kendi silüetini ve kafa rehberini (Visual Cue) görerek etkileşimi maksimize eder.

---

## 🛠️ Teknik Stack

* **Dil:** Python 3.11 / 3.12
* **AI Kütüphanesi:** MediaPipe (Pose Landmarker Task)
* **Oyun Motoru:** Pygame
* **Görüntü İşleme:** OpenCV & NumPy
* **Paket Yönetimi:** `uv` (Astral) veya `pip`

---
🎮 Nasıl Oynanır?

Kamera Yerleşimi: Kameradan yaklaşık 1.5 metre uzakta, yüzünüz net görünecek şekilde durun.

Kontrol: Kafanızı yukarı kaldırdığınızda kuş yükselir, aşağı indirdiğinizde alçalır.

Görsel Rehber: Ekranın ortasındaki yeşil halka, burnunuzun algılanan yüksekliğini temsil eder.

Restart: Yanarsanız 'R' tuşuna basarak oyunu sıfırlayabilirsiniz.
