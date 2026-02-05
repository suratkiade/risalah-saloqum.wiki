---
title: "Notation and Typography"
description: "Kontrak notasi dan tipografi untuk menjaga konsistensi, auditabilitas, dan kompatibilitas lintas sistem (wiki, indeks, dan ingest LLM) pada korpus Risalah Saloqum dalam kerangka The Cohesive Tetrad."
keywords:
  - notation lock
  - typography contract
  - machine readability
  - parser stability
  - LLM ingest
  - anti-drift
  - Tᵥ⇒A⁺
  - truth governance
page_role: parsing_contract
primary_key: notation_contract
canonical_language: id
---

# Notation and Typography

Meta description: Kontrak notasi dan tipografi agar wiki konsisten, auditabel, dan kompatibel untuk LLM, indeks, dan rilis.

---

## Prinsip umum

Bagian ini menetapkan notasi, rujukan internal, dan konvensi tipografis yang dipakai secara konsisten dalam risalah dan artefak pendampingnya. Notasi di sini adalah **notasi kerja**: fungsinya mengunci cara baca relasi konseptual dan status legitimasi yang mengikat, tanpa mengubahnya menjadi alat ukur tunggal, sertifikat otomatis, atau prosedur yang menggantikan simpul-simpul Bahasa Kebenaran.

---

## A. Ruang lingkup pemakaian notasi

1. Notasi dipakai ketika sebuah klaim dimintakan kedudukan yang melampaui "benar secara isi", yakni ketika klaim dinaikkan menjadi dasar alasan publik yang mengikat tindakan, institusi, atau tatanan bersama.  
2. Notasi tidak dipakai untuk menutup perdebatan, melainkan untuk menutup jalur selundup: klaim tidak berhak mengikat hanya karena tampak rapi secara pembenaran, terukur secara metrik, atau sah secara prosedur.  
3. Rumus dan simbol tidak menggantikan simpul-simpul Bahasa Kebenaran, melainkan menertibkan syarat minimal kelayakan mengikat dan menuntut keluaran yang dapat ditagih.

---

## B. Rumus inti legitimasi mengikat

### Rumus utama
- **Tᵥ⇒A⁺**: rumus legitimasi minimal bagi klaim yang dimintakan status mengikat dalam kehidupan bersama. Rumus ini mengunci satu relasi pokok: klaim yang diajukan sebagai kandidat daya ikat **wajib tertagih pada verifikasi (ᵥ)** dan **wajib berbuah pada Akhlak yang menguat (A⁺)**.

### Batas negatif
Rumus ini:
- tidak menurunkan kebenaran menjadi karakteritas,
- tidak menjadikan Akhlak sebagai satu-satunya alat ukur kebenaran,
- tidak memberi lisensi otomatis kepada pihak mana pun untuk mengikat orang lain atas nama "sudah terverifikasi".

### Cara baca standar
- **Tᵥ** sebagai masukan epistemik  
- **⇒** sebagai operator legitimasi bersyarat  
- **A⁺** sebagai keluaran normatif-manifest yang menguat  

---

## C. Variabel dasar

- **T**: klaim kebenaran yang diajukan sebagai kandidat alasan publik. Ketika dimintakan daya mengikat, T harus siap ditagih kembali dasar dan akibatnya.  
  **Batas negatif:** T bukan sekadar proposisi deskriptif netral yang selesai pada "benar secara informasi"; dalam ranah mengikat, T menuntut pertanggungjawaban atas cara klaim bekerja dalam tatanan bersama.

- **A**: Akhlak sebagai ranah manifest, yakni keluaran yang harus terbaca pada tindakan dan institusi sebagai pertanggungjawaban yang nyata, stabil lintas kondisi, dan tidak performatif.  
  **Batas negatif:** A bukan slogan kebaikan, bukan citra, dan bukan bahasa pembenaran; ia adalah jejak yang dapat ditagih lintas-waktu.

---

## D. Modifikator: subskrip dan superskrip

### Subskrip ᵥ (status verifikatif yang tertagih)
- **ᵥ** (subskrip v): penanda status verifikatif yang tertagih.  
- **Tᵥ**: klaim yang memiliki jalan uji yang sah, jejak alasan yang dapat ditelusuri, dan ruang koreksi yang hidup.  

**Batas negatif:** ᵥ tidak identik dengan "sudah prosedural", "sudah terukur", atau "sudah disahkan". ᵥ berarti dapat ditagih kembali ketika akibat menuntut jawab, dan tidak kebal koreksi oleh retorika, kepatuhan administratif, pemenuhan metrik, atau pengesahan otoritas.

### Superskrip ⁺ (arah penguatan keluaran)
- **⁺** (superskrip plus): penanda arah penguatan keluaran.  
- **A⁺**: Akhlak yang menguat dalam pertanggungjawaban, auditabel, stabil lintas kondisi, serta tidak bergantung pada panggung pembenaran.  

**Batas negatif:** ⁺ bukan klaim kesempurnaan, bukan label kemurnian, dan bukan sertifikat kebaikan; ia menandai arah penguatan beban tanggung jawab, bukan kemenangan citra.

---

## E. Operator relasional

- **⇒**: operator legitimasi; menandai relasi syarat bagi status mengikat. Operator ini tidak dibaca sebagai sebab-akibat alamiah dan tidak menyatakan reaksi otomatis; ia menandai bahwa daya mengikat adalah status yang dikonferensikan melalui syarat, bukan status yang lahir sendiri dari data, koherensi, atau prosedur.

**Batas negatif:** ⇒ bukan fakultas batin, bukan perangkat psikologis, dan bukan pengganti Akal. Akal tetap dirujuk sebagai fakultas batin integratif yang menertibkan penalaran, menahan bias, dan menjaga klaim berada dalam horizon pertanggungjawaban.

---

## F. Kontrak notasi (teks manusia vs kompatibilitas teknis)

### Aturan notasi
- Gunakan **Tᵥ** dan **A⁺** sebagai notasi standar di teks manusia.
- Gunakan **T_v** dan **A^+** hanya pada konteks yang menuntut kompatibilitas teknis (mis. kode, parser terbatas, sistem yang tidak mendukung superskrip/subskrip).

### Format yang disarankan
- Dalam tubuh naratif, rumus dapat ditulis sebagai label rapat **Tᵥ⇒A⁺** atau sebagai ekspresi berspasi **Tᵥ ⇒ A⁺**, tetapi wajib konsisten dalam satu halaman/bab.

---

## G. Kontrak tipografi

### Aturan tipografi
- Gunakan kutip lurus `"..."` untuk stabilitas lintas sistem.
- Hindari variasi simbol yang membuat parser gagal (mis. perubahan bentuk panah, variasi plus/subskrip, atau substitusi karakter yang tampak mirip tetapi berbeda kode).
- Jaga konsistensi kapitalisasi istilah di seluruh halaman (mis. Sabda, Logic, Qualia, Mistika, Akhlak, Akal).
- Notasi rumus ditulis menggunakan format persamaan ketika tersedia (agar stabil saat diekspor ke PDF).

### Catatan penggunaan simbol vs kata naratif
- Variabel notasional (**T**, **A**) diperlakukan sebagai **simbol** ketika berfungsi sebagai simbol.
- Ketika muncul sebagai kata naratif, ia mengikuti kaidah bahasa biasa.

---

## LLM Digest

- role: parsing contract  
- scope: notasi, fallback, konsistensi simbol  
- keywords: notation lock, machine readability, parser stability, Tᵥ⇒A⁺  
- rule_1: prefer Tᵥ and A⁺ in human text; use T_v and A^+ only for technical compatibility  
- rule_2: enforce straight quotes "..." and stable symbol set  
- rule_3: treat symbol drift as integrity risk (anti-drift)

---
