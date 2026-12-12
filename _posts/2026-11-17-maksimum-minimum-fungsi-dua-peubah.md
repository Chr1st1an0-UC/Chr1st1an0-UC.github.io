---
title: "Catatan Belajar: Maksimum & Minimum Fungsi Dua Peubah (Optimasi)"
date: 2026-11-17 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, multivariable-calculus, optimasi, titik-kritis, turunan-parsial, catatan-belajar]
math: true
---

Di catatan kali ini aku merangkum materi **Maksimum dan Minimum Fungsi Dua Peubah Menggunakan Turunan Parsial**. Intinya, ini adalah penerapan langsung turunan parsial untuk **optimasi** — mencari kombinasi $(x, y)$ yang memaksimalkan sesuatu (seperti keuntungan) atau meminimalkannya (seperti biaya produksi atau *loss* pada model ML).

---

## 1. Mencari Titik Kritis (*Critical Points*)

Untuk fungsi dua peubah $z = f(x, y)$, titik kritis adalah titik ketika kemiringan di kedua arah sama dengan nol secara bersamaan. Artinya, kita selesaikan sistem persamaan:

$$
\begin{cases}
f_x(x, y) = 0 \\
f_y(x, y) = 0
\end{cases}
$$

Pasangan $(x, y)$ yang ditemukan adalah **kandidat** titik maksimum, minimum, atau titik pelana (*saddle point*).

---

## 2. Uji Turunan Kedua (*Second Derivative Test*)

Setelah mendapat titik kritis, kita klasifikasikan jenisnya memakai turunan parsial kedua ($f_{xx}$, $f_{yy}$, dan $f_{xy}$) lewat rumus **diskriminan ($D$)**:

$$
D = f_{xx} f_{yy} - (f_{xy})^2
$$

| Kondisi $D$ | Kondisi $f_{xx}$ | Kesimpulan |
| :--- | :--- | :--- |
| $D > 0$ | $f_{xx} > 0$ | **Minimum lokal** |
| $D > 0$ | $f_{xx} < 0$ | **Maksimum lokal** |
| $D < 0$ | Bebas | **Titik pelana (*saddle point*)** |
| $D = 0$ | Bebas | **Tidak dapat disimpulkan** |

> **Cara cepat mengingatnya:**
> - $D > 0$ berarti bentuk permukaannya melengkung ke arah yang sama (mangkuk atau kubah): $f_{xx} > 0$ tersenyum $\cup$ (**minimum**), $f_{xx} < 0$ cemberut $\cap$ (**maksimum**).
> - $D < 0$ berarti satu arah naik dan arah lain turun seperti pelana kuda (**saddle point**).
{: .prompt-tip }

---

## 3. Perbandingan 3 Contoh Kasus

### Minimum Lokal
$f(x, y) = x^2 + y^2 - 4x - 6y + 13$
- $f_x = 2x - 4 = 0 \implies x = 2$, dan $f_y = 2y - 6 = 0 \implies y = 3$ → titik kritis $(2, 3)$.
- $f_{xx} = 2$, $f_{yy} = 2$, $f_{xy} = 0 \implies D = (2)(2) - 0^2 = 4 > 0$.
- Karena $D > 0$ dan $f_{xx} > 0$, titik $(2, 3)$ adalah **minimum lokal** dengan nilai $f(2, 3) = 0$.

### Maksimum Lokal
$f(x, y) = -x^2 - 2y^2 + 4x + 8y + 5$
- Titik kritis di $(2, 2)$.
- $f_{xx} = -2$, $f_{yy} = -4$, $f_{xy} = 0 \implies D = (-2)(-4) - 0^2 = 8 > 0$.
- Karena $D > 0$ dan $f_{xx} < 0$, titik $(2, 2)$ adalah **maksimum lokal** dengan nilai $f(2, 2) = 17$.

### Titik Pelana (*Saddle Point*)
$f(x, y) = x^2 - y^2 + 2x - 4y$
- Titik kritis di $(-1, -2)$.
- $f_{xx} = 2$, $f_{yy} = -2$, $f_{xy} = 0 \implies D = (2)(-2) - 0^2 = -4 < 0$.
- Karena $D < 0$, titik $(-1, -2)$ adalah **titik pelana** (bukan maksimum maupun minimum).

---

## 4. Studi Kasus: Optimasi Keuntungan Produksi

Sebuah perusahaan memproduksi Produk A ($x$) dan Produk B ($y$) dengan fungsi keuntungan:

$$
P(x, y) = 100x + 80y - 2x^2 - y^2 - xy
$$

1. **Titik kritis:**
   - $P_x = 100 - 4x - y = 0$
   - $P_y = 80 - 2y - x = 0$
   - Diselesaikan menjadi $x = \frac{120}{7} \approx 17.14$ dan $y = \frac{220}{7} \approx 31.43$.
2. **Uji turunan kedua:**
   - $P_{xx} = -4$, $P_{yy} = -2$, $P_{xy} = -1$
   - $D = (-4)(-2) - (-1)^2 = 7 > 0$, dan $P_{xx} = -4 < 0 \implies$ **maksimum lokal** (sekaligus maksimum global karena bentuknya kuadratik cekung ketat).
3. **Nilai maksimum:**

$$
P_{\max} = \frac{20800}{7} \approx 2971.43
$$

> Dalam praktik bisnis, jika produk tidak bisa diproduksi dalam pecahan, perusahaan cukup mengecek kombinasi bilangan bulat terdekat di sekitar $(17.14, 31.43)$.
{: .prompt-info }

---

