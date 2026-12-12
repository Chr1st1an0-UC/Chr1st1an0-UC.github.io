---
title: "Catatan Belajar: Teknik Turunan dan Aturan Rantai (Chain Rule)"
date: 2026-10-20 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, matematika, turunan, chain-rule, fungsi-aljabar, catatan-belajar]
math: true
---

Di catatan kali ini aku merangkum modul **Teknik Turunan dan Aturan Rantai pada Fungsi Aljabar**. Kalau sebelumnya kita kenalan dengan konsep dasar turunan dari limit, di sini fokusnya adalah **teknik praktis** untuk menurunkan berbagai bentuk fungsi aljabar — terutama saat fungsi mulai dikali, dibagi, atau bersarang (*nested*) di dalam fungsi lain.

---

## 1. Aturan Dasar Turunan

Dalam praktik sehari-hari, kita tidak lagi menghitung limit setiap kali mencari turunan. Cukup pegang aturan dasar berikut:

| Fungsi | Turunan | Contoh |
| :--- | :--- | :--- |
| $c$ (konstanta) | $0$ | $\frac{d}{dx}(7) = 0$ |
| $x$ | $1$ | $\frac{d}{dx}(x) = 1$ |
| $x^n$ | $nx^{n-1}$ | $\frac{d}{dx}(x^7) = 7x^6$ |
| $cx^n$ | $cnx^{n-1}$ | $\frac{d}{dx}(5x^4) = 20x^3$ |

---

## 2. Teknik Turunan Fungsi Aljabar

### Penjumlahan, Pengurangan & Perkalian Konstanta

Turunan bisa dikerjakan per suku secara terpisah, dan konstanta cukup dikalikan ke hasil turunannya:

$$
\frac{d}{dx}\big[f(x) \pm g(x)\big] = f'(x) \pm g'(x), \qquad \frac{d}{dx}\big[c f(x)\big] = c f'(x)
$$

**Contoh:** $f(x) = 3x^4 - 2x^2 + 7 \implies f'(x) = 12x^3 - 4x$.

### Aturan Perkalian (*Product Rule*)

Jika $y = f(x)g(x)$, maka:

$$
y' = f'g + fg'
$$

**Contoh:** $y = (x^2 + 1)(3x + 2)$
- Misal $u = x^2 + 1 \implies u' = 2x$, dan $v = 3x + 2 \implies v' = 3$.
- Hasil: $y' = 2x(3x + 2) + 3(x^2 + 1) = 9x^2 + 4x + 3$.

### Aturan Pembagian (*Quotient Rule*)

Jika $y = \frac{f(x)}{g(x)}$, maka:

$$
y' = \frac{f'g - fg'}{g^2}
$$

**Contoh:** $y = \frac{x^2 + 3}{x + 1}$
- Misal $f = x^2 + 3 \implies f' = 2x$, dan $g = x + 1 \implies g' = 1$.
- Hasil:

$$
y' = \frac{2x(x + 1) - (x^2 + 3)}{(x + 1)^2} = \frac{x^2 + 2x - 3}{(x + 1)^2}
$$

---

## 3. Aturan Rantai (*Chain Rule*)

Dipakai ketika ada **fungsi di dalam fungsi** (fungsi komposisi), misalnya $(x^2 + 1)^5$ yang tidak bisa langsung diturunkan dengan aturan pangkat biasa.

Jika $y = f(g(x))$, maka:

$$
y' = f'(g(x)) \cdot g'(x)
$$

> **Cara paling gampang mengingatnya:**
> $$\text{Turunan Rantai} = \text{Turunan Luar} \times \text{Turunan Dalam}$$
{: .prompt-tip }

### Langkah Sistematis
1. Identifikasi **fungsi luar** dan **fungsi dalam**.
2. Turunkan fungsi luar (biarkan bagian dalamnya tetap utuh).
3. Turunkan fungsi dalam.
4. Kalikan kedua hasilnya.

**Contoh 1:** $y = (x^2 + 3)^4$
- Turunan luar: $4(x^2 + 3)^3$
- Turunan dalam: $2x$
- Hasil: $y' = 4(x^2 + 3)^3 \cdot 2x = 8x(x^2 + 3)^3$

**Contoh 2:** $y = (2x^3 + x)^8$
- Hasil: $y' = 8(2x^3 + x)^7 (6x^2 + 1)$

### Aturan Rantai Bertingkat (Lebih dari 2 Lapisan)

Kalau fungsinya punya 3 lapisan atau lebih, cukup kupas dari lapisan paling luar ke paling dalam lalu kalikan semuanya.

**Contoh:** $y = \big((x^2 + 1)^3 + 5\big)^2$
- Lapisan luar $(\cdot)^2 \to 2\big((x^2 + 1)^3 + 5\big)$
- Lapisan tengah $(\cdot)^3 \to 3(x^2 + 1)^2$
- Lapisan dalam $x^2 + 1 \to 2x$

Kalikan semua lapisan:

$$
y' = 2\big((x^2 + 1)^3 + 5\big) \cdot 3(x^2 + 1)^2 \cdot 2x = 12x(x^2 + 1)^2\big((x^2 + 1)^3 + 5\big)
$$

---

## 4. Panduan Cepat Memilih Teknik

| Bentuk Fungsi | Teknik yang Dipakai |
| :--- | :--- |
| $x^5$ | Aturan Pangkat |
| $3x^4 - 2x$ | Penjumlahan / Pengurangan |
| $(x^2 + 1)(x - 3)$ | Aturan Perkalian |
| $\frac{x^2 + 1}{x - 1}$ | Aturan Pembagian |
| $(x^2 + 1)^4$ atau $(2x^3 + x)^5$ | Aturan Rantai |

---

## 5. Kesalahan Umum yang Wajib Dihindari

> **Dua jebakan klasik saat menurunkan fungsi aljabar:**
> 1. **Lupa mengalikan turunan dalam pada aturan rantai:** menurunkan $(x^2 + 1)^5$ menjadi $5(x^2 + 1)^4$ itu **salah**. Yang benar harus dikali $2x$ sehingga hasilnya $10x(x^2 + 1)^4$.
> 2. **Menurunkan pembilang & penyebut secara terpisah:** pada $\frac{x^2 + 1}{x + 2}$, tidak boleh langsung menurunkan atas dan bawahnya sendiri-sendiri. Wajib gunakan **aturan pembagian**.
{: .prompt-warning }

---