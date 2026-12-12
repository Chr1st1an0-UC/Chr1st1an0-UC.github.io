---
title: "Catatan Belajar: Chain Rule untuk Fungsi Multivariabel"
date: 2026-11-17 00:00:00 +0800
categories: [Kuliah, Kalkulus]
tags: [kalkulus, multivariable-calculus, chain-rule, turunan-parsial, catatan-belajar]
math: true
---

Lanjutan dari pertemuan pertama Kalkulus Multivariabel, Kali ini aku merangkum modul **Chain Rule untuk Fungsi Multivariabel**. Kalau di pertemuan sebelumnya kita belajar menurunkan fungsi peubah banyak secara langsung, sekarang kita belajar menghitung turunan ketika **variabel-variabelnya masih bergantung pada variabel lain**, inilah fondasi matematis di balik *Backpropagation* pada *Neural Networks*.

---

## 1. Konsep Dasar: Jalur Ketergantungan

Misalkan output $z = f(x, y)$, tetapi $x$ dan $y$ sendiri bergantung pada variabel $t$, yaitu $x = g(t)$ dan $y = h(t)$. Hubungannya membentuk rantai:

$$
t \longrightarrow (x, y) \longrightarrow z
$$

Perubahan pada $t$ (variabel bebas) akan memengaruhi $x$ dan $y$ (variabel antara), yang akhirnya memengaruhi $z$ (variabel terikat).

> **Inti Chain Rule Multivariabel:**
> Turunkan fungsi utama dengan **turunan parsial**, turunkan setiap variabel antara terhadap variabel bebasnya, lalu **kalikan dan jumlahkan** untuk setiap jalur yang ada.
{: .prompt-info }

---

## 2. Empat Bentuk Utama Chain Rule

### Kasus 1: Dua Variabel Antara, Satu Variabel Bebas
Jika $z = f(x, y)$ dengan $x = g(t)$ dan $y = h(t)$:

$$
\frac{dz}{dt} = \frac{\partial z}{\partial x}\frac{dx}{dt} + \frac{\partial z}{\partial y}\frac{dy}{dt} = z_x x' + z_y y'
$$

**Contoh:** $z = x^2 + 3xy + y^2$, dengan $x = 2t + 1$ dan $y = t^2 - 1$.
1. Turunan fungsi utama: $z_x = 2x + 3y$, $z_y = 3x + 2y$.
2. Turunan fungsi antara: $\frac{dx}{dt} = 2$, $\frac{dy}{dt} = 2t$.
3. Gabungkan & substitusi $x, y$:

$$
\frac{dz}{dt} = (2x + 3y)(2) + (3x + 2y)(2t) = 4t^3 + 18t^2 + 6t - 2
$$

### Kasus 2: Dua Variabel Antara, Dua Variabel Bebas
Jika $z = f(x, y)$ dengan $x = g(u, v)$ dan $y = h(u, v)$:

$$
\frac{\partial z}{\partial u} = \frac{\partial z}{\partial x}\frac{\partial x}{\partial u} + \frac{\partial z}{\partial y}\frac{\partial y}{\partial u}, \qquad \frac{\partial z}{\partial v} = \frac{\partial z}{\partial x}\frac{\partial x}{\partial v} + \frac{\partial z}{\partial y}\frac{\partial y}{\partial v}
$$

*(Karena variabel bebasnya ada dua yaitu $u$ dan $v$, semua turunannya berbentuk turunan parsial $\partial$.)*

### Kasus 3: Tiga Variabel Antara, Satu Variabel Bebas
Jika $w = f(x, y, z)$ dengan $x(t), y(t), z(t)$:

$$
\frac{dw}{dt} = \frac{\partial w}{\partial x}\frac{dx}{dt} + \frac{\partial w}{\partial y}\frac{dy}{dt} + \frac{\partial w}{\partial z}\frac{dz}{dt}
$$

### Kasus 4: Tiga Variabel Antara, Dua Variabel Bebas
Jika $w = f(x, y, z)$ dengan $x(u, v), y(u, v), z(u, v)$:

$$
\frac{\partial w}{\partial u} = w_x x_u + w_y y_u + w_z z_u, \qquad \frac{\partial w}{\partial v} = w_x x_v + w_y y_v + w_z z_v
$$

**Contoh ringkas:** $w = x^2 + y^2 + z^2$ dengan $x = u + v$, $y = u^2 - v$, $z = uv$.
- $w_x = 2x$, $w_y = 2y$, $w_z = 2z$
- Terhadap $u$: $w_u = 2x(1) + 2y(2u) + 2z(v) = 4u^3 + 2u + 2v - 4uv + 2uv^2$
- Terhadap $v$: $w_v = 2x(1) + 2y(-1) + 2z(u) = 2u + 4v - 2u^2 + 2u^2v$

---

## 3. Ringkasan Rumus dalam Satu Tabel

| Bentuk Fungsi | Rumus Chain Rule |
| :--- | :--- |
| $z = f(x, y)$, dengan $x(t), y(t)$ | $z' = z_x x' + z_y y'$ |
| $z = f(x, y)$, dengan $x(u, v), y(u, v)$ | $z_u = z_x x_u + z_y y_u$ dan $z_v = z_x x_v + z_y y_v$ |
| $w = f(x, y, z)$, dengan $x(t), y(t), z(t)$ | $w' = w_x x' + w_y y' + w_z z'$ |
| $w = f(x, y, z)$, dengan $x(u, v), y(u, v), z(u, v)$ | $w_u = w_x x_u + w_y y_u + w_z z_u$ dan $w_v = w_x x_v + w_y y_v + w_z z_v$ |

> **Strategi 3 tahap anti-bingung:**
> 1. Turunkan fungsi utama dulu secara parsial.
> 2. Turunkan semua fungsi antara terhadap variabel bebasnya.
> 3. Baru masukkan ke rumus Chain Rule dan substitusi kembali variabel antaranya.
{: .prompt-tip }

---

## 4. Kesalahan yang Sering Terjadi

> **Hati-hati dengan 5 kesalahan umum ini saat mengerjakan soal Chain Rule:**
> 1. Tidak menghitung seluruh turunan parsial dari fungsi utama (ada jalur variabel yang terlewat).
> 2. Keliru menentukan variabel mana yang dianggap konstan.
> 3. Lupa mengalikan turunan parsial fungsi utama dengan turunan variabel antara.
> 4. Salah melakukan substitusi kembali variabel antara ke variabel bebas.
> 5. Mencampuradukkan notasi turunan biasa ($\frac{d}{dt}$) dengan turunan parsial ($\frac{\partial}{\partial u}$).
{: .prompt-warning }

---