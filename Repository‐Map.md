# Peta Repositori

Ringkasan: Halaman ini menjelaskan struktur folder, fungsi tiap artefak, dan prinsip auditabilitas repositori.

## Tujuan Struktur

1. Memisahkan edisi kanonik dari artefak turunan.
2. Memudahkan build, rilis, dan pengindeksan.
3. Menjaga auditabilitas melalui jejak file yang stabil.

## Konvensi Nama dan Posisi

- Nama folder harus mencerminkan status edisi: kanonik atau turunan.
- Artefak metadata diletakkan dekat artefak rujukan yang dilayaninya.
- Tidak ada duplikasi isi lintas folder jika itu berpotensi memunculkan divergensi.

## Rekomendasi Struktur Minimal

Contoh struktur yang stabil untuk korpus bertetralogi:

/00_META
- README.md
- CITATION.cff
- codemeta.json
- zenodo.json
- LICENSE

/01_Tetralogi-1_Ontologi
- /01_ID
- /02_EN
- /03_ASSETS

/02_Tetralogi-2_Epistemologi
- /01_ID
- /02_EN
- /03_ASSETS

/03_Tetralogi-3_Aksiologi
- /01_ID
- /02_EN
- /03_ASSETS

/04_Tetralogi-4_Metodologi
- /01_ID
- /02_EN
- /03_ASSETS

## Artefak yang Wajib Dipahami

- abstract.md: ringkasan manusia, ramah indeks.
- abstract.jsonld: ringkasan mesin, ramah pengindeks dan penanda semantik.
- CITATION.cff: sitasi standar GitHub.
- codemeta.json: metadata penelitian untuk ekosistem ilmiah.
- zenodo.json: metadata rilis untuk arsip rilis.

## Prinsip Audit

- Jika satu file adalah rujukan kanonik, turunan harus menunjuk kepadanya, bukan menyalinnya.
- Jika ada konflik isi, yang berlaku adalah edisi kanonik sesuai halaman "Edisi Kanonik dan DOI".
