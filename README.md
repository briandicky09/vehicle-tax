<div align="center">

<h3>Vehicle Tax Calculator — Kalkulator Pajak Kendaraan Dual-Implementation (Java Swing &amp; C++ Qt)</h3>

[![Java](https://img.shields.io/badge/Java-Swing_NetBeans-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org)
[![C++](https://img.shields.io/badge/C%2B%2B-Qt_Widgets-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org)
[![Qt](https://img.shields.io/badge/Qt-Creator-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://www.qt.io)
[![License](https://img.shields.io/badge/License-MIT-2563EB?style=for-the-badge)](LICENSE)

<p>
  <a href="#fitur-utama">Fitur Utama</a> •
  <a href="#alur-perhitungan">Alur Perhitungan</a> •
  <a href="#tech-stack--struktur">Tech Stack</a> •
  <a href="#cara-menjalankan">Cara Menjalankan</a>
</p>

</div>

---

## Tentang Vehicle Tax Calculator

**Vehicle Tax Calculator** adalah sistem desktop perhitungan pajak kendaraan bermotor (**PKB &amp; SWDKLLJ**) yang diimplementasikan ganda menggunakan prinsip Pemrograman Berorientasi Objek (OOP) dalam **Java (NetBeans Swing)** dan **C++ (Qt Creator / Qt Widgets)**.  
Kedua versi menerima input data pemilik dan kendaraan, menghitung total kewajiban pajak, serta mengelola riwayat transaksi—dengan versi C++ Qt menambahkan penyimpanan file (`riwayat.txt`), pencarian, penyuntingan, dan format Rupiah.

---

## Fitur Utama

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Implementasi Java Swing (<code>netbeans/</code>)</h3>
      <ul>
        <li><b>Pemodelan OOP Terpisah</b>: Class terstruktur untuk <code>Kendaraan</code>, <code>Pemilik</code>, <code>Pajak</code>, dan <code>TransaksiPajak</code>.</li>
        <li><b>Antarmuka Desktop GUI</b>: Form interaktif menggunakan NetBeans Matisse (<code>FormUtama</code>, <code>DashboardForm</code>, <code>HasilForm</code>, <code>RiwayatForm</code>).</li>
        <li><b>Perhitungan Otomatis</b>: Kalkulasi PKB (1,5% dari NJKB) ditambah tarif tetap SWDKLLJ sesuai jenis kendaraan serta riwayat transaksi dalam sesi.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Implementasi C++ Qt Widgets (<code>qt/</code>)</h3>
      <ul>
        <li><b>Seluruh Fitur Kalkulasi</b>: Struct <code>Datakendaraan</code> dan modul <code>Hitungpajak</code>, <code>hasil</code>, <code>Riwayat</code>, serta <code>Detail</code>.</li>
        <li><b>Persistensi File (<code>riwayat.txt</code>)</b>: Simpan riwayat transaksi secara permanen ke file lokal melalui modul <code>Save</code>.</li>
        <li><b>Pencarian &amp; CRUD Riwayat</b>: Cari transaksi tersimpan, lihat detail, ubah/hapus entri riwayat, serta pemformatan mata uang Rupiah.</li>
      </ul>
    </td>
  </tr>
</table>

---

## Alur Perhitungan

```mermaid
flowchart LR
    A["Input Data Pemilik &amp; Kendaraan\nJenis + NJKB"] --> B["Hitung PKB\n1.5% x NJKB"]
    A --> C["Tentukan SWDKLLJ\nMotor Rp35k · Mobil Rp143k · Truk Rp163k"]
    B --> D["Total Pajak = PKB + SWDKLLJ"]
    C --> D
    D --> E["Tampilkan Hasil &amp; Simpan Riwayat\nSesi Java / File riwayat.txt Qt"]
```

---

## Tech Stack &amp; Struktur

| Komponen | Spesifikasi |
| :--- | :--- |
| **Versi Java** | Java (Apache NetBeans + Swing GUI + Apache Ant `build.xml`) |
| **Versi C++** | C++ + Qt Widgets (Qt Creator; file sumber di `qt/` berakhiran `.txt`) |
| **Aturan Pajak** | **PKB** `1.5%` NJKB + **SWDKLLJ** (`Motor: Rp 35.000`, `Mobil: Rp 143.000`, `Truk: Rp 163.000`) |

<details>
<summary><b>Struktur Direktori <code>netbeans/</code> &amp; <code>qt/</code></b></summary>

```text
vehicle-tax/
├── netbeans/
│   ├── src/pajakkendaraan/      # PajakKendaraan (main), FormUtama, Kendaraan, Pemilik, Pajak, TransaksiPajak
│   ├── src/Form/                # DashboardForm, HasilForm, RiwayatForm
│   ├── build.xml & manifest.mf
├── qt/                          # main, mainwindow, Datakendaraan, Hitungpajak, hasil, Riwayat, Detail, Save (.h/.cpp tersimpan sebagai .txt)
└── LICENSE                      # MIT License
```

</details>

---

## Cara Menjalankan

### 1. Versi Java (NetBeans / Apache Ant)
```powershell
git clone https://github.com/briandicky09/vehicle-tax.git
cd vehicle-tax/netbeans
ant run
# atau buka folder netbeans/ lewat Apache NetBeans lalu Run (main: pajakkendaraan.PajakKendaraan)
```

### 2. Versi C++ (Qt Creator)
1. Masuk ke folder `qt/` dan ubah ekstensi `.h.txt` / `.cpp.txt` kembali menjadi `.h` / `.cpp`.
2. Buat atau buka project Qt Widgets di Qt Creator dengan file-file tersebut, lalu build &amp; run.

<div align="center">
  <br />
  <sub>Built with Java Swing &amp; C++ Qt Widgets — Vehicle Tax Calculator (OOP)</sub>
</div>
