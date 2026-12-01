# PROFIL PERUSAHAAN & SKENARIO PRAKTIKUM AUDITING
## PT. ABC (Industri Manufaktur Mebel & Furnitur)

---

### 1. Gambaran Umum Perusahaan
* **Nama Entitas:** PT. ABC
* **Bidang Usaha:** Manufaktur Mebel (Sofa Rangka Kayu & Furnitur Berlapis Kain)
* **Produk Utama:** Sofa Minimalis, Sofa L-Shape, dan *Armchair* Eksekutif
* **Tujuan Dokumen:** Studi kasus praktikum Mata Kuliah **Auditing** (fokus pada siklus persediaan & pergudangan, siklus produksi, pengujian pengendalian internal, serta pengujian substantif saldo persediaan).

---

### 2. Struktur Bahan & Komposisi Produksi
1. **Bahan Baku Utama (*Direct Materials*):**
   * **Kayu Solid & Olahan:** Kayu Jati, Kayu Mahoni, dan *Plywood* struktural untuk konstruksi rangka utama sofa.
   * **Karakteristik Audit:** Mudah diidentifikasi per unit rangka (*Bill of Materials*), memiliki variabilitas kualitas (kadar air/cacat serat), dan rentan terhadap *scrap* (limbah potongan).
2. **Bahan Penolong (*Indirect / Supporting Materials*):**
   * **Fabrics & Pelapis:** Kain pelapis (*upholstery fabrics* seperti linen, beludru/velvet, kulit sintetis), busa (*high-density foam*), dakron, pegas/per, lem kayu, sekrup, dan pernis/finishing.
   * **Karakteristik Audit:** Penggunaan *fabrics* diukur dalam satuan meter lari/gulungan (*roll*), memiliki risiko penyusutan potongan (*cutting waste*), serta membutuhkan alokasi pembebanan *factory overhead* (FOH) yang akurat.

---

### 3. Departementalisasi Proses Produksi (3 Departemen Utama)
Proses konversi bahan baku dan bahan penolong menjadi barang jadi dibagi ke dalam **3 Departemen Produksi** berurutan:

1. **Departemen I: Pemotongan & Pembentukan Rangka (*Cutting & Framing Department*)**
   * **Aktivitas:** Menerima kayu dari Gudang Bahan Baku, melakukan pengukuran, pemotongan, penyerutan, serta perakitan dasar rangka kayu sofa.
   * **Dokumen Sumber:** *Material Requisition Form* (Bukti Permintaan Bahan Baku) & *Job Cost Sheet*.
   * **Titik Kritis Audit:** Otorisasi pengeluaran kayu dari gudang dan pencatatan sisa potongan kayu (*scrap*).
2. **Departemen II: Pelapisan Busa & Kain (*Upholstery & Fabric Assembly Department*)**
   * **Aktivitas:** Menerima rangka setengah jadi dari Departemen I dan mengambil bahan penolong *fabrics* serta busa; melakukan pemotongan pola kain, penjahitan sarung sofa, pemasangan pegas, busa, dan pelapisan kain.
   * **Dokumen Sumber:** *Time Ticket* (Kartu Jam Kerja Langsung), Laporan Pemakaian Bahan Penolong, dan *Move Ticket* (Kartu Perpindahan Antar-Departemen).
   * **Titik Kritis Audit:** Akurasi pembebanan jam tenaga kerja langsung (*direct labor*) dan kesesuaian pemakaian gulungan *fabrics* terhadap standar *Bill of Materials*.
3. **Departemen III: Penyelesaian Akhir & Inspeksi Mutu (*Finishing & Quality Control Department*)**
   * **Aktivitas:** Pemasangan kaki sofa, pengecatan/pernis bagian kayu ekspos, uji ketahanan rangka & jahitan kain, pembersihan akhir, serta pengemasan (*wrapping*) sebelum ditransfer ke Gudang Barang Jadi.
   * **Dokumen Sumber:** *Quality Inspection Report* dan *Finished Goods Transfer Note* (Bukti Penyerahan Barang Jadi).
   * **Titik Kritis Audit:** Pisah batas (*cutoff*) produksi akhir tahun—memastikan unit yang belum lolos QC tidak diakui sebagai Barang Jadi.

---

### 4. Pembagian Sistem Pergudangan (3 Zona Gudang Terpisah)
Untuk menjaga pemisahan fungsi (*segregation of duties*) dan ketertelusuran fisik persediaan, PT. ABC membagi fasilitas pergudangan menjadi **3 zona terpisah**:

| Zona Gudang | Fungsi & Isi Persediaan | Penanggung Jawab & Dokumen Kontrol | Fokus Prosedur Audit (Praktikum) |
| :--- | :--- | :--- | :--- |
| **1. Gudang Bahan Baku** (*Raw Materials Warehouse*) | Menyimpan stok kayu balok/papan serta rak gulungan *fabrics*, busa, dan bahan penolong lainnya. | Kepala Gudang Bahan Baku.<br>Dokumen: *Receiving Report*, Kartu Gudang (*Bin Card*), *Material Requisition*. | Observasi *stock opname* fisik, pengujian pisah batas pembelian (*receiving cutoff*), dan penilaian harga perolehan (*FIFO/Average*). |
| **2. Gudang / Area Bahan Dalam Proses** (*Work-in-Process / WIP Staging*) | Zona transit terukur di antara Departemen I, II, dan III untuk menyimpan rangka setengah jadi & sofa dalam tahap *upholstery*. | Supervisor Produksi & PPIC.<br>Dokumen: *Job Cost Sheet*, *Move Ticket*, Laporan Tingkat Penyelesaian (%). | Verifikasi tingkat penyelesaian fisik (% bahan baku, % tenaga kerja, % FOH) pada tanggal neraca (*valuation & allocation*). |
| **3. Gudang Barang Jadi** (*Finished Goods Warehouse*) | Menyimpan unit sofa siap jual yang telah lolos QC dan terkemas, terpisah berdasarkan kode SKU & pesanan pelanggan. | Kepala Gudang Barang Jadi.<br>Dokumen: *Finished Goods Transfer Note*, *Delivery Order / Surat Jalan*. | Pengujian eksistensi fisik, pisah batas pengiriman (*shipping cutoff*), dan identifikasi barang usang/rusak (*slow-moving / NRV test*). |

---

### 5. Arsitektur Simulasi Virtual Isometric 3D (Cetak Biru Praktikum)
Untuk keperluan visualisasi **Isometric 3D** interaktif pada praktikum auditing, tata letak pabrik PT. ABC dirancang sebagai **alur berurutan dari kiri-atas ke kanan-bawah** dengan penandaan titik pengendalian (*audit checkpoints*):

```text
[ZONA A: GUDANG BAHAN BAKU]
  ├─ Rak Kayu Solid & Plywood  ──(Material Requisition)──┐
  └─ Rak Gulungan Fabrics/Busa ──(Material Requisition)──┼──┐
                                                         ▼  │
                                 [DEPARTEMEN I: CUTTING & FRAMING]
                                    │ (Rangka Kayu Setengah Jadi)
                                    ▼
                                 [ZONA B: GUDANG / TRANSIT WIP] ◄──(Cek % Penyelesaian)
                                    │ (Move Ticket)         │
                                    ▼                       │
                                 [DEPARTEMEN II: UPHOLSTERY & FABRICS] ◄─(Fabrics Masuk)
                                    │ (Sofa Terlapisi Kain)
                                    ▼
                                 [DEPARTEMEN III: FINISHING & QC]
                                    │ (Finished Goods Transfer Note)
                                    ▼
[ZONA C: GUDANG BARANG JADI] ◄──────┘
  └─ Rak Sofa Siap Kirim ──(Delivery Order / Shipping Cutoff)──► [LOADING DOCK]
```

#### Elemen Interaktif yang Dapat Dijalankan Mahasiswa dalam Simulasi Isometric 3D:
1. **Inspeksi Zona & Pemisahan Tugas (*Walkthrough*):** Mahasiswa mengklik setiap gedung/zona (3 Gudang + 3 Departemen) untuk memeriksa pemisahan otorisasi antara fungsi penyimpanan, produksi, dan pencatatan akuntansi.
2. **Simulasi *Cutoff* & *Stock Opname*:** Mahasiswa dapat memindahkan status unit sofa di batas akhir periode (31 Desember) untuk menguji apakah transaksi masuk ke periode yang tepat (*existence*, *completeness*, dan *cutoff*).
3. **Pelacakan *Job Cost Sheet* (*Vouching & Tracing*):** Mengikuti pergerakan satu *batch* produksi sofa dari pengambilan kayu dan *fabrics* hingga menjadi saldo persediaan Barang Jadi di neraca.