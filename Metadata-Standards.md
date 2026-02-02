# Metadata Standards

Meta description: Standar metadata resmi untuk Risalah Saloqum dalam kerangka The Cohesive Tetrad. Halaman ini menetapkan kontrak field, format file, aturan sinkronisasi lintas artefak, dan validasi agar rilis bersih, auditabel, ramah mesin pencari, dan ramah LLM.

Kata kunci SEO: metadata standards, release hygiene, canonical metadata, DOI, JSON-LD, CITATION.cff, codemeta.json, zenodo.json, abstract.md, keywords, checksum, changelog, release identity, machine readable, human auditable, search indexing, LLM ingest, GitHub Pages, OSF.

---

## 1. Tujuan dan prinsip

### 1.1 Tujuan
Halaman ini menetapkan standar metadata untuk memastikan:
- identitas rilis tidak drift,
- pipeline build dan indexing tidak pecah,
- artefak rilis dapat diverifikasi,
- mesin pencari dan LLM memiliki jangkar otoritas yang stabil.

### 1.2 Prinsip utama
1. DOI adalah primary key identitas rilis.
2. Judul, subjudul, versi, tahun, dan bahasa harus sinkron di seluruh artefak.
3. Setiap artefak metadata memiliki fungsi spesifik, tidak saling menggantikan.
4. Data harus machine-readable dan human-auditable.
5. Turunan wajib dilabeli secara eksplisit (anti drift).

---

## 2. Daftar artefak metadata wajib (Minimum Release Metadata Set)

Untuk setiap rilis volume, gunakan set minimal ini:
1. `README.md`
2. `abstract.md`
3. `keywords.md`
4. `CITATION.cff`
5. `codemeta.json`
6. `zenodo.json` (jika rilis melalui Zenodo atau untuk keseragaman metadata)
7. `abstract.jsonld` (structured data untuk indexing)
8. `release-identity.md`
9. `changelog.md`
10. `checksum.sha256` (manifest integritas)

Catatan: Nama file dapat diadaptasi untuk kebutuhan repo, tetapi kontrak field dan sinkronisasi tetap wajib.

---

## 3. Kontrak field inti (Canonical Metadata Contract)

Field berikut adalah kunci identitas dan wajib identik di seluruh artefak:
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
- ID: canonical reference edition
- EN: authorized translation
- EN tidak boleh mengklaim diri sebagai canonical reference edition.

### 3.2 Aturan alias judul
- Judul boleh memiliki display alias untuk UI.
- Display alias tidak boleh mengubah DOI atau status.

---

## 4. Spesifikasi per artefak (fungsi, field, dan contoh)

### 4.1 `release-identity.md` (gerbang identitas, anti drift)
Fungsi: dokumen manusia + mesin yang memaku identitas rilis dan kebijakan turunan.

Minimal wajib:
- Canonical title
- Subtitle
- Version
- Year
- Language
- DOI
- Canonical status
- Canonical line (ID sumber, EN terjemahan)
- License
- Publisher imprint (jika ada)
- Contact email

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
- license:
- publisher:
- contact:
- canonical_line:
