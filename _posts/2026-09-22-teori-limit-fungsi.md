---
title: "Catatan Belajar: Memahami Dasar Teori Limit Fungsi"
date: 2026-09-22 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, matematika, limit-fungsi, catatan-belajar]
math: true
---

Hari ini aku merangkum ulang materi dasar kalkulus tentang **Teori Limit Fungsi** (dari modul IMT Universitas Ciputra Makassar). Intinya, limit bukan soal mencari nilai fungsi *tepat* di sebuah titik, melainkan melihat nilai apa yang **didekati** oleh fungsi $f(x)$ ketika variabel $x$ semakin mendekati suatu titik $a$.

Secara matematis dituliskan sebagai:

$$
\lim_{x \to a} f(x) = L
$$

> Artinya, semakin dekat nilai $x$ ke $a$, semakin dekat pula nilai $f(x)$ ke $L$ — tanpa $x$ harus benar-benar sama dengan $a$.
{: .prompt-info }

---

## 4 Jenis & Cara Menyelesaikan Limit

### 1. Limit Biasa (Substitusi Langsung)

Jika fungsinya berupa polinomial atau fungsi kontinu biasa, cukup substitusikan langsung nilai $a$ ke dalam fungsi.

**Contoh:**

$$
\lim_{x \to 2} (3x^2 - 5x + 1) = 3(2)^2 - 5(2) + 1 = 12 - 10 + 1 = 3
$$

### 2. Limit Kiri dan Limit Kanan

Metode ini dipakai pada **fungsi potongan (*piecewise*)** yang memiliki aturan berbeda di sisi kiri dan kanan suatu titik.

- **Limit kiri ($x \to a^-$):** gunakan persamaan untuk $x < a$.
- **Limit kanan ($x \to a^+$):** gunakan persamaan untuk $x \ge a$ (atau $x > a$).

Syarat agar limit di titik $a$ **ada**:

$$
\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x)
$$

**Contoh:**

Diberikan fungsi:

$$
f(x) = \begin{cases}
x + 2, & x < 1 \\
3x - 1, & x \ge 1
\end{cases}
$$

- Limit kiri: $\lim_{x \to 1^-} f(x) = 1 + 2 = 3$
- Limit kanan: $\lim_{x \to 1^+} f(x) = 3(1) - 1 = 2$

Karena $3 \neq 2$, maka $\lim_{x \to 1} f(x)$ **tidak ada**.

### 3. Limit Aljabar dengan Faktorisasi

Jika substitusi langsung menghasilkan bentuk tak tentu $\frac{0}{0}$ pada fungsi polinomial, **faktorkan** terlebih dahulu, coret faktor pembuat nol, lalu substitusikan ulang.

**Contoh:**

$$
\lim_{x \to 3} \frac{x^2 - 9}{x - 3} = \lim_{x \to 3} \frac{(x - 3)(x + 3)}{x - 3} = \lim_{x \to 3} (x + 3) = 6
$$

### 4. Limit Aljabar dengan Merasionalkan

Jika hasil substitusi adalah $\frac{0}{0}$ dan fungsinya mengandung **bentuk akar**, kalikan pembilang dan penyebut dengan **bentuk sekawannya**.

**Contoh:**

$$
\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} \times \frac{\sqrt{x} + 2}{\sqrt{x} + 2} = \lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{4}
$$

---

## Panduan Cepat Memilih Metode

| Kondisi Soal | Metode Penyelesaian |
| :--- | :--- |
| Fungsi kontinu / polinom biasa | Substitusi langsung |
| Fungsi potongan (*piecewise*) | Cek limit kiri dan limit kanan |
| Hasil $\frac{0}{0}$ (polinom) | Faktorisasi |
| Hasil $\frac{0}{0}$ (ada akar) | Kalikan sekawan (merasionalkan) |

> Selalu mulai dengan **substitusi langsung**. Baru pindah ke faktorisasi atau merasionalkan kalau hasilnya ternyata bentuk tak tentu $\frac{0}{0}$.
{: .prompt-tip }

---

## Rumus Penting yang Wajib Diingat

- **Selisih kuadrat:**

$$
a^2 - b^2 = (a - b)(a + b)
$$

- **Selisih kubik:**

$$
a^3 - b^3 = (a - b)(a^2 + ab + b^2)
$$

- **Sekawan akar:**

$$
(\sqrt{A} - \sqrt{B})(\sqrt{A} + \sqrt{B}) = A - B
$$

---

## Kesalahan yang Sering Terjadi

> **Perhatikan jebakan umum berikut saat mengerjakan soal limit:**
> 1. Menganggap bentuk $\frac{0}{0}$ sama dengan $0$ (padahal ini bentuk tak tentu yang harus disederhanakan dulu).
> 2. Salah memilih cabang rumus pada fungsi potongan.
> 3. Lupa menyederhanakan/mencoret faktor yang sama setelah faktorisasi.
> 4. Hanya mengalikan pembilang dengan sekawan, tapi lupa mengalikan penyebutnya.
{: .prompt-warning }

---

## Checklist Cepat Sebelum Menjawab Soal

- [ ] Sudah mencoba substitusi langsung terlebih dahulu?
- [ ] Apakah hasilnya bukan bentuk $\frac{0}{0}$?
- [ ] Jika fungsi potongan, sudah menghitung limit kiri dan kanan?
- [ ] Jika $\frac{0}{0}$ berbentuk polinom, sudah difaktorkan dan dicoret?
- [ ] Jika $\frac{0}{0}$ terdapat akar, sudah dikalikan sekawan (pembilang & penyebut)?
- [ ] Baru lakukan substitusi akhir setelah bentuk sederhana diperoleh.
