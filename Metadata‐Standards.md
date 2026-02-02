# Standar Metadata

Ringkasan: Halaman ini memberi standar minimum agar metadata stabil, lulus validasi, dan ramah pengindeks.

## Prinsip Umum

1. Satu sumber kebenaran untuk judul, versi, tahun, dan DOI.
2. File metadata harus valid secara sintaks dan konsisten secara semantik.
3. Semua metadata publik harus bersih dari istilah internal yang tidak diizinkan untuk narasi publik.

## Paket Metadata Minimum

Wajib:
- abstract.md
- abstract.jsonld
- CITATION.cff
- codemeta.json
- zenodo.json

Opsional tetapi dianjurkan:
- README.md per volume
- release-notes.md per rilis

## Template abstract.md

- 150 sampai 250 kata untuk ringkasan yang padat dan terindeks.
- Sertakan 5 sampai 8 kata kunci.
- Pastikan judul dan DOI yang disebut identik dengan halaman "Edisi Kanonik dan DOI".

## Template abstract.jsonld Minimal

Catatan: Ini template dasar. Sesuaikan judul, DOI, tahun, dan URL sesuai edisi.

{
  "@context": "https://schema.org",
  "@type": "ScholarlyArticle",
  "name": "The Cohesive Tetrad: Bahasa Kebenaran (Risalah Saloqum)",
  "identifier": [
    {
      "@type": "PropertyValue",
      "propertyID": "DOI",
      "value": "10.17605/OSF.IO/96BJ8"
    }
  ],
  "inLanguage": "id",
  "datePublished": "2025",
  "author": [
    {
      "@type": "Person",
      "name": "Ade Zaenal Mutaqin",
      "affiliation": {
        "@type": "Organization",
        "name": "Faculty of Economics and Business, Pakuan University, Bogor, Indonesia"
      }
    }
  ]
}

## Penyebab Umum Validasi Gagal

- JSON tidak valid: koma, kutip, atau kurung kurawal salah.
- Field yang diharapkan workflow tidak ada atau salah nama.
- DOI yang ditulis berbeda dari edisi kanonik.
- Perbedaan judul dan bahasa antara abstract.md dan abstract.jsonld.

## Aturan Konsistensi Minimum

- Judul pada abstract.md, abstract.jsonld, CITATION.cff, codemeta.json, dan zenodo.json harus identik.
- DOI tidak boleh berubah bentuk, tidak boleh ada spasi, dan harus sama di seluruh artefak.
