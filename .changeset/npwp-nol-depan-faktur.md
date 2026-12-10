---
"@coretax-xml/cli": patch
---

Nol depan nomor identitas yang dibuang Excel: faktur keluaran (template Excel DJP dan CSV) kini juga melengkapi NPWP penjual/pembeli menjadi 16 digit dan ID TKU menjadi 22 digit (pembeli non-TIN: "0" menjadi "000000"), seperti retur dan bupot. Setiap nilai yang dilengkapi di faktur, retur, dan bupot dilaporkan sebagai peringatan `ID_DILENGKAPI` (teks, JSON, HTML) dengan nomor disamarkan, karena salah ketik yang kurang digit juga ikut dilengkapi.

CSV: nomor baris di pesan error kini tetap sesuai file walaupun ada sel berkutip yang berisi baris baru (sebelumnya baris setelahnya bergeser).
