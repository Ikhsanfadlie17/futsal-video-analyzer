# Futsal Video Analyzer

Proyek portofolio computer vision untuk mendeteksi orang dan bola dari rekaman futsal. Notebook pertama menghasilkan video beranotasi dengan YOLO26n pralatih. Video itu menjadi pembanding untuk eksperimen fine-tuning pada rekaman futsal.

## Jalankan di Google Colab

1. Buka [notebook deteksi awal di Colab](https://colab.research.google.com/github/Ikhsanfadlie17/futsal-video-analyzer/blob/main/notebooks/01-baseline.ipynb). Jika repo masih privat, buka [tab GitHub di Colab](https://colab.research.google.com/github), centang **Include Private Repos**, lalu pilih repo ini.
2. Jika tersedia, pilih **Runtime → Change runtime type → T4 GPU**, kemudian jalankan sel dari atas ke bawah.
3. Saat diminta, unggah satu MP4 pendek. Klip contoh tercantum di [catatan sumber data](datasets/SOURCES.md).
4. Putar hasilnya di notebook atau jalankan sel terakhir untuk mengunduh `baseline.mp4`.

## Data dan eksperimen

Jalankan [notebook fine-tuning](notebooks/02-fine-tuning.ipynb) di Colab dengan GPU. Unggah `futsal-player-ball-v7-yolo26.zip` dari folder `datasets/` melalui sidebar **Files**, lalu jalankan sel berurutan. Percobaan pertama melatih YOLO26n selama 10 epoch dan menyediakan ZIP berisi `best.pt` dan `results.csv`.

Dataset Futsal Player and Ball Detection v7 dari Moedjaheed berisi 475 gambar latih, 197 validasi, dan 120 uji. Simpan arsip, video, dan bobot model secara lokal. Lisensi, atribusi, dan sumber ZIP tercantum di [catatan sumber data](datasets/SOURCES.md).

Setelah bobot tersedia, bandingkan deteksi bola kedua model pada klip yang sama dan tambahkan tracking pemain dengan ByteTrack.

## Simpan perubahan notebook

Di Colab, buka **File → Save a copy to GitHub**. Pilih repo dan path notebook yang sesuai, lalu isi pesan commit yang menjelaskan perubahan. Jika mengedit dari komputer, jalankan dari folder proyek:

```bash
git status
git add notebooks/01-baseline.ipynb
git commit -m "docs: clarify how to run the baseline"
git push
```

Gunakan contoh pesan di atas jika perubahannya memang memperjelas petunjuk menjalankan notebook. Commit menyimpan satu versi di Git. Push mengirim versi tersebut ke GitHub.
