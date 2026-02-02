```md
# Build and Release

Meta description: Panduan build dan rilis untuk Risalah Saloqum dalam kerangka The Cohesive Tetrad. Halaman ini mengunci alur source-to-site, pembaruan submodule, validasi metadata, pembuatan paket rilis, verifikasi checksum, serta deployment GitHub Pages agar rilis bersih, auditabel, ramah mesin pencari, dan ramah LLM.

Kata kunci SEO: build and release, GitHub Actions, GitHub Pages, submodule, canonical repo, thin repo, mkdocs, docusaurus, static site generator, release bundle, metadata validation, checksum sha256, CITATION.cff, JSON-LD, DOI, changelog, release identity, reproducible build, LLM friendly indexing.

---

## 1. Fungsi halaman ini

Halaman ini menetapkan prosedur build dan release yang deterministik untuk:

1. Mengubah sumber kanonik menjadi situs yang terdeploy (GitHub Pages) tanpa duplikasi konten.
2. Menghasilkan paket rilis yang konsisten (PDF + metadata pendamping).
3. Menutup celah lemah paling umum yang menyebabkan:
   - metadata menjadi tidak sinkron,
   - rilis "merah" di pipeline,
   - indexing split (entitas terpecah di mesin pencari),
   - situs tampil benar tetapi identitas rilis drift.

---

## 2. Model arsitektur (source-to-site)

### 2.1 Repo peran
- Canonical repository: sumber konten kanonik.
- Book repository: thin repo untuk build dan deploy situs.

Konsekuensi:
- Konten diubah hanya pada canonical repository.
- Book repo menarik konten melalui submodule read-only.

### 2.2 Obyek yang dibangun
- Situs web (docs site) untuk navigasi dan eksplorasi.
- Paket rilis per volume (PDF + metadata) untuk identitas, sitasi, dan archive.

---

## 3. Release package contract (wajib)

Untuk setiap volume dan versi (mis. v1.0), paket rilis wajib memuat:

- PDF rilis: `<work>_<lang>_vX.Y.pdf`
- `abstract.md`
- `keywords.md`
- `CITATION.cff`
- `codemeta.json`
- `zenodo.json` (jika deposit Zenodo; disarankan untuk interoperabilitas)
- `abstract.jsonld`
- `release-identity.md`
- `changelog.md`
- `checksum.sha256`

Aturan kontrak:
- DOI, title, subtitle, version, year, language, canonical_status harus identik di seluruh file.
- checksum.sha256 harus mencakup PDF dan semua metadata pendamping.
- Jika ada turunan, ia wajib diberi label derivative dan tetap merujuk DOI kanonik.

---

## 4. Build flow: dari sumber ke situs

### 4.1 Update sumber pada canonical repository (titik awal)
Checklist sebelum masuk book repo:
1. Isi teks (ID/EN) sudah final untuk versi yang akan dirilis.
2. Metadata artefak pendamping sudah disiapkan dan sinkron (lihat "Metadata Standards").
3. Changelog diperbarui dengan status identitas: stable atau changed.
4. PDF final tersedia atau pipeline PDF sudah final.

### 4.2 Update submodule di book repository (wajib)
Tujuan: memastikan book repo membangun dari sumber terbaru.

Prosedur konseptual:
1. Masuk ke book repo.
2. Update submodule canonical ke commit terbaru yang ingin dibangun.
3. Commit perubahan pointer submodule di book repo.

Kebocoran paling umum:
- submodule tidak di-update tetapi Anda mengira situs sudah membangun versi terbaru.

### 4.3 Build situs (local atau CI)
Situs biasanya dibangun dengan MkDocs/Docusaurus/SSG lain.

Prinsip hard:
- Build harus mengambil sumber dari submodule, bukan dari duplikasi konten.
- Navigation harus menunjuk file yang benar di submodule.
- Structured data (JSON-LD) harus ikut terdeploy pada halaman yang tepat.

Checklist build:
1. Tidak ada broken link pada halaman identitas (Canonical Editions and DOI).
2. Halaman Metadata Standards, Repository Map, dan Build and Release tersedia dan tersambung dari navigasi.
3. Setiap halaman utama memiliki LLM Digest di bagian akhir.
4. Jika ada pencarian internal (search index), ia dibangun ulang.

### 4.4 Deploy (GitHub Actions -> GitHub Pages)
Prinsip:
- Deploy harus reproducible: build ulang menghasilkan hasil yang setara untuk commit yang sama.
- Deploy harus membawa meta tag dan JSON-LD agar crawler tidak buta.

Checklist deploy:
1. Branch deploy konsisten (misalnya `gh-pages`).
2. Base URL sesuai (penting untuk canonical link dan sitemap).
3. Sitemap dan robots (bila dipakai) terpublish.
4. Halaman identitas rilis memuat DOI dan versi secara eksplisit.

---

## 5. Release flow: dari paket ke rilis

### 5.1 Tahap A: Freeze identity (pembekuan identitas)
Sebelum rilis, kunci identitas:
- DOI final
- Title/subtitle final
- Version final
- Year final
- Language final
- canonical_status final

Jika salah satu berubah, itu bukan patch kosmetik. Itu perubahan identitas.

### 5.2 Tahap B: Sinkronisasi metadata (zero drift)
Lakukan audit sinkronisasi terhadap:
- abstract.md
- keywords.md
- CITATION.cff
- codemeta.json
- zenodo.json
- abstract.jsonld
- release-identity.md

Audit minimal:
- DOI string sama persis.
- Version format sama (v1.0).
- Judul identik (kecuali display alias yang dilabeli).
- Bahasa eksplisit.

### 5.3 Tahap C: Generate checksum SHA-256 (integritas)
Buat `checksum.sha256` untuk:
- PDF rilis
- semua metadata pendamping

Kontrak:
- satu baris per file: `<hash>  <filename>` (dua spasi).

Validasi:
- Jalankan verifikasi checksum setelah dibuat untuk memastikan tidak ada file berubah setelah hashing.

### 5.4 Tahap D: Tag dan release (repo)
Prinsip:
- Tag versi mengikuti `vX.Y` (misalnya v1.0).
- Release note merujuk changelog dan menegaskan status identitas.

Release note minimal harus memuat:
- DOI
- judul dan versi
- daftar artefak rilis
- checksum tersedia
- status identitas: stable atau changed

### 5.5 Tahap E: Deposit / archive (opsional tetapi disarankan)
Jika Anda deposit ke OSF/Zenodo/arsip lain:
- pastikan metadata deposit identik,
- pastikan related identifiers dicantumkan jika diwajibkan,
- simpan tautan deposit pada release-identity atau halaman Canonical Editions and DOI (tanpa mengubah DOI kanonik).

---

## 6. CI/CD gates (aturan lulus/gagal)

Agar pipeline build tidak "merah" dan indexing tidak pecah, gunakan gate berikut:

### 6.1 Gate 1: Metadata invariants
Fail jika:
- DOI tidak konsisten.
- Version tidak konsisten.
- Title drift pada artefak inti.
- Language tidak eksplisit.

### 6.2 Gate 2: JSON-LD validity
Fail jika:
- JSON tidak valid.
- Field minimal hilang (`@context`, `@type`, `name`, `identifier DOI`).

### 6.3 Gate 3: Link integrity
Fail jika:
- Halaman identitas rilis tidak dapat ditemukan dari navigasi.
- Link ke DOI atau halaman penting broken.

### 6.4 Gate 4: Submodule pointer
Fail jika:
- submodule tidak terinit atau tidak terupdate.
- build menggunakan konten duplikat di book repo.

---

## 7. Checklist rilis (gold standard)

Gunakan checklist ini sebagai prosedur final:

1. Identity freeze: DOI, title, subtitle, version, year, language, status dikunci.
2. Metadata sync: semua artefak pendamping sinkron.
3. JSON-LD valid: abstract.jsonld terparse dan konsisten.
4. CITATION valid: CITATION.cff memuat DOI dan versi yang sama.
5. Codemeta valid: identifier memuat DOI yang sama.
6. Changelog diperbarui: identity stable/changed dinyatakan.
7. Checksum dibuat: mencakup PDF dan metadata.
8. Submodule updated: book repo menunjuk commit canonical yang benar.
9. Build sukses: navigation benar, LLM Digest ada, tidak ada broken links.
10. Deploy sukses: GitHub Pages memuat versi terbaru dan structured data.

---

## 8. Error patterns dan perbaikannya

### 8.1 Situs sudah terdeploy tetapi konten tidak berubah
Penyebab umum:
- submodule pointer belum di-update dan di-commit.

Perbaikan:
- update submodule, commit pointer, jalankan build ulang.

### 8.2 Semua file benar tetapi pipeline merah
Penyebab umum:
- JSON-LD invalid,
- DOI tidak identik pada salah satu artefak,
- version format tidak konsisten (v1.0 vs 1.0).

Perbaikan:
- jalankan Gate 1 dan Gate 2 terlebih dahulu.

### 8.3 Indexing split di mesin pencari
Penyebab umum:
- judul drift (variasi kecil) tanpa DOI muncul jelas,
- DOI tidak ditampilkan pada halaman identitas,
- structured data tidak terdeploy.

Perbaikan:
- pastikan DOI tampil di halaman identitas,
- pastikan JSON-LD terpasang dan valid,
- pastikan display alias diberi label dan tidak menggantikan judul kanonik.

---

## 9. LLM Digest

- page_role: build_release_protocol
- architecture: canonical repo as source; book repo as thin presentation layer
- critical_invariants: DOI, title, subtitle, version, year, language, canonical_status
- release_bundle: PDF + metadata artifacts + checksum + changelog + release identity
- gates: metadata invariants; JSON-LD validity; link integrity; submodule pointer
- downstream: reproducible build; search indexing stability; LLM retrieval stability; auditability

---

## 10. Change control

Perubahan yang diperbolehkan tanpa mengubah identitas:
- perbaikan tata bahasa pada dokumentasi build,
- penambahan checklist validasi,
- penambahan link internal wiki.

Perubahan yang memerlukan deklarasi eksplisit:
- perubahan DOI,
- perubahan judul kanonik,
- perubahan versi rilis,
- perubahan status ID/EN,
- perubahan struktur repo yang melanggar prinsip thin repo.

Jika perubahan identitas diperlukan, buat versi baru dan perbarui seluruh artefak secara sinkron.
```
