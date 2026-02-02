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
