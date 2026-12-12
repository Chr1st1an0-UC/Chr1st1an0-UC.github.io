---
title: "Catatan Belajar: Memahami Fungsi Real, Domain-Range, dan Komposisi"
date: 2026-09-15 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, matematika, fungsi-real, domain-range, komposisi-fungsi, catatan-belajar]
math: true
---

Kali ini aku merangkum materi fondasi sebelum masuk lebih jauh ke kalkulus, yaitu **Fungsi Real**. Materi ini mencakup pengertian dasar fungsi, cara mencari domain dan range, sifat genap/ganjil, operasi aljabar antar fungsi, hingga fungsi komposisi.

---

## 1. Apa itu Fungsi Real?

Bayangkan fungsi sebagai sebuah **mesin hitung**: kita memasukkan angka $x$ (*peubah bebas / input*), lalu mesin mengeluarkan **tepat satu** angka $y = f(x)$ (*peubah terikat / output*).

- **Domain ($D_f$):** himpunan semua masukan ($x$) yang diizinkan.
- **Kodomain:** himpunan daerah kawan tempat keluaran berada.
- **Range ($R_f$):** himpunan semua nilai keluaran $f(x)$ yang benar-benar dihasilkan.

Jika domain dan range keduanya merupakan himpunan bagian dari bilangan real ($\mathbb{R}$), maka fungsinya disebut **fungsi real**.

> Satu input $x$ tidak boleh punya dua output berbeda, tapi beberapa input $x$ yang berbeda boleh menghasilkan output yang sama.
{: .prompt-info }

---

## 2. Menentukan Domain Alamiah & Range

Kalau domain tidak disebutkan secara spesifik, kita pakai **daerah asal alamiah (*natural domain*)**, yaitu semua $x \in \mathbb{R}$ yang membuat $f(x)$ terdefinisi dan bernilai real.

| Bentuk Fungsi | Syarat Domain | Contoh |
| :--- | :--- | :--- |
| Bentuk akar $\sqrt{u}$ | $u \ge 0$ | $f(x) = 3 + \sqrt{1 - 2x} \implies D_f = (-\infty, \frac{1}{2}]$, $R_f = [3, +\infty)$ |
| Bentuk pecahan $\frac{p}{q}$ | $q \neq 0$ | $g(x) = \frac{x + 1}{x - 2} \implies D_g = \mathbb{R} - \{2\}$, $R_g = \mathbb{R} - \{1\}$ |
| Akar kuadrat $\sqrt{2 - x - x^2}$ | $2 - x - x^2 \ge 0$ | $D_f = [-2, 1]$, $R_f = [0, \frac{3}{2}]$ (setengah lingkaran atas) |

> **Tips mencari Range:**
> - Untuk fungsi pecahan, nyatakan $x$ dalam $y$ lalu cek syarat penyebut $y \neq \dots$
> - Untuk fungsi kuadrat / akar kuadrat, ubah ke bentuk **kuadrat sempurna** atau gunakan syarat diskriminan $D \ge 0$.
{: .prompt-tip }

---

## 3. Fungsi Genap dan Fungsi Ganjil

Untuk mengecek simetri grafik fungsi, cukup substitusi $-x$ ke dalam $f(x)$:

- **Fungsi Genap:** $f(-x) = f(x)$ → grafik **simetri terhadap sumbu-$y$**.
  - *Contoh:* $f(x) = x^2 + 3$
- **Fungsi Ganjil:** $f(-x) = -f(x)$ → grafik **simetri terhadap titik asal $(0, 0)$**.
  - *Contoh:* $f(x) = 2x^3 + 4x$
- **Bukan keduanya:** jika $f(-x) \neq f(x)$ dan $f(-x) \neq -f(x)$.
  - *Contoh:* $f(x) = x^4 + x^3 - 2x^2 + 3$
- **Fakta unik:** $f(x) = 0$ adalah **fungsi genap sekaligus fungsi ganjil**.

---

## 4. Operasi Aljabar pada Fungsi

Dua fungsi $f$ dan $g$ dapat dijumlahkan, dikurangkan, dikalikan, dibagi, atau dipangkatkan:

$$
(f \pm g)(x) = f(x) \pm g(x), \qquad (fg)(x) = f(x)g(x), \qquad \left(\frac{f}{g}\right)(x) = \frac{f(x)}{g(x)}
$$

**Aturan Domain Hasil Operasi:**

- Untuk $+$, $-$, dan $\times$:

$$
D_{f+g} = D_{f-g} = D_{f \cdot g} = D_f \cap D_g
$$

- Untuk pembagian $\frac{f}{g}$:

$$
D_{f/g} = (D_f \cap D_g) - \{x \in \mathbb{R} : g(x) = 0\}
$$

> Pada operasi pembagian $\frac{f}{g}$, jangan hanya mengiris $D_f \cap D_g$ — kamu **wajib membuang** nilai $x$ yang membuat penyebut $g(x) = 0$, meskipun bentuk akhirnya sudah disederhanakan!
{: .prompt-warning }

---

## 5. Fungsi Komposisi (Fungsi Bersusun)

Komposisi menggabungkan dua fungsi secara berantai: hasil dari satu fungsi menjadi input bagi fungsi berikutnya.

- **$(g \circ f)(x) = g(f(x))$** ($f$ dilanjutkan $g$), ada jika $R_f \cap D_g \neq \emptyset$.
  - Domain: $D_{g \circ f} = \{x \in D_f : f(x) \in D_g\}$
- **$(f \circ g)(x) = f(g(x))$** ($g$ dilanjutkan $f$), ada jika $R_g \cap D_f \neq \emptyset$.
  - Domain: $D_{f \circ g} = \{x \in D_g : g(x) \in D_f\}$

**Contoh menguraikan komposisi (sangat berguna untuk Aturan Rantai):**

Fungsi $G(x) = \sqrt{1 + \cos^2 x}$ bisa ditulis sebagai $(f \circ g \circ h)(x)$ dengan:
- $h(x) = \cos x$ (paling dalam)
- $g(x) = 1 + x^2$ (tengah)
- $f(x) = \sqrt{x}$ (paling luar)

> Secara umum, komposisi fungsi **tidak bersifat komutatif**: $(g \circ f)(x) \neq (f \circ g)(x)$. Urutan sangat menentukan!
{: .prompt-warning }

---

