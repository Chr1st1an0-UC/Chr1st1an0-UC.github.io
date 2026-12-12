---
title: "Catatan Belajar: Pengantar Turunan Fungsi (Derivatives)"
date: 2026-10-13 01:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, matematika, turunan, derivatives, catatan-belajar]
math: true
---

Melanjutkan catatan kalkulus sebelumnya tentang limit, kali ini aku merangkum materi **Pengantar Turunan (*Introduction to Derivatives*)**. Konsep turunan sebenarnya berangkat langsung dari limit: bagaimana cara kita mengukur **laju perubahan sesaat** (*instantaneous rate of change*) atau **gradien garis singgung** di satu titik tertentu.

---

## 1. Intuisi & Definisi Turunan

Bayangkan sebuah bola dilempar ke atas dengan fungsi posisi $f(t) = -16t^2 + 48t + 4$. Untuk mencari kecepatan sesaat tepat di $t = 1$, kita hitung gradien garis yang menghubungkan dua titik lalu membuat jaraknya mendekati nol:

$$
f'(t_0) = \lim_{t \to t_0} \frac{f(t) - f(t_0)}{t - t_0}
$$

Supaya lebih praktis saat menurunkan fungsi secara umum, kita misalkan jarak antara $x$ dan $x_0$ sebagai $h = x - x_0$. Dari sini muncul bentuk definisi turunan yang paling sering dipakai:

$$
f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}
$$

> Turunan bisa dilihat sebagai sebuah "mesin" (operator) yang menerima fungsi $f(x)$ lalu menghasilkan fungsi baru $f'(x)$ yang menyatakan kemiringan/laju perubahannya di setiap titik.
{: .prompt-info }

---

## 2. Aproksimasi Linear (*First-Order Approximation*)

Salah satu cara keren memahami turunan adalah sebagai alat untuk **menaksir nilai fungsi** di dekat titik $x_0$ yang sudah kita ketahui nilainya:

- **Aproksimasi orde nol (*zeroth-order*):** hanya menganggap $f(x) \approx f(x_0)$.
- **Aproksimasi linear (*first-order*):** ikut memperhitungkan kemiringan garis singgung di $x_0$:

$$
f(x) \approx f(x_0) + f'(x_0)(x - x_0)
$$

**Contoh cepat — menaksir $2.01^2$:**

Ambil $f(x) = x^2$ (dengan $f'(x) = 2x$), lalu pilih $x_0 = 2$ dan $x = 2.01$:

$$
2.01^2 \approx 2^2 + 2(2)(2.01 - 2) = 4 + 4(0.01) = 4.04
$$

Nilai aslinya adalah $4.0401$ — sangat dekat hanya dengan hitung cepat!

---

## 3. Notasi Operator & Sifat Linearitas

Selain $f'(x)$, turunan juga sering ditulis dalam notasi Leibniz:

$$
\frac{d}{dx} f(x) \quad \text{atau} \quad \frac{df}{dx}
$$

> $\frac{df}{dx}$ adalah **notasi operator**, bukan pecahan biasa. Jadi jangan pernah "mencoret huruf $d$" di pembilang dan penyebut.
{: .prompt-warning }

Dua sifat dasar turunan (disebut **linearitas**) yang bikin perhitungan jadi jauh lebih cepat:

1. **Perkalian konstanta:**

$$
\frac{d}{dx}\big(c \cdot f(x)\big) = c \cdot \frac{d}{dx} f(x)
$$

2. **Penjumlahan & pengurangan:**

$$
\frac{d}{dx}\big(f(x) \pm g(x)\big) = \frac{df}{dx} \pm \frac{dg}{dx}
$$

---

## 4. Aturan Pangkat (*Power Rule*)

Dengan memperluas $(x + h)^n$ menggunakan **Teorema Binomial**, semua suku yang mengandung $h^2$ ke atas akan hilang saat $h \to 0$. Hasil akhirnya adalah rumus andalan untuk menurunkan fungsi pangkat:

$$
\frac{d}{dx} x^n = n x^{n-1}
$$

Menariknya, aturan ini tidak hanya berlaku untuk bilangan bulat positif, tapi untuk **semua bilangan real $n$**:

| Fungsi $f(x)$ | Bentuk Pangkat | Turunan $f'(x)$ |
| :--- | :--- | :--- |
| $c$ (konstanta) | $c \cdot x^0$ | $0$ |
| $x$ | $x^1$ | $1$ |
| $x^2$ | $x^2$ | $2x$ |
| $\sqrt{x}$ | $x^{1/2}$ | $\frac{1}{2}x^{-1/2} = \frac{1}{2\sqrt{x}}$ |
| $\frac{1}{x}$ | $x^{-1}$ | $-x^{-2} = -\frac{1}{x^2}$ |

**Contoh polinomial (gabungan Power Rule + Linearitas):**

$$
f(x) = x^7 - 4x^3 + x + 2 \implies f'(x) = 7x^6 - 12x^2 + 1
$$

> Untuk fungsi akar atau pecahan $\frac{1}{x^k}$, ubah dulu ke bentuk pangkat pecahan/negatif supaya bisa langsung pakai *Power Rule*.
{: .prompt-tip }

---

## 5. Turunan Kedua & Hubungannya dengan Fisika

Kita bisa menurunkan hasil turunan sekali lagi untuk mendapatkan **turunan kedua** (*second derivative*), ditulis $f''(x)$ atau $\frac{d^2}{dx^2} f(x)$.

Pada contoh gerak bola $y = f(t) = -16t^2 + 48t + 4$ (berdasarkan Hukum II Newton $F = ma$):

- **Posisi:** $f(t) = -16t^2 + 48t + 4 \implies f(0) = 4$ ft (tinggi awal bola).
- **Kecepatan (turunan pertama):** $f'(t) = -32t + 48 \implies f'(0) = 48$ ft/s (kecepatan awal ke atas).
- **Percepatan (turunan kedua):** $f''(t) = -32\ \text{ft/s}^2$ (percepatan gravitasi konstan ke bawah).

---

## Ringkasan Cepat untuk Diingat

- [ ] Pahami dua bentuk definisi limit turunan (bentuk $t \to t_0$ dan bentuk $h \to 0$).
- [ ] Gunakan $f(x) \approx f(x_0) + f'(x_0)(x - x_0)$ untuk aproksimasi linear.
- [ ] Manfaatkan sifat linearitas + *Power Rule* ($\frac{d}{dx}x^n = nx^{n-1}$) untuk menurunkan polinomial, akar, dan pecahan sederhana.
- [ ] Ingat makna fisika: posisi $\xrightarrow{\text{turunan 1}}$ kecepatan $\xrightarrow{\text{turunan 2}}$ percepatan.
