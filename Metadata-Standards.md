# Metadata Standards

Meta description: Standar metadata resmi untuk Risalah Saloqum dalam kerangka The Cohesive Tetrad. Halaman ini menetapkan kontrak field, artefak wajib, format, aturan sinkronisasi lintas artefak, serta protokol validasi agar rilis bersih, auditabel, ramah mesin pencari, dan ramah LLM.

Kata kunci SEO: metadata standards, canonical metadata, release hygiene, DOI, JSON-LD, CITATION.cff, codemeta.json, zenodo.json, abstract.md, keywords.md, checksum sha256, changelog, release identity, machine readable, human auditable, search indexing, LLM ingest, GitHub Pages, OSF.

---

## 1. Tujuan dan prinsip

### 1.1 Tujuan
Standar ini ditetapkan untuk memastikan:
- identitas rilis stabil dan tidak drift,
- mesin pencari tidak memecah entitas karena inkonsistensi metadata,
- LLM memperoleh jangkar otoritas yang deterministik untuk retrieval,
- rilis dapat diverifikasi integritasnya dan dapat diaudit.

### 1.2 Prinsip utama (hard constraints)
1. DOI adalah primary key identitas rilis.
2. Judul, subjudul, versi, tahun, dan bahasa harus sinkron di seluruh artefak.
3. Setiap artefak metadata memiliki fungsi spesifik dan tidak saling menggantikan.
4. Metadata harus machine-readable dan human-auditable.
5. Turunan wajib dilabeli eksplisit dan tidak boleh mengklaim status kanonik.
6. Tidak boleh ada perubahan diam-diam: setiap perubahan harus tercatat di changelog.

---

## 2. Minimum Release Metadata Set (artefak wajib)

Untuk setiap rilis volume (mis. v1.0), set minimal ini wajib tersedia:

1. `README.md`
2. `abstract.md`
3. `keywords.md`
4. `CITATION.cff`
5. `codemeta.json`
6. `zenodo.json` (wajib bila deposit Zenodo; disarankan untuk interoperabilitas)
7. `abstract.jsonld`
8. `release-identity.md`
9. `changelog.md`
10. `checksum.sha256`

Catatan:
- Nama file boleh mengikuti kebijakan repo, tetapi fungsi dan kontrak field tidak boleh berubah.
- Jika ada PDF rilis, ia wajib dicakup oleh checksum.

---

## 3. Canonical Metadata Contract (field inti yang mengunci identitas)

Field ini adalah "kunci identitas" dan harus konsisten lintas semua artefak:

- `title`
- `subtitle` (jika ada)
- `version`
- `year`
- `language` (id atau en)
- `doi`
- `canonical_status` (canonical / authorized_translation / derivative)
- `corpus` (Risalah Saloqum / The Saloqum Treatise)
- `framework` (The Cohesive Tetrad)

### 3.1 Aturan relasi ID-EN
- ID: canonical reference edition (bahasa sumber).
- EN: authorized translation (diturunkan dari ID).
- EN tidak boleh mengklaim diri sebagai canonical reference edition.

### 3.2 Aturan alias judul
- Judul boleh memiliki display alias untuk UI atau kebutuhan platform.
- Display alias wajib menyertakan DOI yang benar dan tidak boleh mengubah DOI, versi, tahun, bahasa, atau status.

### 3.3 DOI normalization (aturan penulisan DOI)
- DOI harus ditulis tanpa spasi.
- Perbedaan kapitalisasi bukan masalah teknis, tetapi string harus konsisten di seluruh artefak.
- Jangan mengganti DOI dengan URL biasa; DOI adalah primary key.

---

## 4. Spesifikasi per artefak (fungsi, kontrak, contoh)

### 4.1 `release-identity.md` (gerbang identitas dan anti drift)
Fungsi:
- memaku identitas rilis dan status kanon,
- menjadi rujukan manusia dan mesin untuk anti drift,
- memuat klausul turunan.

Kontrak minimal:
- title, subtitle, version, year, language, doi
- canonical_status
- corpus, framework
- canonical_line (ID sumber; EN terjemahan resmi)
- license
- publisher (jika ada)
- contact (jika ada)

Template minimal:
```md
# Release Identity

- title:
- subtitle:
- version:
- year:
- language:
- doi:
- canonical_status:
- corpus:
- framework:
- canonical_line:
- license:
- publisher:
- contact:

## Identity Clause
Status "kanonik" mengikat hanya bila teks identik dengan rilis ber-DOI yang ditetapkan.
Setiap perbedaan redaksi atau struktur wajib dinyatakan sebagai turunan dan merujuk penuh ke rilis kanonik.
