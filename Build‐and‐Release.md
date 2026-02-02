# Build dan Release

Ringkasan: Halaman ini menjelaskan tujuan workflow, titik rawan, dan praktik rilis agar status build stabil.

## Tujuan Workflow

1. Validasi struktur dan metadata.
2. Menyusun artefak rilis yang konsisten.
3. Menjaga disiplin versi dan rujukan kanonik.

## Checklist Sebelum Release

- Pastikan abstract.md dan abstract.jsonld sudah konsisten judul, bahasa, DOI, dan tahun.
- Pastikan CITATION.cff valid YAML.
- Pastikan codemeta.json dan zenodo.json valid JSON.
- Pastikan tidak ada duplikasi file metadata dengan isi berbeda.

## Praktik Versi

- Gunakan versi yang eksplisit: v1.0, v1.1, dan seterusnya.
- Catat perubahan yang berdampak pada sitasi: judul, DOI, tahun, dan bahasa.

## Pola Masalah Umum

- Workflow merah karena validator tidak menemukan file di path yang diharapkan.
- Workflow merah karena JSON-LD tidak sesuai format.
- Workflow merah karena terjadi konflik antara metadata rilis dan metadata naskah.

## Standar Release Notes

Setiap rilis sebaiknya memuat:
- Identitas rilis: judul, versi, bahasa, DOI.
- Daftar perubahan: singkat, faktual, auditabel.
- Catatan kompatibilitas: apakah mengubah sitasi atau tidak.
