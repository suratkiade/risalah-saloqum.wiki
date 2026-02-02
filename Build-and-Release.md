---
title: "Build and Release"
description: "Prosedur build dan rilis untuk memastikan konsistensi DOI, kebersihan metadata, dan stabilitas indeks mesin pencari serta ingest LLM."
keywords:
  - build
  - release
  - DOI
  - metadata
  - checksum
  - changelog
  - release identity
page_role: release_procedure
primary_key: doi
canonical_language: id
en_role: authorized_translation
---

# Build and Release

Halaman ini mengatur langkah agar rilis tidak pecah identitas.

## 1) Pra-rilis (wajib)
1. Kunci identitas rilis di [[Canonical Editions and DOI]] (judul, versi, tahun, DOI).
2. Sinkronkan semua artefak sesuai [[Metadata Standards]].
3. Pastikan tidak ada link internal wiki memakai .md.
4. Pastikan turunan diberi label turunan dan merujuk penuh identitas rilis.

## 2) Integritas (wajib)
- Buat dan publikasikan checksum SHA-256 untuk PDF rilis dan artefak metadata.
- Simpan changelog rilis yang menjelaskan perubahan yang sah.

## 3) Rilis (aturan minimal)
- Jangan menimpa identitas rilis lama.
- Jika harus ada perubahan identitas: buat versi baru, rilis baru, DOI rilis baru (lihat change control di [[Canonical Editions and DOI]]).

## 4) Pasca-rilis (wajib)
- Audit cepat: DOI konsisten di semua artefak.
- Audit tautan: tidak ada .md untuk link internal wiki.
- Audit noise: navigasi global hanya di _Sidebar.

================================================================================
[PAGE: Contribution Guide]
================================================================================
---
title: "Contribution Guide"
description: "Panduan kontribusi untuk menjaga stabilitas identitas rilis (DOI), mencegah drift, dan menjaga kebersihan metadata."
keywords:
  - contribution
  - anti-drift
  - DOI
  - metadata
  - release hygiene
page_role: contribution
primary_key: doi
canonical_language: id
en_role: authorized_translation
---

# Contribution Guide

Kontribusi diterima jika tidak merusak identitas rilis.

## 1) Yang boleh diubah di wiki
- Perbaikan tautan internal (tanpa .md).
- Perbaikan struktur navigasi (pusatkan ke [[_Sidebar]]).
- Penajaman prosedur operasional (metadata, build, release).
- Penambahan checklist validasi.

## 2) Yang tidak boleh dilakukan tanpa deklarasi eksplisit
- Mengubah DOI.
- Mengubah judul kanonik yang terikat DOI.
- Mengubah relasi ID-EN (ID kanonik, EN authorized translation).
- Menyisipkan klaim yang membuat turunan tampak sebagai kanon.

## 3) Cara membuat navigasi global (wajib)
- Buat halaman bernama _Sidebar dan isi dengan navigasi terpusat.
- Hindari mengulang blok navigasi panjang di setiap halaman.

## 4) Format link (wajib)
- Internal wiki: [[Nama Halaman]]
- DOI: https://doi.org/<DOI>
- Jangan pakai .md untuk link internal.
