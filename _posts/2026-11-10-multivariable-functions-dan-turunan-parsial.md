---
title: "Catatan Belajar: Multivariable Functions & Turunan Parsial"
date: 2026-11-10 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, multivariable-calculus, turunan-parsial, machine-learning, catatan-belajar]
math: true
---

Masuk ke materi **Multivariate Calculus** ! Di sini kita naik kelas dari fungsi satu variabel $f(x)$ ke **fungsi peubah banyak** dan **turunan parsial (*partial derivatives*)** — dua fondasi penting di balik *Machine Learning*.

---

## 1. Apa itu Fungsi Peubah Banyak?

Di masalah nyata, satu output hampir selalu dipengaruhi lebih dari satu faktor (misalnya produktivitas dipengaruhi tenaga kerja dan jam mesin, atau prediksi model ML dipengaruhi banyak fitur).

Untuk dua variabel bebas $x$ dan $y$, kita tulis:

$$
z = f(x, y)
$$

Atau secara umum untuk $n$ variabel: $z = f(x_1, x_2, \dots, x_n)$.

**Contoh nyata:** Jika indeks produktivitas adalah $P(x, y) = 20x + 30y$ ($x$ = tenaga kerja, $y$ = jam mesin), maka untuk $x = 5$ dan $y = 4$:

$$
P(5, 4) = 20(5) + 30(4) = 220
$$

---

## 2. Domain dan Range Fungsi Dua Variabel

Pada fungsi dua variabel, **domain ($D_f$)** berupa kumpulan pasangan terurut $(x, y) \in \mathbb{R}^2$, sedangkan **range ($R_f$)** adalah himpunan nilai output $z$.

| Fungsi $f(x, y)$ | Domain ($D_f$) | Range ($R_f$) |
| :--- | :--- | :--- |
| $x^2 + y^2$ | $\mathbb{R}^2$ | $\{z \in \mathbb{R} \mid z \ge 0\}$ |
| $5 - x^2 - y^2$ | $\mathbb{R}^2$ | $\{z \in \mathbb{R} \mid z \le 5\}$ |
| $\sqrt{9 - x^2 - y^2}$ | $\{(x, y) \in \mathbb{R}^2 \mid x^2 + y^2 \le 9\}$ | $[0, 3]$ |
| $\frac{1}{x^2 + y^2 - 4}$ | $\{(x, y) \in \mathbb{R}^2 \mid x^2 + y^2 \neq 4\}$ | $\mathbb{R} - \{0\}$ |

---

## 3. Turunan Parsial (*Partial Derivatives*)

Turunan parsial mengukur **tingkat perubahan output terhadap satu variabel saja**, sementara **variabel lainnya dianggap konstan**.

Definisi limitnya:

$$
\frac{\partial f}{\partial x} = \lim_{h \to 0} \frac{f(x + h, y) - f(x, y)}{h}, \qquad \frac{\partial f}{\partial y} = \lim_{h \to 0} \frac{f(x, y + h) - f(x, y)}{h}
$$

> **Prinsip emas turunan parsial:**
> - Saat menurunkan terhadap $x$ ($\frac{\partial f}{\partial x}$), perlakukan $y$ seperti angka konstan biasa (jadi $\frac{\partial}{\partial x}(y^n) = 0$ dan $\frac{\partial}{\partial x}(xy) = y$).
> - Saat menurunkan terhadap $y$ ($\frac{\partial f}{\partial y}$), perlakukan $x$ seperti konstanta.
{: .prompt-tip }

### Contoh Cepat Perhitungan

| Fungsi $f(x, y)$ | $\frac{\partial f}{\partial x}$ | $\frac{\partial f}{\partial y}$ |
| :--- | :--- | :--- |
| $3x^2 + 2xy + 4y^2$ | $6x + 2y$ | $2x + 8y$ |
| $x^3 y^2 + 5x^2 y - 3y^3$ | $3x^2 y^2 + 10xy$ | $2x^3 y + 5x^2 - 9y^2$ |
| $e^{2x + 3y}$ | $2e^{2x + 3y}$ | $3e^{2x + 3y}$ |
| $\frac{x^2}{y} + 3xy$ | $\frac{2x}{y} + 3y$ | $-\frac{x^2}{y^2} + 3x$ |

---

## 4. Turunan Parsial Orde Kedua

Sama seperti kalkulus satu variabel, hasil turunan parsial bisa diturunkan lagi. Untuk $z = f(x, y)$, ada **4 kemungkinan**:

1. $f_{xx} = \frac{\partial^2 f}{\partial x^2}$ (turunkan terhadap $x$, lalu terhadap $x$ lagi)
2. $f_{yy} = \frac{\partial^2 f}{\partial y^2}$ (turunkan terhadap $y$, lalu terhadap $y$ lagi)
3. $f_{xy} = \frac{\partial^2 f}{\partial y \partial x}$ (turunkan terhadap $x$, lalu terhadap $y$)
4. $f_{yx} = \frac{\partial^2 f}{\partial x \partial y}$ (turunkan terhadap $y$, lalu terhadap $x$)

> Untuk fungsi yang turunan keduanya kontinu, urutan turunan campuran tidak memengaruhi hasil:
> $$f_{xy} = f_{yx}$$
{: .prompt-info }

**Contoh:** $f(x, y) = x^3 y^2 + 2x^2 y + 4y^3$
- Orde pertama: $f_x = 3x^2 y^2 + 4xy$ dan $f_y = 2x^3 y + 2x^2 + 12y^2$
- Orde kedua: $f_{xx} = 6xy^2 + 4y$, $f_{yy} = 2x^3 + 24y$
- Campuran: $f_{xy} = 6x^2 y + 4x$ dan $f_{yx} = 6x^2 y + 4x$ (terbukti sama!).

---

## 5. Interpretasi & Kaitan dengan Machine Learning

### Interpretasi Perubahan Lokal
Misalkan $P(x, y) = 20x + 30y - 2x^2 - y^2$. Pada kondisi $x = 3, y = 5$:
- $\frac{\partial P}{\partial x} = 20 - 4(3) = 8$
- $\frac{\partial P}{\partial y} = 30 - 2(5) = 20$

Artinya, perubahan kecil pada $x$ (saat $y$ tetap) mengubah output sekitar $8\times$ perubahan $x$, sedangkan perubahan kecil pada $y$ (saat $x$ tetap) mengubah output sekitar $20\times$ perubahan $y$.

### Fondasi untuk Machine Learning
Dalam model ML sederhana $\hat{y} = w_1 x_1 + w_2 x_2 + b$, kesalahan prediksi diukur dengan **Loss Function**, misalnya:

$$
L(w_1, w_2) = (w_1 - 3)^2 + (w_2 - 2)^2
$$

Turunan parsialnya:

$$
\frac{\partial L}{\partial w_1} = 2(w_1 - 3), \qquad \frac{\partial L}{\partial w_2} = 2(w_2 - 2)
$$

Nilai turunan parsial inilah yang memberi tahu **seberapa besar dan ke arah mana error ($L$) berubah** ketika masing-masing bobot parameter ($w_1, w_2$) digeser — cikal bakal **Chain Rule multivariabel** dan **Backpropagation** pada *Neural Networks*.

---