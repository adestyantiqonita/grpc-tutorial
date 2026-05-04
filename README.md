# Reflection

## 1. Unary vs Streaming RPC

- **Unary** → 1 request, 1 response  
  Cocok untuk operasi sederhana karena flow-nya jelas dan overhead kecil.

- **Server streaming** → 1 request, banyak response  
  Cocok untuk data besar karena bisa dikirim bertahap tanpa harus menunggu semua selesai.

- **Bidirectional streaming** → dua arah, real-time  
  Cocok untuk interaksi dinamis karena client dan server bisa saling kirim tanpa blocking.

Jadi, pemilihan tipe RPC bergantung pada kebutuhan komunikasi dan efisiensi data flow.

---

## 2. Security di gRPC Rust

- TLS → menjaga kerahasiaan data saat transit
- Authentication (JWT/OAuth) → memastikan identitas client
- Authorization → memastikan akses sesuai role

Hal ini penting karena gRPC sering digunakan antar service (internal), jadi tetap perlu pengamanan meskipun bukan public API.

---

## 3. Tantangan Bidirectional Streaming

- Koneksi stateful → lebih sulit dikelola
- Race condition → karena banyak pesan berjalan paralel
- Error handling → stream bisa gagal di tengah

Karena itu, perlu desain yang lebih hati-hati dibanding model request-response biasa.

---

## 4. ReceiverStream

**Kelebihan:**
- Mudah bridging antara channel dan gRPC
- Native async → cocok dengan ekosistem Tokio

**Kekurangan:**
- Buffer terbatas → bisa blocking
- Perlu tuning kapasitas

Trade-off ini muncul karena kita mengorbankan fleksibilitas demi kemudahan integrasi.

---

## 5. Struktur Kode

- Pisah service → mengurangi coupling
- Pisah trait & struct → lebih fleksibel untuk testing dan extend
- Shared helper → menghindari duplikasi

Dengan struktur ini, perubahan di satu service tidak berdampak besar ke service lain.

---

## 6. Payment Processing Lebih Kompleks

- Database → untuk persistensi dan konsistensi data
- Validasi → mencegah transaksi invalid
- Error handling → memberikan feedback yang jelas

Karena domain payment bersifat kritikal, maka validasi dan reliability jadi prioritas utama.

---

## 7. Dampak gRPC pada Arsitektur

- Strong contract (Protobuf) → mengurangi ambiguity
- Interoperable → bisa lintas bahasa
- Cocok untuk microservices → komunikasi jadi lebih terstruktur

Hal ini membuat sistem lebih scalable dan mudah dikembangkan oleh banyak tim.

---

## 8. HTTP/2 vs HTTP/1.1

**HTTP/2:**
- Multiplexing → mengurangi latency
- Compression → mengurangi bandwidth

**Kekurangan:**
- Lebih kompleks → debugging lebih sulit

Jadi, HTTP/2 unggul di performa, tapi butuh handling yang lebih matang.

---

## 9. REST vs gRPC Streaming

- REST → sederhana, mudah diadopsi
- gRPC → lebih efisien untuk real-time

Karena itu, REST cocok untuk CRUD biasa, sedangkan gRPC cocok untuk komunikasi intensif.

---

## 10. Protobuf vs JSON

**Protobuf:**
- Lebih cepat & ringan → karena binary
- Strong typing → mengurangi error runtime

**JSON:**
- Fleksibel & readable → mudah debugging

Trade-off-nya jelas: performa vs fleksibilitas.