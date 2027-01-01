# Chess Athlon AI Benchmark

> **Status:** Preliminary baseline  
> **Games completed:** 20  
> **Reported move-time limit:** 150 ms per move  
> **Purpose:** Record an early comparison and establish a baseline for future testing.

## 1. Summary

This experiment compared the Chess Athlon custom engine with Stockfish 19 ASM.js under a reported 150 ms per-move limit.

The result was:

| Result | Games |
|---|---:|
| Chess Athlon wins | 2 |
| Draws | 2 |
| Stockfish 19 wins | 16 |
| **Total** | **20** |

Using the conventional scoring system (win = 1 point, draw = 0.5 points, loss = 0 points):

| Engine | Points | Score |
|---|---:|---:|
| Chess Athlon | 3/20 | 15% |
| Stockfish 19 | 17/20 | 85% |

These are match points from this 20-game sample. They are **not Elo ratings** and should not be interpreted as a measured rating difference.

## 2. Recorded configuration

| Parameter | Chess Athlon | Stockfish 19 |
|---|---|---|
| Engine | Chess Athlon AI | Stockfish 19 ASM.js |
| Search setting | Depth 6 | Skill Level 5 |
| Reported move-time limit | 150 ms | 150 ms |
| Fixed search depth | 6 plies | Not fixed by the recorded setting |

Stockfish was configured with the UCI option:

`setoption name Skill Level value 5`

**Important comparison limitation:** Stockfish Skill Level 5 is not equivalent to a fixed depth of 5. The engines therefore did not use equivalent search settings. A shared time limit alone does not make this a fully controlled strength test: hardware, runtime overhead, time enforcement, engine options, and search behavior can also affect the result.

## 3. Observations

The original test notes report that:

- Chess Athlon won games with both White and Black.
- Stockfish scored substantially more points across the 20 games.
- King safety and tactical awareness were identified as areas for further investigation.
- Endgame play and search efficiency were identified as additional areas to examine.

These are preliminary observations, not conclusions from a detailed game-by-game statistical analysis. The available record does not include PGN files, individual game results by color, hardware details, exact engine builds, or measured move-time logs.

## 4. Interpretation

In this sample, Stockfish 19 scored 17 points while Chess Athlon scored 3 points.

The result suggests that the tested Chess Athlon configuration has substantial room for improvement against the tested Stockfish configuration. However, because the search settings were not equivalent and the sample contains only 20 games, this result should not be used to estimate either engine's general playing strength or an Elo rating.

The 150 ms limit also makes implementation efficiency relevant. Future comparisons should verify that both engines receive the same practical time budget and that timing is measured consistently.

## 5. Recommended next benchmark

To make the next test more reproducible:

1. **Preserve this result as the baseline.** Do not overwrite the original 20-game result when adding new experiments.
2. **Use a larger sample.** Run at least 50 games, preferably 100 or more if practical.
3. **Balance colors.** Each engine should play White and Black equally often. Randomize or alternate the starting color and record the result of every game.
4. **Record the games.** Save every game as PGN, including engine names, settings, date, and result.
5. **Record the environment.** Document device/CPU, operating system, browser or JavaScript runtime, and exact engine versions/builds.
6. **Measure time.** Record actual time spent per move, not only the configured limit. State clearly whether 150 ms is a hard cap, a target, or an average.
7. **Document all engine settings.** Include search depth, skill settings, hash size, opening-book use, and any other relevant options. Do not describe unlike settings as equivalent.
8. **Analyze failures.** Review decisive games and classify errors where possible: missed tactics, king safety, material evaluation, move ordering, and endgame play.
9. **Repeat under controlled conditions.** Keep hardware and runtime consistent, and change one major variable at a time when comparing engine revisions.

## 6. Data still needed

The following information was not included in the original benchmark record and should be added when available:

- PGN files for all 20 games.
- Win/draw/loss breakdown by color.
- Exact Chess Athlon build or commit tested.
- Exact Stockfish 19 ASM.js build and configuration.
- Device, CPU, operating system, and runtime.
- Actual per-move timing data and timing method.
- Opening selection method and whether opening positions were repeated.

Until these details are available, the benchmark should remain labeled **preliminary**.

---

## Ringkasan Bahasa Indonesia

### 1. Hasil pengujian

Pengujian awal membandingkan mesin catur Chess Athlon dengan Stockfish 19 ASM.js menggunakan batas waktu berpikir yang dilaporkan sebesar 150 ms per langkah.

| Hasil | Jumlah |
|---|---:|
| Chess Athlon menang | 2 |
| Remis | 2 |
| Stockfish 19 menang | 16 |
| **Total** | **20** |

Dengan sistem skor standar (menang = 1, remis = 0,5, kalah = 0):

| Mesin | Poin | Persentase skor |
|---|---:|---:|
| Chess Athlon | 3/20 | 15% |
| Stockfish 19 | 17/20 | 85% |

Persentase tersebut merupakan hasil pertandingan dari sampel 20 game, **bukan rating Elo**.

### 2. Konfigurasi yang tercatat

| Parameter | Chess Athlon | Stockfish 19 |
|---|---|---|
| Mesin | Chess Athlon AI | Stockfish 19 ASM.js |
| Pengaturan pencarian | Depth 6 | Skill Level 5 |
| Batas waktu yang dilaporkan | 150 ms | 150 ms |
| Kedalaman tetap | 6 ply | Tidak ditetapkan oleh pengaturan tersebut |

Stockfish menggunakan opsi UCI:

`setoption name Skill Level value 5`

**Catatan penting:** Skill Level 5 pada Stockfish tidak sama dengan Depth 5. Karena konfigurasi pencarian kedua mesin berbeda, pengujian ini belum merupakan perbandingan kekuatan yang sepenuhnya terkontrol. Batas waktu yang sama saja belum cukup; perangkat, runtime, pengaturan mesin, dan cara pembatasan waktu juga dapat memengaruhi hasil.

### 3. Pengamatan awal

Catatan pengujian menyebutkan bahwa:

- Chess Athlon berhasil menang saat menggunakan bidak putih maupun hitam.
- Stockfish memperoleh poin jauh lebih banyak dalam 20 game.
- Keamanan raja dan kesadaran taktis perlu diteliti lebih lanjut.
- Permainan akhir dan efisiensi pencarian juga perlu dievaluasi.

Pengamatan ini masih bersifat awal. Data yang tersedia belum mencakup PGN setiap pertandingan, rincian hasil berdasarkan warna, spesifikasi perangkat, versi pasti mesin, atau log waktu berpikir aktual.

### 4. Kesimpulan

Dalam sampel ini, Stockfish memperoleh 17 poin, sedangkan Chess Athlon memperoleh 3 poin.

Hasil tersebut menunjukkan bahwa konfigurasi Chess Athlon yang diuji masih memiliki ruang peningkatan yang besar terhadap konfigurasi Stockfish yang digunakan. Namun, hasil ini tidak dapat dijadikan estimasi Elo atau ukuran definitif kekuatan kedua mesin karena konfigurasi pencariannya berbeda dan jumlah pertandingan masih terbatas.

### 5. Rekomendasi pengujian berikutnya

1. Pertahankan hasil 20 game ini sebagai baseline.
2. Tingkatkan jumlah pengujian menjadi minimal 50 game, idealnya 100 atau lebih.
3. Seimbangkan penggunaan bidak putih dan hitam.
4. Simpan seluruh pertandingan dalam format PGN.
5. Catat perangkat, CPU, sistem operasi, runtime, dan versi mesin.
6. Catat waktu aktual setiap langkah dan jelaskan metode pengukurannya.
7. Dokumentasikan seluruh pengaturan mesin secara lengkap.
8. Analisis kekalahan berdasarkan kesalahan taktis, keamanan raja, evaluasi material, move ordering, dan endgame.
9. Ulangi pengujian dalam kondisi yang konsisten dan ubah satu variabel utama setiap kali menguji revisi mesin.

### 6. Data yang masih diperlukan

- PGN dari seluruh 20 pertandingan.
- Rincian menang, remis, dan kalah berdasarkan warna.
- Versi atau commit Chess Athlon yang diuji.
- Build dan konfigurasi Stockfish 19 ASM.js.
- Perangkat, CPU, sistem operasi, dan runtime.
- Catatan waktu aktual setiap langkah.
- Metode pemilihan opening dan informasi apakah posisi pembukaan diulang.

Sampai data tersebut tersedia, benchmark ini tetap berstatus **pengujian awal**.
