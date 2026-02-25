# Coffee-Sales-Using-SQL
Analisis data menggunakan PostgreSQL atau melalui DBeaver

Baik 👍 karena isinya berbeda, berarti kita buat **2 README terpisah** sesuai dengan masing-masing project dari:

1. 📊 **Coffee Sales Analysis (Dataset Generate)**: ([https://www.canva.com/design/DAGS4kgtatQ/uqSWZ5XCG1XoRCR_XiuctA/edit?utm_content=DAGS4kgtatQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton])
2. ☕ **SQL Analytics Case – Coffee Shop Sales (Kaggle Dataset)**: ([https://www.canva.com/design/DAG8MYKEbyo/39Z_mJEHZGZjGXdbraEN7w/edit?utm_content=DAG8MYKEbyo&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton])

Berikut susunan README yang profesional, siap dipakai untuk GitHub atau portfolio.

---

# 📊 PROJECT 1

# Coffee Shop Sales Analysis (Custom Dataset)

## 📌 Project Overview

Project ini merupakan analisis penjualan coffee shop menggunakan dataset simulasi yang dibuat untuk memahami pola pembelian pelanggan, preferensi produk, topping favorit, metode pembayaran, serta performa tiap cabang toko.

## 🎯 Tujuan Analisis

* Menganalisis pola penjualan kopi di berbagai lokasi
* Mengidentifikasi produk dan topping favorit berdasarkan gender
* Mengevaluasi metode pembayaran terpopuler
* Menghitung total revenue dan revenue per store

---

## 🗂 Dataset Information

**Nama Tabel:** `coffeesales`
**Jumlah Kolom:** 16
**Jumlah Baris:** 50
**Jumlah Transaksi:** 46
**Jumlah Pembeli:** 40
**Periode Data:** 01-10-2024 s/d 12-10-2024

### Kolom Penting

* `CustomerID`
* `PaymentDate`
* `InvoiceNo`
* `CashierName`
* `UnitPrice`
* `Quantity`
* `TotalPrice`
* `ToppingPrice`
* `GrandTotal`
* `ProductName`
* `CoffeeTopping`
* `StoreLocation`
* `Gender`
* `PaymentMethod`

---

## 🛠 Tools Used

* PostgreSQL

---

## 📊 Key Findings

### ☕ Produk Terpopuler

* Cappuccino Coffee → 22 unit terjual
* Produk paling jarang dibeli → Cheese Bread (1 unit)

### 🧁 Topping Analysis

* Topping terpopuler → Whipped Cream (10 kali)
* 18 transaksi tanpa topping

### 💳 Metode Pembayaran

* Cash paling sering digunakan
* E-wallet juga cukup dominan

### 👩‍🦰 Analisis Gender

* 28 pembeli perempuan
* Perempuan paling banyak membeli Cappuccino
* Laki-laki cenderung tidak menggunakan topping
* Perempuan banyak memilih Whipped Cream

---

## 💰 Revenue Analysis

### Total Revenue

Rp 3.142.000

### Revenue per Store

1. Coffee Shop SCBD → 1.151.000
2. Coffee Shop Bandung → 1.040.000
3. Coffee Shop Beji → 951.000

---

## 📌 Insight Bisnis

* Minuman klasik seperti Americano & Cappuccino mendominasi
* Mayoritas transaksi 1–3 item
* Perlu optimasi promosi digital payment
* Segmentasi marketing berdasarkan gender berpotensi meningkatkan penjualan

---

## 🚀 Recommendations

* Promosikan menu best seller
* Tambahkan variasi topping musiman
* Optimalkan promo e-wallet
* Buat paket bundling untuk meningkatkan quantity per transaksi
* Eksperimen produk untuk segmen pria

---

# ☕ PROJECT 2

# SQL Analytics Case – Coffee Shop Sales

Dataset menggunakan Coffee Shop Sales dari Kaggle.

## 📌 Project Overview

Project ini merupakan studi kasus SQL Analytics untuk menganalisis performa penjualan coffee shop selama periode 6 bulan menggunakan fundamental SQL, agregasi, grouping, dan insight generation.

---

## 🎯 Objective

* Menggunakan fundamental SQL (SELECT, WHERE, ORDER BY)
* Menggunakan agregasi (SUM, COUNT, AVG)
* GROUP BY & HAVING
* Exploratory Data Analysis (EDA)
* Membuat insight bisnis sederhana

---

## 📂 Dataset Source

Coffee Shop Sales Dataset – Kaggle

---

## 🛠 Tools

* PostgreSQL
* DBeaver

---

## 🧪 Data Understanding

Langkah awal:

* Menghitung total baris data
* Cek nilai NULL
* Validasi rentang harga & quantity

---

## 📊 Analysis Performed

### 1️⃣ Produk dengan Penjualan Terbanyak

Menggunakan `SUM(transaction_qty)` dan `GROUP BY product_category`

### 2️⃣ Total Pendapatan Harian

Menggunakan:

* `SUM(unit_price * transaction_qty)`
* `GROUP BY transaction_date`

### 3️⃣ Kategori dengan Pendapatan Tertinggi

### 4️⃣ Rata-rata Transaksi per Hari

### 5️⃣ Pola Jam Penjualan Tertinggi

### 6️⃣ Tren Penjualan per Hari (Senin–Minggu)

---

## 🔎 Advanced Query (GROUP BY & HAVING)

* Menampilkan hari dengan transaksi > 5
* Analisis produk dengan quantity tertentu
* Ranking produk berdasarkan revenue

---

## 📌 Key Insights

* Hari dengan transaksi tertinggi: Senin
* Tidak terdapat NULL pada kolom price & quantity
* Bulan ke-6 memiliki total transaksi dan rata-rata transaksi tertinggi
* Pola jam tertentu menunjukkan peak hour penjualan

---

## 💡 Business Insight

* Perlu strategi promosi pada hari dengan performa rendah
* Optimasi jam operasional saat peak hour
* Fokus pada kategori produk dengan revenue tertinggi

---

# 👩‍💻 Author

**Salsabila Putri Halimi**
Data Science Student – Universitas Terbuka Bogor
SQL | PostgreSQL | Data Analysis | Business Insight

---
