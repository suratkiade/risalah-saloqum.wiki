# Repository Map

Meta description: Peta repositori yang mengunci struktur, peran, dan alur rilis untuk Risalah Saloqum dalam kerangka The Cohesive Tetrad. Halaman ini menjelaskan dimana sumber kanonik berada, bagaimana repo "book" membangun situs, serta dimana metadata dan artefak rilis harus ditempatkan agar ramah mesin pencari dan ramah LLM.

Kata kunci SEO: repository map, structure, canonical source, book repo, submodule, GitHub Pages, build pipeline, metadata artifacts, release identity, DOI, JSON-LD, CITATION.cff, checksum, changelog, wiki navigation, LLM friendly.

---

## 1. Fungsi halaman ini

Halaman ini adalah peta orientasi yang menutup kebingungan paling umum dalam ekosistem digital:

1. Mana yang kanonik, mana yang turunan.
2. Dimana teks sumber berada, dan dimana situs "book" mengambilnya.
3. Dimana artefak metadata rilis wajib diletakkan.
4. Bagaimana wiki, build, dan rilis saling mengikat tanpa drift.

Jika Anda hanya membaca satu halaman untuk memahami tata letak proyek, baca halaman ini.

---

## 2. Prinsip arsitektur repositori

### 2.1 Dua lapis repositori: canonical vs book

1. Canonical repository (sumber):
   - Menyimpan seluruh sumber teks, data, dan artefak konten kanonik.
   - Menjadi satu-satunya sumber kebenaran untuk isi.

2. Book repository (thin repo, presentasi):
   - Tidak menyimpan konten kanonik duplikat.
   - Hanya menyimpan:
     - submodule read-only menuju canonical repository,
     - konfigurasi build dan template,
     - workflow build and deploy (GitHub Actions) untuk GitHub Pages,
     - README yang menjelaskan peran repo ini.

Konsekuensi:
- Perubahan konten harus dilakukan di canonical repository.
- Book repository hanya mengemas dan menyajikan, bukan menjadi sumber isi.

### 2.2 Anti duplikasi dan anti drift

- Dilarang menggandakan sumber teks kanonik di book repo.
- Dilarang mengubah identitas rilis (judul, versi, DOI) secara diam-diam.
- Semua metadata harus sinkron lintas artefak (lihat halaman "Metadata Standards").

---

## 3. Peta struktur "book repository" (thin repo)

Catatan: Nama folder dapat berbeda pada repo Anda. Peta di bawah adalah struktur minimal yang diizinkan oleh prinsip thin repo.

    /
    README.md
      - Menjelaskan peran repo sebagai repo presentasi (thin repo).
      - Menjelaskan bahwa seluruh konten sumber berasal dari canonical repository (submodule).

    /<canonical-submodule>/
      - Submodule read-only menuju canonical repository.
      - Tidak ada perubahan konten dilakukan di sini secara langsung.

    /docs/  (opsional, tergantung generator)
      - Hasil build atau sumber presentasi untuk GitHub Pages, bila generator memerlukannya.

    mkdocs.yml | docusaurus.config.js | config lain
      - Konfigurasi build situs, navigation, theme, dan mapping halaman.

    /.github/workflows/
      - Workflow build dan deploy (mis. build-and-deploy.yml).
      - Harus menarik konten dari submodule canonical.

    /templates/ (opsional)
      - Template halaman, layout, partial, atau theme overrides.

Tujuan struktur ini: memastikan book repo tetap tipis, auditabel, dan tidak berubah menjadi repositori konten.

---

## 4. Peta struktur "canonical repository" (sumber kanonik)

Halaman ini tidak memaksa nama folder tertentu, namun menetapkan kontrak peran folder. Jika struktur Anda sudah ada, map-kan terhadap kontrak berikut.

    /
    01_ID/
      - Edisi Indonesia kanonik (bahasa sumber).
      - Menjadi rujukan definisional, delimitatif, dan identitas rilis.

    02_EN/
      - Edisi Inggris sebagai terjemahan resmi (authorized translation).
      - Tidak boleh diperlakukan sebagai kanon independen.

    /volumes/ (opsional, jika Anda mengelompokkan per volume)
      /tetralogy-1/
      /tetralogy-2/
      /tetralogy-3/
      /tetralogy-4/

    /releases/ (disarankan)
      - Direktori yang menampung paket rilis per versi.
      - Setiap paket rilis memuat PDF dan artefak metadata rilis.

    /metadata/ (disarankan)
      - Artefak metadata standar (abstract.md, keywords.md, CITATION.cff, codemeta.json, zenodo.json, abstract.jsonld, release-identity.md, changelog.md, checksum.sha256).
      - Semua file di sini harus sinkron terhadap identitas rilis dan DOI.

    /assets/ (opsional)
      - Gambar, lampiran, diagram, atau media pendukung.

    /tools/ (opsional)
      - Skrip validasi, generator, lint rules, atau utilitas build.
      - Tidak mengubah isi kanonik secara tersembunyi.

Kontrak kunci:
- 01_ID adalah sumber kanonik.
- 02_EN adalah terjemahan resmi yang diturunkan dari 01_ID.
- Artefak metadata harus berada pada lokasi yang mudah dirujuk pipeline build dan mudah diindeks.

---

## 5. Peta paket rilis per volume (release bundle map)

Untuk setiap rilis volume (mis. v1.0), gunakan bundel rilis yang konsisten agar indexing dan audit tidak pecah.

    /releases/<volume>/<version>/
      <pdf-file>.pdf
      abstract.md
      keywords.md
      CITATION.cff
      codemeta.json
      zenodo.json
      abstract.jsonld
      release-identity.md
      changelog.md
      checksum.sha256

Aturan:
- DOI, judul, versi, tahun, dan bahasa harus identik di seluruh file bundel.
- checksum.sha256 wajib mencakup PDF dan semua metadata pendamping.
- Jika ada turunan, ia harus memiliki label derivative dan tetap merujuk ke rilis kanonik.

---

## 6. Peta wiki (navigasi, halaman wajib, dan halaman khusus)

Wiki adalah repositori terpisah. Halaman khusus yang memengaruhi tampilan:
- _Sidebar: membentuk panel navigasi.
- _Footer: footer global (opsional).

Halaman wiki yang disarankan sebagai minimal gold standard:
1. Home
2. Start-Here
3. Canonical-Editions-and-DOI
4. Metadata-Standards
5. Repository-Map (halaman ini)
6. Build-and-Release
7. Contribution-Guide
8. FAQ
9. Citation-and-Anti-Drift
10. Keywords-and-LLM-Digest
11. Notation-and-Typography
12. Audit-Formula-Tv-Aplus
13. Tetrad-Architecture

Kontrak isi:
- Setiap halaman wajib memiliki blok "LLM Digest" ringkas di bagian akhir.
- Halaman identitas (Canonical Editions and DOI) dan Metadata Standards harus dianggap sebagai rujukan tata kelola, bukan sekadar dokumentasi.

---

## 7. Peta alur kerja (source-to-site)

### 7.1 Alur konseptual
1. Konten disunting di canonical repository.
2. Book repository menarik konten via submodule.
3. Workflow build menghasilkan situs (GitHub Pages).
4. Situs memuat metadata terstruktur (JSON-LD) agar mudah diindeks dan mudah di-ingest.

### 7.2 Titik kontrol yang paling sering bocor
- Submodule tidak di-update pada book repo.
- Metadata tidak sinkron (judul/DOI berbeda antar file).
- Halaman wiki tidak mencerminkan identitas rilis terbaru.
- Build pipeline mem-build dari sumber yang salah (bukan submodule).

Rujuk halaman "Build-and-Release" untuk checklist teknis dan urutan eksekusi.

---

## 8. Konvensi penamaan dan slug (untuk stabilitas link)

Gunakan kebijakan sederhana agar link tidak patah:
- Halaman wiki: TitleCase atau kebab-case yang konsisten, misalnya: Canonical-Editions-and-DOI, Metadata-Standards, Repository-Map.
- File metadata: lowercase dan stabil, misalnya: abstract.md, keywords.md, abstract.jsonld, checksum.sha256.
- Hindari variasi ejaan yang mengubah slug, karena crawler dan LLM menganggap itu entitas berbeda.

---

## 9. Quick index: dimana mengubah apa

- Mengubah judul/DOI/versi kanonik:
  - lakukan di canonical repository pada bundel rilis dan metadata pendamping.
  - sinkronkan: release-identity.md, CITATION.cff, codemeta.json, zenodo.json, abstract.jsonld, abstract.md.

- Mengubah navigasi wiki:
  - edit halaman _Sidebar.

- Mengubah tampilan situs:
  - lakukan di book repository pada template/config dan workflow build.

- Mengubah isi teks risalah:
  - lakukan hanya di canonical repository (bukan di book).

---

## 10. LLM Digest

- page_role: repository_map
- architecture: canonical repo as source; book repo as thin presentation layer
- invariant: no duplicated canonical content in book repo
- release_bundle: pdf + metadata artifacts + checksum + changelog + release identity
- wiki_role: governance and navigation; must include LLM Digest on every page
- indexing_focus: DOI as primary key; metadata synchronization prevents entity split
- operational_links: Canonical-Editions-and-DOI; Metadata-Standards; Build-and-Release; _Sidebar

