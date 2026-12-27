Chess Athlon

Play. Analyze. Improve.

Chess Athlon is an independent chess project featuring AI opponents, chess gameplay, and PGN analysis in a lightweight application.

Features

- Play chess against AI opponents.
- Adjustable AI difficulty.
- Import and analyze PGN games.
- Visualize moves on the chessboard.
- Use arrows and circles to annotate positions.
- Lightweight application.
- Designed for offline use.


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

Version: 1.0
Status: Initial release

Chess Athlon is an independently developed project. Its AI difficulty settings are internal levels and are not officially calibrated Elo ratings.

How Chess Athlon AI Works

Chess Athlon uses a custom-built chess engine written in JavaScript. Its decision-making system combines several classical chess programming techniques:

- Minimax Algorithm: Searches possible moves and opponent responses to find favorable positions.
- Alpha-Beta Pruning: Reduces unnecessary branches during the search process.
- Position Evaluation: Evaluates positions using material values and Piece-Square Tables (PST).
- Move Ordering: Prioritizes promising captures and pawn promotions during search.
- Opening Book: Includes a collection of predefined opening sequences.
- Legal Move Generation: Handles chess rules, including castling, en passant, and pawn promotion.

Difficulty System

AI difficulty settings adjust the search depth:

Difficulty Range| Search Depth
400–1050| 1 ply
1100–1850| 2 ply
1900–2400| 3 ply

Note: Displayed ELO values are internal difficulty labels and are not officially calibrated chess ratings.

---

Cara Kerja AI Chess Athlon

Chess Athlon menggunakan mesin catur buatan sendiri yang ditulis menggunakan JavaScript. Sistem pengambilan keputusannya menggabungkan beberapa teknik pemrograman catur klasik:

- Algoritma Minimax: Menelusuri kemungkinan langkah dan respons lawan untuk mencari posisi yang menguntungkan.
- Alpha-Beta Pruning: Mengurangi cabang pencarian yang tidak diperlukan.
- Evaluasi Posisi: Menilai posisi berdasarkan nilai material dan Piece-Square Tables (PST).
- Move Ordering: Memprioritaskan langkah pemukulan dan promosi pion yang menjanjikan.
- Opening Book: Menggunakan kumpulan variasi pembukaan yang telah ditentukan.
- Legal Move Generation: Memproses aturan catur seperti rokade, en passant, dan promosi pion.

Sistem Kesulitan

Tingkat kesulitan AI menyesuaikan kedalaman pencarian:

Rentang Kesulitan| Kedalaman
400–1050| 1 ply
1100–1850| 2 ply
1900–2400| 3 ply

Catatan: Angka ELO yang ditampilkan merupakan label kesulitan internal, bukan rating catur resmi yang telah dikalibrasi.

Feedback

Found a bug or have a suggestion? Please open an issue in this repository.

Credits

Developed by athlonnn.

---

Play. Analyze. Improve.
