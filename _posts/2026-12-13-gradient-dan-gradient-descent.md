---
title: "Catatan Belajar: Gradient & Gradient Descent (Optimasi Numerik)"
date: 2026-12-08 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, multivariable-calculus, gradient, gradient-descent, machine-learning, optimasi, catatan-belajar]
math: true
---

Materi penutup seri Kalkulus Multivariabel! Di catatan ini aku merangkum **Gradient dan Gradient Descent**, jembatan dari kalkulus analitik ($\nabla f = \mathbf{0}$) menuju **optimasi numerik iteratif** yang dipakai komputer untuk melatih model *Machine Learning*.

---

## Bagian I — Gradient, Turunan Arah & Matriks Hessian

### 1. Gradient Vector ($\nabla f$)

Semua turunan parsial suatu fungsi dihimpun menjadi satu vektor bernama **gradient vector**:

$$
\nabla f(x, y) = \begin{bmatrix} \frac{\partial f}{\partial x} \\ \frac{\partial f}{\partial y} \end{bmatrix}, \qquad \nabla f(\mathbf{x}) = \begin{bmatrix} \frac{\partial f}{\partial x_1}, \frac{\partial f}{\partial x_2}, \dots, \frac{\partial f}{\partial x_n} \end{bmatrix}^T
$$

**Contoh utama:** $f(x, y) = x^2 + 2y^2 - 4x - 8y + 20$

$$
\nabla f(x, y) = \begin{bmatrix} 2x - 4 \\ 4y - 8 \end{bmatrix} \implies \nabla f(0, 0) = \begin{bmatrix} -4 \\ -8 \end{bmatrix}
$$

### 2. Kenapa $-\nabla f$ adalah Arah Penurunan Tercepat?

Laju perubahan fungsi ke arah vektor satuan $\mathbf{u}$ (dengan $\|\mathbf{u}\| = 1$) diberikan oleh **turunan arah (*directional derivative*)**:

$$
D_{\mathbf{u}} f = \nabla f \cdot \mathbf{u} = \|\nabla f\| \cos \theta
$$

- Saat $\theta = 0^\circ$ ($\mathbf{u}$ searah $\nabla f$): laju maksimum $+\|\nabla f\|$ → **arah kenaikan tercepat**.
- Saat $\theta = 180^\circ$ ($\mathbf{u}$ berlawanan $\nabla f$): laju minimum $-\|\nabla f\|$ → **arah penurunan tercepat**.
- Saat $\theta = 90^\circ$: $D_{\mathbf{u}} f = 0$ → $\nabla f$ selalu **tegak lurus** terhadap kurva ketinggian (*level curve*).

### 3. Titik Kritis & Matriks Hessian

Titik kritis terjadi saat $\nabla f = \mathbf{0}$. Kelengkungan permukaannya dirangkum dalam **Matriks Hessian**:

$$
H_f = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}, \qquad D = \det(H_f) = f_{xx}f_{yy} - (f_{xy})^2
$$

Pada contoh utama di atas, $\nabla f = \mathbf{0}$ memberi titik kritis $(2, 2)$ dengan $H_f = \begin{bmatrix} 2 & 0 \\ 0 & 4 \end{bmatrix}$, $D = 8 > 0$, dan $f_{xx} = 2 > 0$, sehingga $(2, 2)$ adalah **minimum global** dengan $f(2, 2) = 8$.

---

## Bagian II — Gradient Descent

Pada fungsi nyata yang sangat kompleks, menyelesaikan $\nabla f = \mathbf{0}$ secara analitik sering tidak mungkin. **Gradient Descent** mengatasinya dengan cara iteratif: melangkah berulang kali ke arah $-\nabla f$ hingga mendekati lembah minimum.

### Aturan Pembaruan Utama

Untuk $1, 2, 3$, hingga $n$ variabel, semuanya adalah kasus khusus dari satu persamaan vektor:

$$
\mathbf{x}_{k+1} = \mathbf{x}_k - \alpha \nabla f(\mathbf{x}_k)
$$

| Dimensi | Aturan Pembaruan (*Simultaneous Update*) |
| :--- | :--- |
| 1 variabel | $x_{k+1} = x_k - \alpha f'(x_k)$ |
| 2 variabel | $x_{k+1} = x_k - \alpha f_x(x_k, y_k)$, $\; y_{k+1} = y_k - \alpha f_y(x_k, y_k)$ |
| 3 variabel | $x_{k+1} = x_k - \alpha f_x$, $\; y_{k+1} = y_k - \alpha f_y$, $\; z_{k+1} = z_k - \alpha f_z$ |
| $n$ variabel | $\mathbf{x}_{k+1} = \mathbf{x}_k - \alpha \nabla f(\mathbf{x}_k)$ |

> Pastikan pada fungsi dua variabel atau lebih, semua variabel diperbarui **secara bersamaan** menggunakan gradient dari posisi lama $(x_k, y_k)$.
{: .prompt-tip }

### Peran *Learning Rate* ($\alpha > 0$)

$\alpha$ adalah **hiperparameter** yang mengatur ukuran langkah setiap iterasi:
- **Terlalu kecil:** konvergensi sangat lambat, butuh sangat banyak iterasi.
- **Sesuai:** nilai fungsi turun stabil dan efisien menuju minimum.
- **Terlalu besar:** langkah melompati minimum → berosilasi bolak-balik atau bahkan **divergen** (menjauh).

### Contoh Iterasi pada Fungsi Utama

Untuk $f(x, y) = x^2 + 2y^2 - 4x - 8y + 20$ mulai dari $(x_0, y_0) = (0, 0)$ dengan $\alpha = 0.1$:

| Iterasi $k$ | $x_k$ | $y_k$ | $f(x_k, y_k)$ |
| :--- | :--- | :--- | :--- |
| $0$ | $0.0000$ | $0.0000$ | $20.0000$ |
| $1$ | $0.4000$ | $0.8000$ | $13.4400$ |
| $2$ | $0.7200$ | $1.2800$ | $10.6752$ |
| $3$ | $0.9760$ | $1.5680$ | $9.4218$ |

Terlihat titiknya bergerak mulus menuju minimum analitik $(2, 2)$ dan nilainya terus turun mendekati $8$.

---

## Kriteria Penghentian (*Stopping Criteria*)

Dengan toleransi kecil $\varepsilon > 0$ (misal $10^{-4}$), iterasi dihentikan jika salah satu kondisi terpenuhi:

1. **Norma gradient sangat kecil:** $\|\nabla f(\mathbf{x}_k)\| < \varepsilon$ (permukaan sudah landai).
2. **Perubahan posisi sangat kecil:** $\|\mathbf{x}_{k+1} - \mathbf{x}_k\| < \varepsilon$.
3. **Perubahan nilai fungsi sangat kecil:** $|f(\mathbf{x}_{k+1}) - f(\mathbf{x}_k)| < \varepsilon$.
4. **Batas maksimum iterasi:** $k \ge k_{\max}$ (pengaman agar komputasi tidak berjalan tanpa henti).

> Pada fungsi **non-konveks**, kriteria berhenti hanya menjamin konvergensi ke **titik stasioner** — hasilnya bergantung pada titik awal dan bisa berhenti di minimum lokal atau di dekat titik pelana, bukan jaminan minimum global.
{: .prompt-warning }

---