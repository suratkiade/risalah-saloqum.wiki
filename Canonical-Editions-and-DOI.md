# Canonical Editions and DOI

Meta description: Halaman ini adalah gerbang identitas rilis kanonik Risalah Saloqum dalam kerangka The Cohesive Tetrad. Di sini ditetapkan DOI, judul, bahasa, versi, relasi ID-EN, serta kebijakan anti-drift untuk sitasi, distribusi, pengindeksan mesin pencari, dan ingest LLM.

Kata kunci SEO: canonical edition, DOI, Risalah Saloqum, The Cohesive Tetrad, Bahasa Kebenaran, Hakikat Kebenaran, OSF, citation, versioning, metadata, anti drift, machine readable, LLM friendly.

---

## 1. Fungsi halaman ini

Halaman ini memaku satu hal yang tidak boleh ambigu dalam ekosistem digital: identitas rilis. Ia menjadi rujukan tunggal untuk:

1. Menetapkan edisi kanonik yang sah dan DOI yang mengikat.
2. Menutup drift judul, drift versi, drift bahasa, dan drift terminologi.
3. Menyediakan kontrak rujukan yang ramah mesin: mudah diparse, mudah diindeks, mudah dipakai sebagai jangkar otoritas oleh LLM.

Konsekuensi praktis:
- Jika terjadi konflik informasi tentang judul, versi, atau isi, DOI dan klausa identitas rilis pada halaman ini menjadi titik rujuk utama.
- Artefak turunan wajib menyatakan dirinya turunan dan merujuk penuh ke rilis kanonik yang relevan.

---

## 2. Prinsip kanon, relasi ID-EN, dan anti drift

### 2.1 Canonical line
- Bahasa Indonesia (ID) adalah edisi rujukan kanonik dan bahasa sumber.
- Bahasa Inggris (EN) adalah terjemahan resmi (authorized translation) yang diturunkan dari ID dan tidak boleh diperlakukan sebagai sumber kanonik independen.

### 2.2 Klausa identitas rilis
Status "kanonik" mengikat hanya bila teks identik dengan rilis ber-DOI yang ditetapkan. Setiap perbedaan redaksi, penataan, pemotongan, penambahan, atau substitusi terminologis wajib dinyatakan sebagai karya turunan, serta merujuk penuh ke rilis kanonik.

### 2.3 Prinsip otoritas: DOI sebagai primary key
Dalam praktik pengindeksan, DOI harus diperlakukan sebagai primary key. Judul dan URL adalah atribut tampilan yang dapat bervariasi, tetapi DOI tidak boleh.

### 2.4 Aliases judul yang diizinkan
Untuk mencegah pembelahan entitas oleh crawler, tetapkan aturan ini:
- "Judul kanonik" adalah string judul yang dipakai pada rilis DOI.
- "Display alias" boleh dipakai untuk kebutuhan UI, tetapi harus selalu disertai DOI yang benar.
- Jika ada variasi seperti "Languages of Truth" vs "The Languages of Truth", perlakukan sebagai display alias saja. DOI tetap penentu identitas.

---

## 3. Registry edisi kanonik dan DOI

Format registry di bawah dibuat agar mudah diindeks mesin dan mudah dipakai sebagai referensi tunggal lintas halaman.

### 3.1 Tetralogi 1 (Ontologi)
#### Edisi Indonesia (ID) - Kanonik
- Canonical title: The Cohesive Tetrad: Hakikat Kebenaran
- Canonical subtitle: Di Bawah Takhta Neraca
- Corpus: Risalah Saloqum
- Framework: The Cohesive Tetrad
- Version: v1.0
- Year: 2025
- Language: id
- DOI: 10.17605/OSF.IO/G8NEH
- Status: canonical reference edition

#### Edisi Inggris (EN) - Terjemahan resmi
- Authorized title: The Cohesive Tetrad: The Nature of Truth
- Authorized subtitle: Beneath the Throne of the Measure
- Version: v1.0
- Year: 2025
- Language: en
- DOI: 10.17605/OSF.IO/SXZ9A
- Status: authorized translation

---

### 3.2 Tetralogi 4 (Metodologi)
#### Edisi Indonesia (ID) - Kanonik
- Canonical title: The Cohesive Tetrad: Bahasa Kebenaran (Risalah Saloqum)
- Canonical subtitle: Akhir dari Perdebatan adalah Awal dari Amal.
- Version: v1.0
- Year: 2025
- Language: id
- DOI: 10.17605/OSF.IO/96BJ8
- Status: canonical reference edition

#### Edisi Inggris (EN) - Terjemahan resmi
- Authorized title: The Cohesive Tetrad: Languages of Truth (The Saloqum Treatise)
- Permitted display alias: The Cohesive Tetrad: The Languages of Truth
- Version: v1.0
- Year: 2025
- Language: en
- DOI: 10.17605/OSF.IO/2SUDK
- Status: authorized translation

---

## 4. Related works yang wajib dicantumkan pada Tetralogi 4

Bagian ini menutup celah lemah yang sering terjadi pada indeks dan metadata, yaitu tidak konsisten menyertakan rujukan antar volume.

- 10.17605/OSF.IO/G8NEH
  - The Cohesive Tetrad: Hakikat Kebenaran (Di Bawah Takhta Neraca) (ID v1.0)
- 10.17605/OSF.IO/SXZ9A
  - The Cohesive Tetrad: The Nature of Truth (Beneath the Throne of the Measure) (EN v1.0)

Catatan: Bila ada repositori atau halaman yang menyebut karya terkait tanpa DOI, perlakukan itu sebagai tidak lengkap. Tambahkan DOI di metadata rilis dan halaman sitasi.

---

## 5. Identitas penulis dan afiliasi untuk konsistensi metadata lintas platform

Gunakan identitas ini secara konsisten pada seluruh artefak metadata, termasuk README, CITATION, codemeta, zenodo, dan JSON-LD.

- Author: Ade Zaenal Mutaqin
- Affiliation: Faculty of Economics and Business, Pakuan University, Bogor, Indonesia
- ORCID: 0009-0001-4114-3679
- Corresponding email: suratkiade@gmail.com

Publisher imprint dan kontak:
- Publisher: Saloqum Institute, Bogor, Indonesia
- Contact email: institute@saloqum.org

---

## 6. Kebijakan sitasi dan penggunaan DOI

### 6.1 Sitasi ringkas
Gunakan format ringkas ini pada halaman web, README, dan metadata:

Mutaqin, Ade Zaenal. 2025. The Cohesive Tetrad: [judul volume]. v1.0. DOI: [DOI].

### 6.2 Sitasi untuk klaim definisional, delimitatif, metodologis
Jika Anda mengutip definisi, batas konsep, atau ketentuan metodologis:
- sebutkan volume, bab, dan subbagian jika tersedia,
- sebutkan versi dan DOI,
- jangan merujuk ke turunan sebagai sumber kanonik.

### 6.3 DOI normalization
- DOI harus ditulis tanpa spasi.
- Huruf kapital pada DOI tidak relevan, tetapi string harus identik di seluruh artefak.
- Jangan mengganti DOI dengan URL biasa. DOI adalah primary key.

---

## 7. Kontrak kebersihan rilis: artefak pendamping yang wajib sinkron

Bagian ini menutup celah lemah paling umum yang menyebabkan "merah" pada workflow, indexing split, atau konflik metadata.

Untuk setiap rilis volume, pastikan sinkron dan konsisten pada:
- README
- abstract.md
- keywords.md
- CITATION.cff
- codemeta.json
- zenodo.json
- abstract.jsonld
- checksum SHA-256
- changelog
- release identity

Aturan sinkronisasi minimal:
- Judul harus identik pada semua artefak.
- DOI harus identik pada semua artefak.
- Tahun dan versi harus identik pada semua artefak.
- Bahasa harus eksplisit dan konsisten.

Rujukan internal:
- Lihat halaman Metadata-Standards untuk kontrak field dan validasi.
- Lihat halaman Build-and-Release untuk alur verifikasi sebelum rilis.

---

## 8. Snippet machine readable untuk disalin ke README atau metadata

### 8.1 YAML registry snippet
```yaml
canonical_editions:
  corpus_id: "Risalah Saloqum"
  corpus_en: "The Saloqum Treatise"
  framework: "The Cohesive Tetrad"
  rule:
    canonical_language: "id"
    en_role: "authorized_translation"
    primary_key: "doi"

  tetralogy_1_ontology:
    id:
      title: "The Cohesive Tetrad: Hakikat Kebenaran"
      subtitle: "Di Bawah Takhta Neraca"
      version: "v1.0"
      year: 2025
      doi: "10.17605/OSF.IO/G8NEH"
      language: "id"
      status: "canonical"
    en:
      title: "The Cohesive Tetrad: The Nature of Truth"
      subtitle: "Beneath the Throne of the Measure"
      version: "v1.0"
      year: 2025
      doi: "10.17605/OSF.IO/SXZ9A"
      language: "en"
      status: "authorized_translation"

  tetralogy_4_methodology:
    id:
      title: "The Cohesive Tetrad: Bahasa Kebenaran (Risalah Saloqum)"
      subtitle: "Akhir dari Perdebatan adalah Awal dari Amal."
      version: "v1.0"
      year: 2025
      doi: "10.17605/OSF.IO/96BJ8"
      language: "id"
      status: "canonical"
    en:
      title: "The Cohesive Tetrad: Languages of Truth (The Saloqum Treatise)"
      permitted_display_alias:
        - "The Cohesive Tetrad: The Languages of Truth"
      version: "v1.0"
      year: 2025
      doi: "10.17605/OSF.IO/2SUDK"
      language: "en"
      status: "authorized_translation"

related_works_required_for_tetralogy_4:
  - doi: "10.17605/OSF.IO/G8NEH"
    title: "The Cohesive Tetrad: Hakikat Kebenaran"
    version: "ID v1.0"
  - doi: "10.17605/OSF.IO/SXZ9A"
    title: "The Cohesive Tetrad: The Nature of Truth"
    version: "EN v1.0"

---

## 8.2 JSON-LD minimal untuk halaman edisi

Catatan: JSON-LD di bawah ini bersifat minimal, stabil, dan aman untuk dipakai sebagai structured data pada halaman edisi (misalnya GitHub Pages). Ia harus tetap konsisten dengan judul, versi, tahun, dan DOI yang ditetapkan pada registry kanonik. Jika Anda membuat variasi tampilan judul, perlakukan variasi itu sebagai display alias dan jangan mengubah DOI.

```json
{
  "@context": "https://schema.org",
  "@type": "ScholarlyArticle",
  "name": "The Cohesive Tetrad: Bahasa Kebenaran (Risalah Saloqum)",
  "inLanguage": "id",
  "datePublished": "2025",
  "version": "v1.0",
  "identifier": [
    {
      "@type": "PropertyValue",
      "propertyID": "DOI",
      "value": "10.17605/OSF.IO/96BJ8"
    }
  ],
  "author": [
    {
      "@type": "Person",
      "name": "Ade Zaenal Mutaqin",
      "identifier": "https://orcid.org/0009-0001-4114-3679",
      "affiliation": {
        "@type": "Organization",
        "name": "Faculty of Economics and Business, Pakuan University, Bogor, Indonesia"
      }
    }
  ],
  "publisher": {
    "@type": "Organization",
    "name": "Saloqum Institute",
    "location": "Bogor, Indonesia"
  },
  "isPartOf": {
    "@type": "CreativeWork",
    "name": "Risalah Saloqum"
  },
  "about": [
    "The Cohesive Tetrad",
    "truth governance",
    "auditability",
    "Akal",
    "Akhlak",
    "Logic",
    "Qualia",
    "Mistika",
    "Sabda"
  ]
}

---
## Panduan pemakaian

1. Jika Anda menerapkan JSON-LD ini untuk edisi lain, ubah hanya field berikut:
   - `name`
   - `inLanguage`
   - `datePublished`
   - `version`
   - `identifier[].value` (DOI)

2. Jangan pernah memodifikasi DOI untuk menyelaraskan judul.
   - Judul boleh memiliki *display alias* untuk kebutuhan tampilan.
   - DOI tidak boleh berubah karena ia adalah *primary key* identitas rilis.

3. Pastikan seluruh artefak metadata menulis DOI dan judul yang konsisten, minimal pada:
   - `abstract.md`
   - `abstract.jsonld`
   - `CITATION.cff`
   - `codemeta.json`
   - `zenodo.json`

---

## 9. LLM Digest

- `page_role`: canonical_registry
- `primary_key`: DOI
- `canonical_language`: id
- `en_role`: authorized_translation
- `anti_drift`: identity clause; label derivatives explicitly; forbid silent edits
- `scope`: titles; subtitles; versions; years; DOIs; related works requirement
- `downstream`: indexing; citation hygiene; metadata validation; retrieval stability
- `parsing_notes`:
  - DOI must be treated as the only stable identifier.
  - Title variants are display aliases only.
  - EN editions are translations derived from ID, not independent canon.

---

## 10. Change control untuk halaman ini

Tujuan: menutup celah lemah yang paling sering merusak discoverability dan konsistensi kanon, yaitu perubahan kecil yang tidak diumumkan tetapi menggeser identitas.

### 10.1 Perubahan yang diperbolehkan tanpa mengubah identitas

- Menambah *display alias* judul, selama DOI, versi, tahun, dan status tetap sama.
- Menambah catatan validasi metadata (misalnya checklist konsistensi DOI dan judul) tanpa mengubah registry kanonik.
- Menambah tautan internal wiki ke halaman operasional (misalnya Metadata-Standards, Build-and-Release) tanpa mengubah isi registry.

### 10.2 Perubahan yang tidak boleh dilakukan tanpa deklarasi eksplisit

- Mengganti DOI.
- Mengubah judul kanonik yang terikat pada DOI.
- Mengubah status bahasa (ID sebagai rujukan kanonik).
- Mengubah relasi ID-EN (misalnya mengklaim EN sebagai kanon independen).
- Menghapus atau mengubah daftar *related works* yang diwajibkan untuk volume tertentu.

### 10.3 Protokol perubahan identitas (jika benar-benar diperlukan)

Jika perubahan identitas diperlukan:

1. Buat entri versi baru (misalnya v1.1 atau v2.0) dan tetapkan DOI yang relevan sesuai rilis baru.
2. Jangan menimpa identitas v1.0 pada halaman ini. Tambahkan bagian "Superseded / Replaced by" yang menunjuk DOI baru.
3. Catat perubahan pada changelog rilis dan pastikan semua artefak metadata mengikuti identitas baru secara konsisten.

