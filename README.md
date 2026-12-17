# Modul Praktikum 11 - Pemodelan Graf & Algoritma Traversal (BFS & DFS)

- **Nama:** [Ginzia rina hobang]
- **NIM:** [250403010002]
- **Kelas:** [B]

## Screenshot Hasil Eksekusi Program & Unittest

### Hasil Eksekusi Program (`python praktikum_11.py`)
![Hasil Program](praktikum_py.png)

### Hasil Eksekusi Unittest (`python -m unittest test_praktikum_11.py`)
![alt text](tets_praktikum_11.py.png)


### Eksekusi Custom Queue
![Hasil Custom Queue](custom_queue.py.png)
## Pertanyaan Analisis 1
Pada graf tak berarah (`directed=False`), hasil cetakan Adjacency Matrix bersifat simetris terhadap diagonal utama (`matrix[u][v] == matrix[v][u]`) karena setiap sisi berlaku dua arah sehingga nilai bobotnya dicatat pada kedua koordinat simpul. Jika parameter `directed=True` diaktifkan, sifat simetri tersebut tidak lagi berlaku secara umum karena sisi bersifat satu arah (`u -> v`), sehingga `matrix[u][v]` dapat bernilai bobot sementara `matrix[v][u]` tetap `0` kecuali sisi arah sebaliknya juga ditambahkan.

## Pertanyaan Analisis 2
Pada implementasi `bfs()`, `visited.add(neighbor)` wajib dilakukan saat `neighbor` di-`enqueue` agar simpul yang sama tidak dimasukkan ke dalam antrean berulang kali oleh simpul lain yang sedang diperiksa sebelum `neighbor` sempat di-`dequeue`. Jika penandaan baru dilakukan saat `dequeue`, antrean bisa dipenuhi duplikat simpul pada graf bercabang atau bersiklus sehingga memboroskan memori dan waktu proses.

## Pertanyaan Analisis 3
Algoritma BFS menelusuri graf lapis demi lapis (*level by level*) menggunakan antrean FIFO, sehingga semua simpul berjarak 1 *hop* diperiksa sebelum jarak 2 *hop*, lalu 3 *hop*, dan seterusnya; oleh karena itu, jalur pertama yang mencapai simpul tujuan pada graf tak berbobot (*unweighted*) dijamin memiliki jumlah sisi paling sedikit. Sebaliknya, DFS menelusuri satu jalur sedalam mungkin hingga buntu sebelum melakukan *backtracking*, sehingga jalur pertama yang ditemukan bisa saja lebih panjang daripada jalur alternatif yang lebih pendek.