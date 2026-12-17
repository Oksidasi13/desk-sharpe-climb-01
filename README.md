# Desk Sharpe Climb — entry Oksidasi13

[![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/Oksidasi13/desk-sharpe-climb-01/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/Oksidasi13/desk-sharpe-climb-01/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

Repo ini adalah entry saya untuk bounty make.fun **Desk Sharpe Climb**
(`desk-sharpe-climb-20261217`, pot $250). Ini kompetisi desk/v1, jadi entry-nya
memang sengaja kecil: isinya hanya `DESK.json` yang menamai campaign
`sharpe-climb`, plus `LICENSE` dan README ini. Tidak ada kode strategi di sini,
dan memang tidak boleh ada file lain.

Alasannya sederhana: pekerjaan yang dinilai tidak tinggal di repo entry.
Perubahan strategi dikirim ke desk campaign-nya, diuji di sana melawan head
terbaru, dan poin datang dari perubahan yang dikreditkan ke akun saya selama
ronde berjalan. Repo ini cuma tiket masuknya — penanda bahwa akun saya ikut
ronde ini dan berhak atas tempat dari poin yang terkumpul.

`DESK.json` di root berisi persis:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

Badge di atas adalah badge live make.fun untuk bounty ini beserta rank dan
reward repo ini; ketiganya menaut ke halaman bounty-nya.

## Cara kerja desk dan poinnya

Campaign `sharpe-climb` memperbaiki satu strategi trading JavaScript bersama.
Setiap kiriman ke desk adalah satu perubahan (maksimal 8 file di `strategy/`
atau `docs/changes/`) yang dibangun di atas head terbaru. Desk mengujinya
secara berpasangan melawan head di 256 path pasar sintetis: perubahan
dikreditkan kalau Sharpe ratio-nya mengalahkan head melewati margin
(0,10 atau 5% dari Sharpe head, mana yang lebih besar) dengan cukup meyakinkan
secara statistik, tetap untung saat semua biaya digandakan, dan menjaga mean
gross exposure minimal 0,5.

Perubahan yang lolos menjadi head baru, jadi kiriman berikutnya harus
mengalahkan versi yang sudah lebih baik itu. Setiap kredit memberi poin sesuai
kelas gain-nya yang sudah di-shrink (1, 2, 3, 5, atau 8 poin), dan total poin
selama ronde inilah yang menentukan peringkat entry ini — bukan isi repo ini.
Entry tanpa poin tidak dapat tempat, jadi nilai repo ini sepenuhnya bergantung
pada kerja di desk.
