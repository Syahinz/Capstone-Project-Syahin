DAMPAK SOSIAL MEDIA TERHADAP KESEHATAN MENTAL DAN JAM TIDUR PADA REMAJA

Selamat datang di capstone project Muhammad Syahin. pada projek ini saya akan menganalisa dampak sosial media terhadap kesehatan mental dan jam tidur pada remaja.

<!-- Background and objective -->

Latar belakang:
Sosial media saat ini telah menjadi ruang kedua bagi remaja untuk mengkekspresikan diri mereka. Para remaja kerap kali melakukan aktivitas scrolling pada platform media sosial tertentu contohnya Facebook, Instagram, TikTok, YouTube, dan lain-lain. Aktivvitas scrolling adalah kegiatan menggulir laman web atau aplikasi menggunakan perangkat tertentu seperti komputer atau smartphone. Tak jarang juga aktivitas scrolling ini berubah menjadi sebuah kecanduan yang mengubah pola hidup para remaja. Kebiasaan scrolling ini mengubah pola hidup para remaja selaras dengan konten yang dikonsumsi oleh remaja tersebut. Konten-konten yang dikonsumsi oleh para remaja biasanya mengikuti trend yang sedang berlangsung pada masing-masing platform. Trend yang diikuti pun silih berganti mengikuti perubahan waktu, trend juga bisa mengarah ke arah positif ataupun negatif. Tak jarang trend negatif membawa dampak buruk pada remaja dan memengaruhi kesehatan mental mereka dan hubungan yang mereka miliki. Maka dari beberapa masalah tersebut saya akan mengkaji dampak sosial media terhadap kesehatan mental dan jam tidur pada remaja.

POIN KUNCI / TUJUAN DALAM PROJEK INI ADALAH:
-apakah sosial media memiliki dampak terhadap performa belajar, waktu tidur, dan hubungan asmara?
-apakah usia dan gender memiliki korelasi terhadap waktu terhadap penggunaan sosial media?
-Solusi dalam menangani fenomena adiksi sosial media dari sudut pandang saya yang dibantu oleh IBM Granite.

<!-- About dataset -->

Untuk sumber dataset yang saya pakai adalah dataset dari kaggle.com
inilah link untuk datasetnya =
https://www.kaggle.com/datasets/adilshamim8/social-media-addiction-vs-relationships

Deskripsi singkat mengenai dataset yang dipakai(deskripsi lengkap ada di link datasetnya):
Lingkup dan Cakupan:
Populasi: Mahasiswa berusia 16–25 tahun yang sedang menempuh pendidikan di jenjang sekolah menengah atas, sarjana, atau pascasarjana.
Geografi: Cakupan multinegara, termasuk Bangladesh, India, Amerika Serikat, Inggris, Kanada, Australia, Jerman, Brasil, Jepang, dan Korea Selatan.
Kerangka Waktu: Data dikumpulkan melalui survei daring satu kali yang dilaksanakan pada kuartal pertama tahun 2025.
Volume: Ukuran sampel yang dapat dikonfigurasi (misalnya 100, 500, atau 1.000 responden), disesuaikan dengan kebutuhan riset.

<!-- Analyzing mechanism -->

Proses menganalisa:

    1. Memilih metodelogi = Metodelogi yang saya pilih dalam capstone project kali ini adalah metode kuantitatif
    Lalu saya memilih dataset untuk diuji
    2. Scrapping & analyze = Setelah memilih dataset saya merapihkan datanya melalui google colab. Lalu mulai melakukan analisa menggunakan model IBM granite
    3. Mengevaluasi output = Mengevaluasi output yang dikeluarkan oleh IBM Granite
    Karena IBM Granite as a tool bukan main worker.
    4. Kesimpulan = Memberi kesimpulan dari seluruh rangkaian analisa dan rekomendasi untuk keluar dari permasalahan

<!-- Insight & findings section -->

<!-- Question 1 -->

Temuan saat mengkaji data dengan IBM Granite (insight & findings)
Prompt: apakah sosial media memiliki dampak terhadap performa belajar, waktu tidur, dan hubungan asmara???

IBM Granite output (academic performance):
Impact: Out of 705 students, 160 (22.7%) reported that social media negatively affects their academic performance.
Platforms: Instagram is the most frequently associated with negative academic impact, with 60 out of 160 students reporting this. TikTok follows with 35 students, and Facebook with 28 students.
Academic Level: Graduate students (110 out of 300) seem to be more affected than undergraduate students (50 out of 300).
Country: Students from Bangladesh (30 out of 111) and Pakistan (35 out of 110) report higher rates of negative academic impact.

Penjelasan:
-Ada lebih dari 20% remaja atau siswa yang mengaku bahwa social media memengaruhi performa belajar
-Instagram menjadi platform terbesar dari remaja yang mengaku bahwa social media memengaruhi performa belajar
-Siswa yang sudah lulus lebih merasa bahwa social media memengaruhi performa belajar mereka disbanding siswa yang belum lulus

Lebih dari 150 remaja merasa bahwa social media memengaruhi performa belajar, dan dari 150 lebih remaja yang merasakan masalah ini adalah pengguna Instagram. Dan diantara yang terpengaruh oleh performa belajar adalah orang yang sudah lulus dari institusi akademis

IBM Granite output (sleep time):

    Impact: Average sleep hours among students using social media excessively (average 5.2 hours/night) are lower compared to those using less (average 6.4 hours/night).
    Platforms: Instagram users report the lowest sleep hours (5.9 on average), followed by TikTok (6.0) and Facebook (6.1).
    Relationship Status: Students in relationships tend to have slightly more sleep hours (6.3) than those who are single (5.9) or in complicated relationships (5.8). *(ini tidak relevan dengan topik)*

Penjelasan:
-Rata-rata jam tidur remaja yang menggunakan social media dengan berlebihan adalah 5,2jam/malam dibanding yang tidak berbihan yaitu 6,4jam/malam walaupun berbeda hanya 1,2jam namun ini berpengaruh kepada kualitas tidur mereka.
-User Instagram memiliki jam tidur yang lebih sedikit dibanding sosial media lainnya yaitu hanya sebesar 5,9jam/malam, diikuti oleh tiktok yang memiliki rata-rata 6jam/malam dan facebook 6,1jam/malam

Berdasarkan data yang diolah oleh model IBM Granite perbedaan rata-rata jam tidur antara remaja yang menggunakan social media secara berlebihan dan yang tidak berbeda 1,2 jam. Namun dari data tersebut belum menyajikan kualitas tidur mereka.

IBM Granite output(hubungan/relationship):

    Impact: Social media usage seems to have mixed effects on relationships.
    Positive: 50 students reported improved relationships due to social media (mostly through platforms like Instagram and Facebook).
    Negative: 110 students reported conflicts or complications in relationships due to social media use, predominantly on Instagram, TikTok, and Snapchat.
    Addiction Scores: Higher addiction scores correlate with more reported conflicts (average addiction score for those reporting conflicts: 7.5 vs. 4.9 for those without).

Penjelasan:
-Dampak sosial media terhadap hubungan remaja ini cukup rumit karena response dari dataset sangat beragam.
-Dari keberagaman respons tersebut remaja yang merasa social media berdampak positif terhadap hubungan lebih sedikit daripada yang merasakan dampak negatifnya
Orang yang memiliki adiksi terhadap sosial media lebih banyak memiliki konflik dalam hubungan pribadinya.

Adiksi sosial media cenderung membawa hubungan pribadi menjadi lebih ke arah negative sesuai dengan konten apa yang dikonsumsi

<!-- Question 2 -->

Prompt: Namun apakah faktor usia dan gender memengaruhi penggunaan sosial media?
IBM Granite output(Usia):

- Pearson r ≈ 0,14 → Korelasi positif yang sangat lemah
- Interpretasi:
  Usia memiliki pengaruh yang sangat kecil terhadap durasi penggunaan media sosial harian.
  Faktor lain kemungkinan lebih berpengaruh.
- Catatan:
  Korelasi ≠ Kausalitas — analisis lanjutan diperlukan dengan variabel tambahan.

IBM Granite output(gender):

- Total Data: 705
- Distribusi Gender:
- Perempuan: 353
- Laki-laki: 352
- Rata-rata Penggunaan Harian:
- Semua: 5,21 jam
- Perempuan: 5,16 jam
- Laki-laki: 5,26 jam
  🔍 Analisis Korelasi:
- Perbedaan rata-rata penggunaan (0,05 jam) sangat kecil.
- Tidak ada indikasi kuat bahwa gender memengaruhi durasi penggunaan media sosial

<!-- Kesimpulan -->

-Sosial media menganggu performa belajar jika sudah menjadi adiksi atau kecanduan akan memberi dampak lebih buruk dan efeknya tergantung dengan konten apa yang sering dikonsumsi
-Adiksi sosial media juga dapat mengganggu waktu tidur yang mana waktu tidur adalah waktu seseorang untuk memulihkan kondisi fisiknya yang normalnya adalah 6-8 jam namun dari rata2 orang yang memiliki screen-time tinggi pada sosial media memiliki jam tidur kurang dari 6jam/malam
-Walaupun memiliki dampak positif namun adiksi sosial media cenderung lebih mengarahkan ke arah negatif dalam hubungan pribadi remaja karena selalu ingin sesuai tren yang ada

<!-- Rekomendasi -->

-Batasi penggunaan dengan mengatur waktu berhenti yang tersedia pada pengaturan sosial media masing-masing
-Bangun pola tidur dengan memperbaiki jadwal tidur
-Difersifikasi kegiatan dengan memperbanyak kegiatan diluar seperti berolahraga, membaca, hobi , dll
-Refleksi merefleksikan konten apa yang dikonsumsi dan mengingat kembali tujuan menggunakan sosial media

<!-- AI Support explanation -->

IBM Granite disini saya gunakan untuk menyimpulkan sebuah dataset dari kaggle yang berisi lebih dari 700+ siswa
dan juga IBM Granite saya gunakan untuk menemukan korelasi diantara dua variable sebagai contoh usia dan penggunaan media social atau gender dan penggunaan media sosial
Untuk melihat lebih lengkap buka saja file notebook atau klik link dibawah ini:
https://colab.research.google.com/drive/14tcwfzUKq2tL-FcvJwjhjUlKTQ1FKHEK?usp=sharing

<!-- Closing -->

mungkin itu saja yang dapat saya sampaikan pada capstone projek kali ini semoga bermanfaat. dan tidak lupa juga saya ingin berterimakasih kepada Hactiv8 X IBM Granite atas insight tentang artificial inntellegence semoga berguna kedepannya pada diri saya sendiri dan untuk orang lain.
kurang lebihnya jika ada salah dalam penulisan atau pengetikan mohon dimaaafkan
saya pamit
Terima kasih
