# Futsal Video Analyzer

Proyek computer vision untuk mendeteksi bola, pemain, dan wasit pada rekaman futsal dengan YOLO26n, serta memberi ID pelacakan pada pemain dengan ByteTrack. Notebook pertama memakai YOLO26n pralatih sebagai pembanding untuk model yang dilatih pada dataset futsal.

## Hasil pada data uji

Pada 120 gambar uji dengan 99 bola berlabel, kedua model dievaluasi pada ukuran masukan 640 piksel, ambang confidence 0,25, dan IoU pencocokan minimal 0,50.

| Model | Bola terdeteksi benar | Prediksi salah | Precision | Recall |
| --- | ---: | ---: | ---: | ---: |
| YOLO26n pralatih | 1 dari 99 | 4 | 20,0% | 1,0% |
| YOLO26n fine-tuned | 44 dari 99 | 18 | 71,0% | 44,4% |

Model fine-tuned mendapat **mAP50 70,7%** pada split uji. AP50 per kelas adalah **92,7% untuk pemain**, **68,2% untuk wasit**, dan **51,3% untuk bola**. Beberapa split memuat frame dari rekaman sumber yang sama, sehingga pengujian pada pertandingan berbeda diperlukan untuk mengukur generalisasi.

## Demo video

Notebook evaluasi menghasilkan `perbandingan-bola.mp4` dengan hasil kedua model berdampingan dan `tracking-pemain.mp4` dengan ID dari ByteTrack. Kedua video memuat 672 frame dari klip yang sama. Sel terakhir mengunduh video dan tabel evaluasi dalam satu ZIP.

Pada klip demo, sebagian pemain yang terlihat belum mendapat ID secara konsisten. Percobaan menurunkan confidence deteksi bola dari 0,25 ke 0,15 juga menambah 11 kotak salah yang mengelilingi pemain.

## Jalankan di Google Colab

1. Buka [notebook deteksi awal di Colab](https://colab.research.google.com/github/Ikhsanfadlie17/futsal-video-analyzer/blob/main/notebooks/01-baseline.ipynb). Jika repo masih privat, buka [tab GitHub di Colab](https://colab.research.google.com/github), centang **Include Private Repos**, lalu pilih repo ini.
2. Jika tersedia, pilih **Runtime → Change runtime type → T4 GPU**, kemudian jalankan sel dari atas ke bawah.
3. Saat diminta, unggah satu MP4 pendek. Klip contoh tercantum di [catatan sumber data](datasets/SOURCES.md).
4. Putar hasilnya di notebook atau jalankan sel terakhir untuk mengunduh `baseline.mp4`.

## Data dan eksperimen

Jalankan [notebook fine-tuning](notebooks/02-fine-tuning.ipynb) di Colab dengan GPU. Unggah `futsal-player-ball-v7-yolo26.zip` dari folder `datasets/` melalui sidebar **Files**, lalu jalankan sel berurutan. Percobaan pertama melatih YOLO26n selama 10 epoch dan menyediakan ZIP berisi `best.pt` dan `results.csv`.

Dataset Futsal Player and Ball Detection v7 dari Moedjaheed berisi 475 gambar latih, 197 validasi, dan 120 uji. Simpan arsip, video, dan bobot model secara lokal. Lisensi, atribusi, dan sumber ZIP tercantum di [catatan sumber data](datasets/SOURCES.md).

Gunakan [notebook evaluasi dan tracking](notebooks/03-evaluasi-dan-tracking.ipynb) untuk menguji bobot pada 120 gambar, membandingkan deteksi bola, dan membuat video dengan ID pemain dari ByteTrack. Notebook memakai ZIP dataset, ZIP hasil tahap 02, dan klip video yang sama dengan baseline.

## Simpan perubahan notebook

Di Colab, buka **File → Save a copy to GitHub**. Pilih repo dan path notebook yang sesuai, lalu isi pesan commit yang menjelaskan perubahan. Jika mengedit dari komputer, jalankan dari folder proyek:

```bash
git status
git add notebooks/01-baseline.ipynb
git commit -m "docs: clarify how to run the baseline"
git push
```

Gunakan contoh pesan di atas jika perubahannya memang memperjelas petunjuk menjalankan notebook. Commit menyimpan satu versi di Git. Push mengirim versi tersebut ke GitHub.
