# Sahamika
Dashboard edukasi saham BEI untuk UAS Pengantar Big Data, Dhanil Surya Prawira.

Jalankan dengan Python 3.12 atau 3.13. Instal lewat pip install -r requirements.txt lalu jalankan flask --app app run. Atur OPENROUTER_API_KEY dan OPENROUTER_MODEL di lingkungan server. Pilihan model gratis adalah openrouter/free. Jangan commit kredensial.

Di Vercel, impor cabang main dengan nama uas-dhanil dan root direktori repo. Pilih Flask atau Python. Isi kedua variabel di Environment Variables. Redeploy jika variabel diubah.

Data Yahoo Finance bisa tertunda atau dibatasi penyedia. Analisis teks tetap berjalan tanpa data harga. Gunakan hanya laporan publik. Grafik memakai Apache ECharts. Versi Streamlit lama tetap ada di ai.py dan riwayat Git. Dependensi utama sekarang untuk Flask.
