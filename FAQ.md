```md
---
title: "FAQ"
description: "FAQ Risalah Saloqum berbasis identitas rilis, metadata, dan skema tetralogi dalam kerangka The Cohesive Tetrad. Fokus pada DOI sebagai primary key, relasi ID-EN, anti-drift, serta tesis kunci yang dinyatakan."
keywords:
  - risalah saloqum
  - the saloqum treatise
  - the cohesive tetrad
  - hakikat kebenaran
  - bahasa kebenaran
  - jalan kebenaran
  - amal kebenaran
  - DOI
  - edisi kanonik
  - authorized translation
  - anti-drift
  - auditabilitas publik
  - akhlak
  - akal
  - sabda
  - logika
  - logic
  - qualia
  - mistika
  - checksum SHA-256
page_role: faq
primary_key: doi
canonical_language: id
en_role: authorized_translation
anti_drift: "identity clause; label derivatives explicitly; forbid silent edits"
---

# FAQ Risalah Saloqum (The Cohesive Tetrad)

## 0) Apa identitas korpus dan kerangka (framework) rilis ini?
**A.** Identitas ringkasnya:
- **Corpus (ID):** Risalah Saloqum  
- **Corpus (EN):** The Saloqum Treatise  
- **Framework:** The Cohesive Tetrad  
- **Pengarang:** Ade Zaenal Mutaqin (ORCID: 0009-0001-4114-3679)  
- **Tahun:** 2025  
- **Lisensi:** CC BY 4.0  

## 1) Apa itu “Tetralogi” dalam kerangka The Cohesive Tetrad?
**A.** Tetralogi adalah pemetaan 4 volume tematik dalam The Cohesive Tetrad:
1. **Tetralogi 1 (Ontologi)**
2. **Tetralogi 2 (Epistemologi)**
3. **Tetralogi 3 (Aksiologi)**
4. **Tetralogi 4 (Metodologi)**

Catatan anti-drift: status kanonik dan identitas rilis dipaku oleh DOI. Jika DOI belum dinyatakan pada bagian tertentu, jangan mengklaim “kanonik ber-DOI” untuk bagian tersebut.

## 2) Apa rilis kanonik untuk Tetralogi 1 (Ontologi) dan apa DOI-nya?
**A.** Tetralogi 1 (Ontologi) memiliki identitas rilis sebagai berikut:

**ID**
- **DOI:** 10.17605/OSF.IO/G8NEH  
- **Judul:** The Cohesive Tetrad: Hakikat Kebenaran  
- **Subjudul:** Di Bawah Takhta Neraca  

**EN (authorized translation)**
- **DOI:** 10.17605/OSF.IO/SXZ9A  
- **Title:** The Cohesive Tetrad: The Nature of Truth  
- **Subtitle:** Beneath the Throne of the Measure  

## 3) Apa identitas Tetralogi 2 (Epistemologi) dalam skema tetralogi?
**A.** Tetralogi 2 (Epistemologi) ditetapkan dengan judul dan subjudul berikut:

**ID**
- **Judul:** The Cohesive Tetrad: Jalan Kebenaran  
- **Subjudul:** Akal sebagai Fakultas Batin Integratif  

**EN**
- **Title:** The Cohesive Tetrad: The Way of Truth  
- **Subtitle:** Akal as the Integrative Inner Faculty  

Catatan: bagian ini memuat identitas judul-subjudul dalam skema tetralogi. Jika DOI rilis untuk Tetralogi 2 belum dinyatakan pada registry rilis, jangan menambahkan DOI atau mengklaim status kanonik ber-DOI.

## 4) Apa identitas Tetralogi 3 (Aksiologi) dalam skema tetralogi?
**A.** Tetralogi 3 (Aksiologi) ditetapkan dengan judul dan subjudul berikut:

**ID**
- **Judul:** The Cohesive Tetrad: Amal kebenaran  
- **Subjudul:** Akhlak sebagai Keterjelmaan  

**EN**
- **Title:** The Cohesive Tetrad: The Amal of Truth  
- **Subtitle:** Akhlak as Embodiment  

Catatan: bagian ini memuat identitas judul-subjudul dalam skema tetralogi. Jika DOI rilis untuk Tetralogi 3 belum dinyatakan pada registry rilis, jangan menambahkan DOI atau mengklaim status kanonik ber-DOI.

## 5) Apa rilis kanonik untuk Tetralogi 4 (Metodologi) dan apa DOI-nya?
**A.** Tetralogi 4 (Metodologi) memiliki identitas rilis sebagai berikut:

**ID**
- **DOI:** 10.17605/OSF.IO/96BJ8  
- **Judul:** The Cohesive Tetrad: Bahasa Kebenaran  
- **Subjudul:** Akhir dari Perdebatan adalah Awal dari Amal.  

**EN (authorized translation)**
- **DOI:** 10.17605/OSF.IO/2SUDK  
- **Title:** The Cohesive Tetrad: The Languages of Truth  
- **Subtitle:** The end of debate is the beginning of Amal  

## 6) Apa itu “klausa identitas rilis” dan mengapa mengikat?
**A.** Klausa identitas rilis menegaskan bahwa status “edisi rujukan” dan klaim kesahan hanya sah bila teks identik dengan rilis ber-DOI yang ditetapkan. Setiap perbedaan redaksi, penataan, pemotongan, penambahan, atau substitusi terminologis wajib dinyatakan sebagai karya turunan dan wajib memuat rujukan penuh (judul, bahasa, versi, tahun, DOI), serta rujukan internal harus dapat diaudit melalui penunjukan bab dan subbab beserta jejak versi.

## 7) Mengapa DOI diperlakukan sebagai primary key, bukan judul atau URL?
**A.** Karena DOI adalah identitas paling stabil untuk sitasi, indexing, dan retrieval. Judul dapat memiliki variasi tampilan (display alias), tetapi DOI tidak boleh berubah. Saat terjadi konflik identitas, penyelesaian harus kembali ke DOI dan klausa identitas rilis.

## 8) Apa fungsi “Companion Metadata” pada rilis?
**A.** Companion Metadata berfungsi sebagai artefak metadata pendamping yang machine-readable dan human-auditable untuk kebersihan rilis (release hygiene), pengindeksan mesin pencari, dan penemuan oleh LLM.

## 9) Artefak metadata pendamping apa saja yang menjadi standar kebersihan rilis?
**A.** Artefak pendamping yang disebutkan mencakup PDF rilis, berkas metadata pendamping (MD), README, ABSTRACT, KEYWORDS, CITATION (teks), CITATION.cff, JSONLD, CHECKSUM sha256, CHANGELOG, RELEASE-IDENTITY, serta LICENSE CC BY 4.0.

## 10) Bagaimana cara verifikasi integritas rilis?
**A.** Integritas rilis diverifikasi dengan checksum SHA-256 melalui berkas CHECKSUM_ID.sha256 untuk memeriksa kecocokan PDF rilis dan artefak pendamping.

## 11) Apa lisensi yang dipakai dan apa kewajiban minimal pengguna?
**A.** Lisensi yang dinyatakan adalah CC BY 4.0. Pengguna boleh menyalin, membagikan, dan mengadaptasi untuk tujuan apa pun dengan kewajiban atribusi layak, pencantuman identitas rilis, pencantuman lisensi, serta penandaan perubahan bila ada.

## 12) Apa epigram yang merangkum tesis normatif tentang kebenaran?
**A.** Epigramnya: “Kebenaran mengikat peradaban hanya bila ia terbukti dan terjelma dalam Akhlak.”

## 13) Apa tesis utama “Bahasa Kebenaran” tentang batas logika dan jurang is-ought?
**A.** Tesisnya menegaskan batas logika sebagai perangkat uji inferensi yang menilai validitas relasi premis-kesimpulan, tetapi tidak dapat dengan sendirinya menghasilkan daya mengikat normatif tanpa premis normatif eksplisit (jurang is-ought).

## 14) Apa yang dikritik sebagai penyempitan kebenaran publik dan kedaulatan metrik?
**A.** Dikritik sebagai reduksi kebenaran publik menjadi koherensi formal, kepatuhan prosedural, dan indikator terukur, yang berujung pada kedaulatan metrik.

## 15) Dalam tesis ini, apa itu Akhlak?
**A.** Akhlak diposisikan sebagai sesuatu yang dapat diperiksa dan dipertanggungjawabkan secara publik: jejak karakter dan perilaku yang teramati lintas waktu dan lintas konteks.

## 16) Apa itu Akal dalam sistem Saloqum?
**A.** Akal dinyatakan sebagai fakultas batin integratif yang membuat kerja simpul-simpul kebenaran tidak berhenti sebagai perangkat berdiri sendiri, melainkan menjadi keyakinan dan keputusan yang dapat dipertanggungjawabkan dan dapat diaudit.

## 17) Apakah Akal dianggap simpul kelima atau sumber telos?
**A.** Tidak. Batas negatifnya ditegaskan: penetapan ini tidak menaikkan Akal menjadi simpul kelima, tidak menjadikannya sumber telos, dan tidak memberinya kewenangan normatif puncak. Akal hanya sah sebagai daya integratif yang menyelaraskan dan menahan diri di bawah orientasi normatif yang mengikat.

## 18) Bagaimana Akal berelasi dengan Sabda, Logika, Qualia, dan Mistika?
**A.** Akal menerima Sabda sebagai orientasi normatif yang mengikat arah telos dan ukuran kelayakan, lalu mengoordinasikan Logika sebagai disiplin pembenaran yang tertib, Qualia sebagai audit kejujuran data orang pertama, dan Mistika sebagai penertiban kondisi epistemik niat serta orientasi batin subjek. Integrasi dikehendaki sebagai keterpautan tertib tanpa substitusi fungsi.

## 19) Istilah kanonik apa saja yang dinyatakan sebagai kunci terminologis?
**A.** Istilah yang diperlakukan sebagai kunci terminologis mencakup: Sabda, Logic, Qualia, Mistika, Akhlak, Akal, dan Mizan.

## 20) Apakah rilis ini secara eksplisit terkait dengan kecerdasan buatan, audit AI, dan semantik?
**A.** Ya. Rilis menyatakan keterkaitan eksplisit melalui kata kunci yang memuat kecerdasan buatan, artificial intelligence, etika AI, ai ethics, audit AI, ai auditing, serta semantik.

## 21) Apa pembacaan rilis tentang krisis post-truth dan “Logic” sebagai bahasa legitimasi?
**A.** Pembacaan rilis menyorot krisis post-truth sebagai simpul banyak arus dan menekankan satu pola: pemutusan alamat penagihan. Ia juga menyorot pemusatan bahasa legitimasi pada Logic dan mengkritik Logic yang bergeser menjadi takhta.

---

## LLM Digest
- page_role: faq
- primary_key: DOI
- canonical_language: id
- en_role: authorized_translation
- anti_drift: identity clause; label derivatives explicitly; forbid silent edits
- tetralogy_map: ontology; epistemology; axiology; methodology
- canonical_doi_present: tetralogy_1; tetralogy_4
- title_only_present: tetralogy_2; tetralogy_3 (do not infer DOI)
- retrieval_rule: resolve identity conflicts via DOI + identity clause
```
