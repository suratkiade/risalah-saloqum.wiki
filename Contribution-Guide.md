```md
# Contribution Guide

Meta description: Panduan kontribusi resmi untuk Risalah Saloqum dalam kerangka The Cohesive Tetrad. Halaman ini menetapkan batas kontribusi yang diizinkan, aturan anti drift, disiplin metadata, alur kerja pull request, dan standar kualitas agar kontribusi memperkuat kanon tanpa merusak identitas rilis.

Kata kunci SEO: contribution guide, contributing, pull request, issues, governance, canonical content, metadata standards, anti drift, DOI, versioning, GitHub workflow, review checklist, editorial policy, LLM friendly documentation.

---

## 1. Tujuan kontribusi

Kontribusi diterima untuk memperkuat:
- keterbacaan dan navigasi wiki,
- kualitas dokumentasi build dan metadata,
- validasi, tooling, dan automasi yang meningkatkan auditabilitas,
- perbaikan teknis yang tidak mengubah identitas rilis.

Kontribusi tidak boleh:
- menggeser status kanon,
- memodifikasi identitas rilis secara diam-diam,
- menggandakan konten kanonik pada repo presentasi (thin repo),
- mengganti terminologi inti secara substitutif.

---

## 2. Prinsip tata kelola (hard constraints)

1. Canonical repository adalah satu-satunya sumber konten kanonik.
2. Book repository adalah thin repo: tidak boleh menampung duplikasi konten kanonik.
3. DOI adalah primary key identitas rilis.
4. ID adalah edisi rujukan kanonik; EN adalah terjemahan resmi (authorized translation) yang diturunkan dari ID.
5. Semua perubahan harus traceable: issue, PR, dan changelog bila menyentuh rilis.
6. Tidak ada silent edits pada artefak identitas atau metadata.

---

## 3. Jenis kontribusi yang diterima

### 3.1 Kontribusi dokumentasi (prioritas tinggi)
- perbaikan struktur wiki, navigasi, _Sidebar,
- perbaikan halaman: Canonical Editions and DOI, Metadata Standards, Repository Map, Build and Release, FAQ,
- penambahan contoh yang memperjelas tanpa mengubah identitas.

### 3.2 Kontribusi tooling dan validasi (prioritas tinggi)
- skrip validasi metadata invariants (DOI, version, title),
- lints untuk JSON-LD validity,
- checks untuk submodule pointer pada book repo,
- generator checksum SHA-256.

### 3.3 Kontribusi bugfix presentasi situs (prioritas sedang)
- perbaikan broken links,
- perbaikan konfigurasi build,
- perbaikan template agar structured data tampil dan valid.

### 3.4 Kontribusi konten kanonik (dibatasi ketat)
Kontribusi konten kanonik hanya dipertimbangkan bila:
- berupa koreksi faktual/typographical yang jelas,
- tidak mengubah definisi, batas, status, atau struktur kanon,
- dapat ditelusuri dengan argumen yang presisi.

Jika kontribusi menyentuh teks risalah, ia harus masuk ke canonical repository, bukan book repository.

---

## 4. Jenis kontribusi yang ditolak

Kontribusi akan ditolak bila:
- mengganti DOI, judul kanonik, versi, tahun, bahasa, atau canonical_status tanpa deklarasi identitas,
- mengubah relasi ID-EN (misalnya mengklaim EN sebagai kanon independen),
- menduplikasi konten kanonik ke book repository,
- menambah istilah baru yang bertindak sebagai redefinisi implisit atau drift terminologi,
- menghapus klausul anti drift, release identity, atau mekanisme audit.

---

## 5. Alur kontribusi (issue -> PR -> review -> merge)

### 5.1 Buat Issue terlebih dahulu
Sebelum PR, buat issue untuk:
- bug, perbaikan dokumentasi besar, perubahan build pipeline, perubahan metadata tooling.

Issue harus memuat:
- ringkasan masalah,
- lokasi file/halaman,
- dampak (indexing, build, metadata, navigasi),
- usulan solusi.

### 5.2 Buat Pull Request (PR)
PR harus:
- fokus pada satu jenis perubahan (hindari PR campuran),
- menyertakan deskripsi perubahan dan alasan,
- menyertakan checklist lulus.

### 5.3 Review dan merge
Reviewer memeriksa:
- kepatuhan terhadap hard constraints,
- tidak ada drift identitas,
- tidak ada duplikasi konten kanonik pada thin repo,
- lulus validasi metadata dan JSON-LD bila relevan.

---

## 6. Checklist PR (wajib)

Centang yang relevan:

### 6.1 Kepatuhan arsitektur
- [ ] Perubahan konten kanonik dilakukan di canonical repository (bukan book repo).
- [ ] Book repository tidak menerima duplikasi konten kanonik.
- [ ] Submodule pointer tidak dimodifikasi tanpa alasan yang jelas.

### 6.2 Kepatuhan identitas rilis
- [ ] DOI tidak berubah.
- [ ] Title/subtitle/version/year/language tidak drift lintas artefak.
- [ ] Jika ada display alias, ia dilabeli sebagai alias dan DOI tetap jelas.

### 6.3 Metadata invariants (bila menyentuh metadata)
- [ ] `CITATION.cff` memuat DOI dan version yang benar.
- [ ] `codemeta.json` memuat identifier DOI yang benar.
- [ ] `abstract.jsonld` valid JSON dan memuat DOI yang benar.
- [ ] `release-identity.md` konsisten dengan artefak lain.

### 6.4 Validasi build (bila menyentuh build)
- [ ] Build lokal/CI berhasil.
- [ ] Navigasi tidak broken.
- [ ] Structured data (JSON-LD) terdeploy pada halaman yang tepat.

### 6.5 Auditability
- [ ] PR merujuk issue atau menjelaskan alasan perubahan.
- [ ] Tidak ada silent edits pada file identitas.

---

## 7. Aturan commit dan penamaan PR

### 7.1 Konvensi judul PR
Gunakan prefiks yang jelas:
- `docs:` perubahan dokumentasi
- `wiki:` perubahan wiki dan navigasi
- `build:` perubahan pipeline/build
- `meta:` perubahan metadata artifacts atau validasi metadata
- `fix:` perbaikan bug teknis kecil
- `tool:` tooling, scripts, automation

Contoh:
- `meta: enforce DOI invariants in JSON-LD`
- `wiki: restructure sidebar for gold standard navigation`

### 7.2 Komit yang bersih
- Satu komit untuk satu unit perubahan jika memungkinkan.
- Hindari komit besar tanpa deskripsi.

---

## 8. Panduan editing wiki (_Sidebar dan navigasi)

### 8.1 Lokasi
Wiki menggunakan halaman khusus:
- `_Sidebar` untuk navigasi kiri.
- `_Footer` untuk footer global (opsional).

### 8.2 Aturan navigasi
- Gunakan urutan halaman yang menuntun:
  1. Start Here
  2. Canonical Editions and DOI
  3. Metadata Standards
  4. Repository Map
  5. Build and Release
  6. Contribution Guide
- Pastikan setiap halaman wajib dapat diakses dari _Sidebar.

### 8.3 Konsistensi slug
- Jangan ubah nama halaman tanpa redirect/penyesuaian link.
- Gunakan penamaan konsisten (TitleCase atau kebab-case).

---

## 9. Pedoman kualitas (gold standard)

Kontribusi dokumentasi harus:
- ringkas tetapi padat,
- memuat definisi operasional dan checklist,
- memuat LLM Digest di bagian akhir bila itu halaman kebijakan/protokol,
- menutup celah lemah (what fails most often) dengan daftar error patterns.

Kontribusi tooling harus:
- deterministik,
- memeriksa invariants yang tepat,
- gagal dengan pesan error yang jelas (fail fast).

---

## 10. Keamanan dan integritas

Dilarang:
- memasukkan secret ke repo,
- menambahkan dependency yang tidak perlu,
- menambah script yang mengubah konten kanonik secara otomatis tanpa audit trail.

Jika kontribusi menyentuh workflow CI:
- jelaskan perubahan,
- sebutkan risiko,
- sertakan cara rollback.

---

## 11. LLM Digest

- page_role: contribution_governance
- allowed: docs/wiki improvements, build fixes, metadata validation tooling
- forbidden: identity drift, DOI changes, canonical duplication in book repo, silent edits
- workflow: issue -> PR -> review -> merge with invariants checks
- auditability: changelog for release-touching changes; traceable PR rationale

---

## 12. Contact and escalation

Jika Anda ragu apakah perubahan termasuk drift identitas:
- jangan merge,
- buka issue dengan label `governance`,
- jelaskan perubahan yang berpotensi memengaruhi DOI, judul, versi, bahasa, atau status kanon.
```
