[README.md](https://github.com/user-attachments/files/36493413/README.md)
# Who's That Pokémon? — 100 Survival Mode (Smartphone Simulator)

**[Bahasa Indonesia](#bahasa-indonesia)** | **[English](#english)**

---

## Bahasa Indonesia

Aplikasi web kuis tebak siluet Pokémon **100-Question Survival Mode** yang dikemas dalam simulasi ponsel pintar (*smartphone simulator*). Mengambil 100 Pokémon secara acak dari seluruh **1.025 Pokédex Nasional** (Kanto hingga Paldea) dengan sistem **3 nyawa**, timer **5 detik**, dan gelar (*titles*) berbasis jumlah jawaban benar.

### ✨ Fitur Utama
- **100 Soal Acak dari Semua Region**: Mengambil 100 Pokémon unik secara acak dari 9 region utama (**Kanto, Johto, Hoenn, Sinnoh, Unova, Kalos, Alola, Galar, dan Paldea**) langsung melalui **PokéAPI** (dengan *fallback* offline bawaan).
- **Sistem 3 Nyawa (`❤️❤️❤️`)**: Permainan terus berlanjut selama Anda masih memiliki nyawa dan langsung berakhir (*Game Over*) begitu mencapai **3 kali salah** atau kehabisan waktu.
- **Efek Siluet *"Who's That Pokémon?"***: Sprite resmi Pokémon ditampilkan sebagai siluet hitam, lalu terbuka berwarna lengkap dengan nomor Pokédex dan nama region saat jawaban dipilih atau waktu habis.
- **Timer 5 Detik & Lanjut Otomatis**: Setiap soal memiliki hitung mundur `5.0s` yang otomatis berpindah ke soal berikutnya setelah umpan balik muncul.
- **Simulasi Ponsel & Efek Suara Sintetis**: Dilengkapi *Home Screen*, *Splash Screen*, *Dynamic Island*, indikator skor tertinggi, tombol *Home*, *Restart*, serta efek suara berbasis Web Audio API (tanpa file audio eksternal).

### 🏆 Sistem Gelar (*Survival Titles*)
Gelar dihitung murni berdasarkan **jumlah jawaban benar** (0–100):
| Skor Benar | Gelar |
| :---: | :--- |
| `0 – 4` | 🧢 Rookie Trainer |
| `5 – 14` | 🦋 Bug Catcher |
| `15 – 29` | ⚡ Ace Trainer |
| `30 – 49` | 🎖️ Gym Leader |
| `50 – 69` | 🔥 Elite Four |
| `70 – 89` | 🏆 Pokémon Champion |
| `90 – 99` | 🌟 Pokédex Master |
| `100` | 👑 Grand Professor |

### 🚀 Cara Menjalankan & Publikasi ke GitHub Pages
1. Simpan kode sebagai `index.html` (atau `pokemon_survival_100.html`).
2. Unggah bersama berkas README ini ke repositori GitHub Anda.
3. Untuk menayangkannya secara online, buka **Settings > Pages**, pilih *branch* `main` dan folder `/ (root)`, lalu klik **Save**.

---

## English

**Who's That Pokémon? — 100 Survival Mode** is an interactive silhouette guessing game presented inside a smartphone simulator. It draws 100 random Pokémon from the entire **1,025 National Pokédex** (Kanto through Paldea) with a **3-life survival system**, a **5-second countdown timer**, and titles earned strictly by your total correct answers.

### ✨ Key Features
- **100 Random Pokémon Across All Regions**: Pulls 100 unique Pokémon from all 9 regions (**Kanto, Johto, Hoenn, Sinnoh, Unova, Kalos, Alola, Galar, and Paldea**) via **PokéAPI** (with a built-in offline fallback list).
- **3-Life Survival System (`❤️❤️❤️`)**: Keep going until you make **3 mistakes** (wrong answer or timeout), which triggers Game Over.
- **"Who's That Pokémon?" Silhouette Reveal**: Official artwork starts as a black silhouette and reveals in full color along with its Pokédex number and region.
- **5-Second Timer & Auto-Advance**: Each question runs a `5.0s` timer and automatically moves to the next Pokémon after displaying feedback.
- **Smartphone Simulator & Synthesized Audio**: Includes a *Home Screen*, *Splash Screen*, *Dynamic Island*, best-score widget, *Home*/*Restart*/*Sound* controls, and Web Audio API sound effects (no external audio files needed).

### 🏆 Survival Titles
Titles are awarded based on your exact **correct answer count** (0–100):
| Correct Answers | Title |
| :---: | :--- |
| `0 – 4` | 🧢 Rookie Trainer |
| `5 – 14` | 🦋 Bug Catcher |
| `15 – 29` | ⚡ Ace Trainer |
| `30 – 49` | 🎖️ Gym Leader |
| `50 – 69` | 🔥 Elite Four |
| `70 – 89` | 🏆 Pokémon Champion |
| `90 – 99` | 🌟 Pokédex Master |
| `100` | 👑 Grand Professor |

### 🚀 How to Run & Publish on GitHub Pages
1. Save the app file as `index.html` (or `pokemon_survival_100.html`).
2. Upload it along with this README to your GitHub repository.
3. To host it live, go to **Settings > Pages**, select the `main` branch and `/ (root)` folder, and click **Save**.
