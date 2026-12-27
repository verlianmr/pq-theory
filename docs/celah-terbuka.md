# Celah terbuka pada jaminan T1 untuk leanXMSS

[Roadmap T1](../README.md) merangkum hasil yang sudah terverifikasi. Tiga pertanyaan berikut masih terbuka dalam cakupan bukti tersebut.

## 1. Apakah jaminan QROM berlaku untuk Keccak konkret?

Bukti [#239](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-spec-qrom-strong-unforgeability-fixed-msgs.json) dan [#576](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-adaptive-qrom-strong-unforgeability.json) memodelkan fungsi hash sebagai orakel acak kuantum atas deretan byte. Keduanya juga membuktikan bahwa algoritme pembangkitan kunci, penandatanganan, dan verifikasi sesuai dengan spesifikasi hulu saat fungsi hash diisi dengan `keccakHash pi`. Kesetaraan algoritme itu belum membuktikan bahwa batas peluang pemalsuan dalam QROM berlaku untuk instansiasi Keccak konkret.

## 2. Apakah status daun bertahan setelah restart atau pemulihan?

Dalam [#804](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-stopping-time-qrom-suf.json) dan [#750](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-adaptive-mu-corr-qrom-suf.json), percobaan pertama menghabiskan hak pakai daun untuk kunci tersebut, sekalipun pencarian nilai acak (*grinding*) gagal. Permintaan berikutnya untuk daun yang sama menghasilkan `none`.

Misalnya, proses berhenti setelah percobaan pertama lalu memuat cadangan yang masih menandai daun sebagai tersedia. Belum ada model formal pengelolaan status persisten yang membuktikan bahwa restart atau pemulihan tetap mempertahankan aturan satu percobaan per daun.

## 3. Apakah ketiga perluasan adaptif berlaku sekaligus?

- [#804](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-stopping-time-qrom-suf.json) mengizinkan waktu berhenti adaptif untuk satu pengguna.
- [#750](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-upstream-adaptive-mu-corr-qrom-suf.json) mengizinkan pengungkapan kunci secara adaptif dalam sistem multipengguna. Target pemalsuan harus tetap memiliki kunci rahasia yang belum diungkap.
- [#670](https://github.com/verlianmr/pq-theory/blob/research/research/submissions/t1-leanxmss-duty-lifted-leaf-binding-qrom-suf.json) mengikat indeks daun dengan pesan melalui hash pasangan keduanya sebelum penandatanganan.

Belum ada satu teorema yang membatasi peluang pemalsuan ketika penyerang dapat menentukan waktu berhenti dan meminta pengungkapan kunci secara adaptif dalam sistem multipengguna yang juga menerapkan pengikatan daun.
