Dokumentasi Proyek Analisis Sekuensing Amplikon

Proyek ini bertujuan untuk menganalisis data sekuensing amplikon menggunakan workflow bioinformatika yang komprehensif, mulai dari akuisisi data hingga analisis filogenetik dan taksonomi. Alat utama yang digunakan adalah QIIME 2 untuk analisis mikrobioma dan SRA-Tools untuk pengelolaan data sekuensing dari SRA.

Tahapan Proyek:

1. Pengaturan Lingkungan  
   Instalasi Miniconda, pembuatan lingkungan QIIME 2 (qiime2-amplicon), dan instalasi SRA-Tools untuk memastikan semua dependensi perangkat lunak terpenuhi.

2. Persiapan Data  
   Konversi metadata sampel ke format yang sesuai untuk QIIME 2 (TSV) dan pengunduhan data sekuensing mentah dari SRA menggunakan prefetch dan fasterq-dump, diikuti dengan kompresi dan pembuatan manifest file.

3. Impor Data dan Kontrol Kualitas QIIME 2  
   Impor paired-end FASTQ ke QIIME 2, ringkasan demultiplexing, pemangkasan primer menggunakan cutadapt, dan denoising dengan DADA2 untuk menghasilkan Feature Table (ASV) dan Representative Sequences.

4. Analisis Filogenetik dan Klasifikasi Taksonomi  
   Pengunduhan dan impor database PR2  sebagai referensi, pembuatan pohon filogenetik termasuk rooted tree, dan klasifikasi taksonomi ASV menggunakan VSEARCH terhadap database PR2.

5. Analisis Keanekaragaman dan Visualisasi  
   Perhitungan metrik keanekaragaman alfa dan beta, serta pembuatan barplot taksonomi untuk memvisualisasikan komposisi komunitas mikroba.

6. Persiapan Anotasi Pohon  
   Ekspor pohon filogenetik dan data taksonomi ke format yang dapat digunakan untuk visualisasi.
