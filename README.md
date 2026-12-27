Chess Athlon

Play. Analyze. Improve.

Chess Athlon is an independent offline chess application featuring a custom-built chess engine, multiple game modes, and integrated PGN analysis tools.

Built with HTML5 and JavaScript, Chess Athlon aims to deliver a lightweight yet feature-rich chess experience for beginners and experienced players, including users on low-end Android devices.

Features

- Play vs AI — Challenge custom-built AI opponents with adjustable difficulty.
- Local Multiplayer — Play with another person on the same device.
- AI vs AI — Watch two AI opponents compete.
- Multiple Time Controls — Play Bullet, Blitz, and Rapid.
- Adjustable AI Difficulty — Choose internal difficulty levels from 400 to 2400.
- Game Analysis — Import PGN games and explore positions.
- Top 3 Suggested Moves — Examine the engine's suggested candidate moves.
- Board Visualization — Follow moves directly on the chessboard.
- Manual Annotations — Draw arrows and circles to highlight important positions.
- Local ELO System — Track progression and game statistics locally.
- PGN Import & Export — Import and save chess games.
- Offline Support — Play without requiring an internet connection.
- Lightweight Design — Designed with low-end devices in mind.

Screenshots

Lobby

![Chess Athlon Lobby](screenshots/Lobby.jpg)

Play Menu

![Chess Athlon Play Menu](screenshots/Play%20menu.jpg)

Gameplay

![Chess Athlon Gameplay](screenshots/Gameplay.jpg)

Gameplay — Manual Arrows

![Chess Athlon Manual Arrows](screenshots/Gameplay%20manual%20arrow.jpg)

Game Analysis

![Chess Athlon Analysis](screenshots/Analysis.jpg)

Statistics

![Chess Athlon Statistics](screenshots/ELO%20Stats.jpg)

Download

Get the latest version from the "Releases" (../../releases) page.

Project Status

- Version: 1.2.0
- Release: Stable
- Platform: Android
- Technology: HTML5 / JavaScript
- Connectivity: Offline

Chess Athlon is an independently developed project.

Development is currently taking a temporary pause following the 1.2.0 release. Bug reports, feedback, and community testing are still welcome.

Rating Disclaimer: Displayed ELO values are internal difficulty labels and local progression indicators. They are not officially calibrated FIDE or online chess ratings.

---

How Chess Athlon AI Works

Chess Athlon uses a custom-built chess engine written in JavaScript. Its search architecture combines several classical chess programming techniques and optimization methods.

Search Architecture

1. Negamax Search

The engine uses Negamax, a variation of the Minimax algorithm that simplifies evaluation from the perspective of the current player.

2. Alpha-Beta Pruning

Reduces unnecessary search branches by eliminating positions that cannot improve the current decision.

3. Quiescence Search

Extends the search beyond the normal depth limit to evaluate tactically unstable positions.

The implementation searches captures and promotions in quiet positions, while searching legal evasions when the side to move is in check.

4. Iterative Deepening

Searches progressively deeper levels, retaining the best completed result within the available time budget.

5. Principal Variation Search (PVS)

Uses narrow-window searches for subsequent moves and performs a wider re-search when necessary.

6. Late Move Reductions (LMR)

Reduces search depth for selected late-ordered quiet moves to improve search efficiency.

Search Optimization

Zobrist Hashing

Generates position hashes based on board pieces, side to move, castling rights, and en passant state.

Transposition Table

Stores previously evaluated positions to avoid repeating search work. The implementation supports up to 60,000 entries.

Move Ordering

Prioritizes promising moves to improve alpha-beta search efficiency. The engine uses:

- Transposition Table moves
- Captures
- Promotions
- Killer Moves
- History Heuristic

Killer Move Heuristic

Remembers quiet moves that previously caused beta cutoffs at particular search depths.

History Heuristic

Uses accumulated move scores to help prioritize quiet moves that have performed well during previous searches.

Position Evaluation

The evaluation function combines:

- Material values
- Piece-Square Tables (PST)

These values help the engine assess the relative value of board positions.

Opening Book

Chess Athlon includes predefined opening sequences to recognize and select moves from supported opening variations.

Difficulty and Time Controls

AI difficulty influences its search depth, time budget, and playing behavior.

Timed game modes also adjust the AI's search configuration:

- Bullet
- Blitz
- Rapid

The engine uses iterative deepening within its allocated thinking time.

Important: These are internal engine settings, not verified playing-strength ratings.

---

Cara Kerja AI Chess Athlon

Chess Athlon menggunakan mesin catur buatan sendiri yang ditulis menggunakan JavaScript. Arsitektur pencariannya menggabungkan berbagai teknik pemrograman catur klasik dan metode optimasi.

Arsitektur Pencarian

1. Negamax Search

Mesin menggunakan Negamax, variasi dari algoritma Minimax yang menyederhanakan evaluasi berdasarkan perspektif pemain yang sedang mendapat giliran.

2. Alpha-Beta Pruning

Mengurangi cabang pencarian yang tidak diperlukan dengan memangkas posisi yang tidak dapat memperbaiki keputusan saat ini.

3. Quiescence Search

Memperpanjang pencarian melewati batas kedalaman normal untuk mengevaluasi posisi yang masih tidak stabil secara taktis.

Implementasinya mencari langkah tangkapan dan promosi pada posisi yang tidak sedang skak, serta mencari langkah evasi legal ketika raja sedang berada dalam kondisi skak.

4. Iterative Deepening

Melakukan pencarian secara bertahap pada kedalaman yang semakin tinggi dan mempertahankan hasil pencarian terakhir yang selesai dalam batas waktu tersedia.

5. Principal Variation Search (PVS)

Menggunakan pencarian dengan jendela sempit untuk langkah-langkah berikutnya dan melakukan pencarian ulang dengan jendela lebih luas jika diperlukan.

6. Late Move Reductions (LMR)

Mengurangi kedalaman pencarian untuk langkah tenang tertentu yang berada di urutan belakang guna meningkatkan efisiensi pencarian.

Optimasi Pencarian

Zobrist Hashing

Menghasilkan hash posisi berdasarkan bidak di papan, giliran pemain, hak rokade, dan status en passant.

Transposition Table

Menyimpan posisi yang telah dievaluasi agar mesin tidak perlu mengulangi pekerjaan pencarian yang sama. Implementasi ini mendukung hingga 60.000 entri.

Move Ordering

Mengurutkan langkah berdasarkan prioritas untuk meningkatkan efisiensi Alpha-Beta Search.

Mesin menggunakan:

- Transposition Table Moves
- Captures
- Promotions
- Killer Moves
- History Heuristic

Killer Move Heuristic

Mengingat langkah tenang yang sebelumnya menyebabkan beta cutoff pada kedalaman pencarian tertentu.

History Heuristic

Menggunakan akumulasi skor langkah untuk membantu memprioritaskan langkah tenang yang sebelumnya menunjukkan hasil baik dalam pencarian.

Evaluasi Posisi

Fungsi evaluasi menggabungkan:

- Nilai material bidak
- Piece-Square Tables (PST)

Keduanya membantu mesin memperkirakan kualitas relatif suatu posisi.

Opening Book

Chess Athlon memiliki kumpulan variasi pembukaan yang telah ditentukan untuk mengenali dan memilih langkah dari variasi yang didukung.

Kesulitan dan Mode Waktu

Tingkat kesulitan AI memengaruhi kedalaman pencarian, anggaran waktu, dan perilaku permainan.

Mode permainan berbatas waktu juga menyesuaikan konfigurasi pencarian AI:

- Bullet
- Blitz
- Rapid

Mesin menggunakan Iterative Deepening dalam batas waktu berpikir yang dialokasikan.

Penting: Pengaturan tersebut merupakan konfigurasi internal mesin, bukan rating kekuatan bermain yang telah diverifikasi.

---

Feedback & Contributions

Found a bug, encountered unexpected behavior, or have an idea for improvement?

Please open an issue in this repository. Community testing and constructive feedback are welcome.

Credits

Developed by athlonnn.

An independent chess development project.

---

Chess Athlon — Play. Analyze. Improve.
