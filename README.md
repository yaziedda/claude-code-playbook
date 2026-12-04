# Cara Pakai Claude Code yang Bener, Langsung dari Engineer yang Bikin

Kemarin gua abis nonton talk sekitar 28 menit dari Boris Cherny, engineer di Anthropic yang bikin Claude Code. Isi videonya enak banget diikutin karena dia sama sekali nggak jualan visi AI atau bahas teori model. Dari menit awal sampai habis isinya murni kebiasaan kerja dia sehari-hari bareng tim internal Anthropic (di sesi tanya jawab dia sempet nyebut kalau sekitar 80% orang teknikal di sana pakai Claude Code tiap hari).

Berhubung banyak trik kecil di talk itu yang jarang kebahas di dokumentasi resmi, gua tulis ulang catatannya di repo ini biar gampang dibaca ulang atau di-share ke temen kantor. Buat yang mau baca transkrip lengkapnya per timestamp, udah ada versi Bahasa Indonesia di [TRANSCRIPT_ID.md](./TRANSCRIPT_ID.md) dan versi Inggris aslinya di [TRANSCRIPT.md](./TRANSCRIPT.md). Rekaman video aslinya ada di [postingan X ini](https://x.com/jmnzdev/status/2127865665017295044) (atau bisa langsung download mirror MP4-nya di [GitHub Release v1-video](https://github.com/yaziedda/claude-code-playbook/releases/download/v1-video/jmnzdev-2127865665017295044.mp4)).

## Kenapa tampilannya cuma terminal kosong?

Kebanyakan AI coding generasi sebelumnya dibikin buat autocomplete, nebak satu atau beberapa baris kode waktu kita lagi ngetik. Claude Code emang nggak dibikin buat itu. Dari awal dia didesain sebagai agent yang ngerjain fitur utuh, nulis satu file penuh, benerin bug lintas file, sampai ngejalanin test sendiri.

Syarat install-nya cuma butuh Node.js. Karena hidupnya di terminal, kita nggak dipaksa pindah editor. Mau pakai VS Code, JetBrains, Xcode, Zed, atau bahkan anak-anak di Anthropic yang mati-matian nggak mau lepas dari Vim dan Emacs, semuanya tetep bisa jalan di workflow masing-masing. Jalan di lokal bisa, lewat remote SSH atau di dalem `tmux` juga aman.

Cuma gara-gara pas baru dibuka tampilannya beneran cuma kotak prompt kosong, banyak orang bingung mau ngetik apa duluan. Sebelum mulai ngapa-ngapain, Boris nyaranin beresin beberapa setelan dasar ini sekali aja di awal:

- Jalanin `/terminal-setup` biar tombol `Shift + Enter` bisa langsung bikin baris baru, jadi nggak perlu repot ngetik backslash (`\`) tiap mau pindah baris.
- Jalanin `/theme` buat ngatur light mode, dark mode, atau tema Daltonized kalau butuh warna yang ramah buta warna.
- Jalanin `/install-github-app` kalau mau pasang GitHub App resminya, jadi nanti bisa langsung mention `@claude` di kolom komentar GitHub Issue atau Pull Request.
- Rapihin daftar *allowed tools* buat perintah-perintah aman yang sering muncul, supaya nggak dikit-dikit ditodong konfirmasi approve terus.

Satu kebiasaan Boris yang jarang kepikiran orang adalah dia males ngetik prompt panjang pakai keyboard. Kalau pakai macOS, coba nyalain fitur Dictation di *System Settings > Accessibility > Dictation*. Tiap mau ngasih instruksi ke Claude, dia tinggal pencet tombol shortcut dikte dua kali terus ngomong langsung ke laptop kayak lagi ngejelasin task ke temen setim. Karena ngomong jauh lebih enteng daripada ngetik panjang lebar, konteks yang dikasih ke Claude otomatis jadi jauh lebih spesifik.

## Jangan langsung nyuruh ngoding, mulai dari tanya-jawab codebase

Kalau baru pertama kali pegang Claude Code, atau lagi ngenalin tool ini ke tim di kantor, jangan langsung lompat nyuruh ngedit kode. Saran nomor satu dari Boris justru pakai buat tanya-jawab seputar codebase dulu.

Di Anthropic sendiri, hari pertama onboarding engineer baru itu isinya install Claude Code lalu disuruh ngulik repo lewat tanya-jawab. Dulu sebelum ada kebiasaan ini, onboarding anak baru makan waktu sekitar 2 sampai 3 minggu karena harus bolak-balik nyolek engineer senior buat nanya alur kode dan cara pakai tool internal. Sekarang waktunya kepangkas tinggal 2 sampai 3 hari aja.

Enaknya lagi, fitur Q&A ini jalan tanpa proses indexing sama sekali. Kode kita nggak di-upload ke database remote mana pun, nggak dipakai Anthropic buat ngelatih model, semuanya tetep di mesin lokal. Begitu kelar install dan buka folder project, detik itu juga langsung siap ditanya-tanya tanpa nunggu loading indexing.

Jawaban yang keluar juga beda kelas sama hasil `Cmd + F` biasa. Kalau kita nanya gimana suatu class di-instantiate dan dipakai di project itu, Claude bakal nyusurin contoh pemakaian aslinya di berbagai file sampai jawabannya berasa kayak baca wiki internal.

Beberapa gaya pertanyaan yang sering dipakai Boris sehari-hari:

```text
How is this class instantiated and used?

Look through git history: why does this function have 15 arguments and why are they named this weird way?

What did I ship this week?
```

Pertanyaan kedua di atas relatable banget sih. Hampir di semua repo tua pasti ada satu fungsi aneh yang argumennya belasan biji dan penamaannya bikin kening berkerut. Tinggal suruh Claude bongkar Git history, dia bakal nyari sendiri commit mana yang nambahin argumen itu, siapa orangnya, gimana konteks zamannya, sampai nyambung ke issue mana aja. Dia juga bisa narik konteks dari GitHub Issues pakai web fetch. Lucunya kata Boris, di system prompt Claude Code sebenernya nggak ada instruksi khusus soal cara bongkar `git log`. Model dasarnya aja yang emang udah ngerti banget cara pakai Git.

Prompt yang terakhir (`What did I ship this week?`) itu rutinitas wajib Boris tiap hari Senin pagi sebelum weekly standup. Claude tinggal baca history Git sesuai username dia, bikin rangkuman rapi soal apa aja yang udah beres seminggu terakhir, terus tinggal di-copy-paste ke dokumen standup.

Lewat fase tanya-jawab ini kita juga pelan-pelan bakal dapet "feel" soal batas kemampuan modelnya. Bakal kerasa sendiri mana kerjaan yang sekali lempar prompt langsung beres, mana yang butuh dua-tiga kali revisi, dan mana yang emang harus dituntun pelan-pelan lewat mode interaktif.

## Minta plan dulu sebelum nulis kode (plus mantra tiga kata buat Git)

Sebenernya tool bawaan di dalem Claude Code itu dikit banget, cuma buat cari file, edit file, sama jalanin perintah bash. Sisanya murni kepintaran modelnya aja ngerangkai tiga hal itu buat eksplorasi kode sampai nulis perubahan.

Kesalahan yang paling sering kejadian waktu orang mulai nyuruh ngoding adalah langsung ngelempar perintah gede kayak, *"tolong bikinin fitur X"* yang ukurannya ribuan baris. Kadang hoki langsung bener dalam sekali jalan, tapi seringnya barang yang jadi melenceng jauh dari bayangan kita.

Biar nggak buang waktu dan token percuma, tahan dulu sebelum dia nyentuh kode. Nggak perlu pakai fitur atau mode khusus segala, cukup tulis kalimat biasa di prompt:

```text
Before you write code, brainstorm ideas, make a plan, run it by me, and ask for approval.
```

Suruh dia mikir dulu, kasih beberapa opsi pendekatan, bikin rencana kerjanya, terus minta persetujuan kita sebelum nulis satu baris kode pun.

Nah, begitu kerjaan kodenya udah beres semua, Boris punya "mantra" tiga kata yang selalu dia ketik:

```text
commit push pr
```

Udah, gitu doang nggak pakai penjelasan tambahan. Claude bakal baca diff perubahan kodenya, ngintip `git log` buat niruin format penulisan commit di repo itu, bikin branch baru, commit, push ke remote, terus sekalian bukain Pull Request di GitHub. Sama kayak urusan Git history tadi, tiga kata ini bukan fitur bawaan yang di-hardcode di dalam Claude Code, tapi murni karena modelnya paham maksudnya apa.

## Sambungin ke CLI kantor dan kasih cara buat ngecek kerjaannya sendiri

Claude Code bakal jauh lebih ngebantu kalau disambungin langsung ke tool yang emang udah dipakai tim sehari-hari. Umumnya ada dua jalur, lewat CLI bash biasa atau lewat MCP server.

Misalkan di kantor ada CLI internal bikinan sendiri (di talk-nya Boris ngasih contoh nama ngarang `barley-cli`), kita nggak usah capek-capek nulis tutorial cara pakainya di prompt. Bilang aja ke Claude buat pake CLI itu dan suruh dia jalanin `--help` duluan biar dia baca sendiri daftar command dan flag-nya. Kalau ternyata CLI itu sering banget kepake, baru deh catet cara pakainya di `CLAUDE.md` biar dia inget terus antar sesi. Hal yang sama berlaku buat MCP server, tinggal tambahin MCP yang biasa dipakai tim terus kasih tahu kapan harus dipakai.

Tapi bagian yang paling ngubah kualitas hasil kodingan Claude menurut Boris adalah ngasih dia alat buat ngecek hasil kerjanya sendiri (*feedback loop*).

Bayangin kita ngasih gambar desain UI terus nyuruh Claude bikin halaman web-nya. Hasil percobaan pertama biasanya udah lumayan oke, tapi belum rapi banget. Beda cerita kalau Claude dikasih jalan buat ngelihat hasilnya sendiri terus disuruh benerin berulang 2 sampai 3 kali, hasilnya sering kali nyaris sempurna.

Alat ceknya tinggal disesuaiin sama kerjaan masing-masing. Kalau ngerjain backend atau business logic, suruh dia nulis sekaligus ngejalanin unit test atau integration test sampai ijo semua. Kalau ngerjain web frontend, sambungin ke Puppeteer MCP supaya dia bisa buka browser, ambil screenshot tampilan web-nya, bandingin sama desain awal, lalu benerin CSS yang miring-miring sendiri. Kalau ngoding aplikasi iOS, kasih akses buat ngambil screenshot dari iOS Simulator. Pokoknya selama ada cara buat ngecek output secara otomatis, kasih aja aksesnya ke Claude biar dia bisa iterasi sendiri.

## Cara ngatur konteks di `CLAUDE.md`, slash commands, dan config satu tim

Sebagai engineer yang tiap hari nyemplung di satu repo, banyak banget konteks yang sebenernya cuma nyangkut di kepala kita sendiri. Mulai dari keputusan arsitektur masa lalu, aturan penulisan kode, sampai file mana yang pantang disentuh sembarangan. Makin rajin konteks kayak gini dituang ke Claude, makin waras juga keputusan teknis yang dia ambil.

Cara paling gampang adalah bikin file bernama `CLAUDE.md` tepat di root folder project. File ini otomatis ikut kebaca setiap kali sesi baru dimulai, dan emang disaranin buat di-commit ke Git supaya begitu satu orang nulis, satu tim langsung kecipratan manfaatnya.

Selain di root repo, ada beberapa tempat lain buat naruh file `CLAUDE.md` sesuai kebutuhannya:

- `CLAUDE.local.md` di root project buat catetan atau preferensi pribadi yang nggak pengen di-commit ke Git.
- `CLAUDE.md` di dalem subfolder tertentu (*nested*). Bedanya sama yang di root, file di subfolder nggak langsung dimuat di awal sesi biar hemat konteks, tapi baru ditarik otomatis (*on-demand*) kalau Claude kebetulan lagi ngoprek folder tersebut.
- `CLAUDE.md` di level enterprise root kalau kantor pengen nyebarin satu standar instruksi yang otomatis berlaku di seluruh repo perusahaan.

Isinya biasanya seputar daftar command bash standar (cara build, lint, jalanin test satu file), daftar tool MCP, style guide singkat, sama penunjuk ke beberapa file inti di codebase. Boris berkali-kali ngingetin buat jaga isi `CLAUDE.md` tetep pendek. Kalau kepanjangan kayak buku manual, jatah context window bakal kesedot terus di tiap sesi dan performanya malah turun. Sempetin waktu buat ngerapihin kalimatnya (bahkan boleh dilempar ke prompt improver dulu) dan pilah mana konteks yang wajib muncul terus di root versus mana yang cukup ditaruh di subfolder aja.

Buat urusan workflow yang sering diulang-ulang, kita juga bisa bikin custom slash command berupa file markdown di dalem folder `.claude/commands` (bisa ditaruh di home directory buat pribadi, atau di-commit ke repo buat tim). Contoh nyatanya ada di repo Claude Code milik Anthropic sendiri. Kalau kita perhatiin issue baru di sana bisa otomatis dapet label rapi, itu sebenernya kerjaan GitHub Actions yang ngejalanin slash command `label-github-issues` pakai Claude Code, jadi tim engineer mereka nggak perlu nge-labelin issue satu-satu secara manual.

Urusan bagi-bagi setup MCP ke satu tim juga mirip, tinggal commit file `.mcp.json` ke dalem repo. Nanti begitu ada rekan setim yang jalanin Claude Code di repo itu, mereka langsung ditawarin install MCP server yang udah didaftarin tadi. Di monorepo web dan aplikasi internal Anthropic, mereka naruh konfigurasi Puppeteer MCP di `.mcp.json` supaya semua engineer bisa langsung pakai fitur screenshot otomatis dan end-to-end test tanpa repot setup sendiri-sendiri.

Kalau di skala perusahaan gede, pengaturan ini berjenjang mulai dari level project, global per user, sampai *enterprise policies*. Lewat file policy perusahaan, tim infra/security bisa nge-whitelist command bash standar kantor (misalnya script test internal) supaya otomatis jalan tanpa nanya izin lagi ke tiap karyawan, sekaligus ngeblokir paksa command berbahaya atau URL sensitif supaya nggak bisa di-fetch dan nggak bisa di-override sama user mana pun. Boris ngaku tabel kombinasi config ini emang kelihatan agak gila saking fleksibelnya. Kalau bingung mau mulai dari mana, cukup mulai dari bikin `CLAUDE.md` dan `.mcp.json` yang di-commit ke repo project dulu aja.

Kalau sewaktu-waktu pengen ngecek file memori apa aja yang lagi nyangkut di sesi sekarang (entah dari enterprise, user global, project root, atau subfolder), tinggal ketik `/memory`. Dari situ kita juga bisa langsung buka dan ngedit masing-masing file memorinya.

## Shortcut terminal yang jarang ketahuan

Namanya juga aplikasi terminal, tampilannya super minimalis jadi banyak tombol shortcut yang nggak kelihatan kalau nggak dikasih tahu:

- Pencet `Shift + Tab` buat nyalain mode *auto-accept edits*. Selama mode ini nyala, perubahan edit file bakal langsung diterima otomatis tanpa nanya satu-satu, tapi command bash tetep bakal minta konfirmasi demi keamanan. Boris biasa nyalain ini kalau Claude udah kelihatan bener jalurnya, misalnya pas lagi iterasi nulis unit test. Kalau ternyata ada editan yang bablas, tinggal suruh Claude undo belakangan.
- Ketik tanda pagar `#` diikutin kalimat instruksi buat nyuruh Claude langsung nyatet sesuatu ke memori. Misalnya Claude salah terus waktu manggil suatu CLI, ketik aja `# pakai flag --foo waktu jalanin tool X`, nanti tinggal pilih mau disimpen ke file `CLAUDE.md` yang mana.
- Ketik tanda seru `!` kalau mau ngejalanin perintah bash lokal langsung dari dalem Claude. Enaknya dibanding pindah tab terminal adalah perintah beserta seluruh hasil output-nya bakal otomatis masuk ke context window, jadi di prompt berikutnya Claude langsung nyambung sama apa yang barusan kita jalanin. Cocok banget buat ngejalanin proses yang agak lama atau command yang udah di luar kepala.
- Ketik `@` buat nge-mention nama file atau folder supaya isinya langsung ditarik masuk ke konteks obrolan.
- Pencet `Esc` sekali kapan aja buat nge-rem atau berhentiin Claude di tengah jalan. Nggak usah takut sesinya bakal rusak atau korup karena emang dirancang aman buat dipotong kapan pun. Boris sering pakai ini kalau Claude ngasih preview edit 20 baris yang 19 barisnya udah pas banget tapi nyelip 1 baris yang kurang cocok; dia tinggal pencet `Esc`, kasih tahu koreksi yang 1 baris itu, terus suruh jalan lagi.
- Pencet `Esc` dua kali berturut-turut buat lompat mundur ke titik percakapan sebelumnya di history.
- Pencet `Ctrl + R` kalau mau buka tampilan lengkap dari output tool, persis sama kayak teks mentah yang dibaca Claude di dalem context window-nya.
- Kalau terminal sempet ketutup atau mau lanjut kerjaan kemarin, panggil lagi pakai `claude --resume` atau `claude --continue`.

## Pakai `claude -p` kayak UNIX utility biasa (buat piping dan CI)

Di balik layar, mesin utama Claude Code itu sebenernya jalan di atas Claude Code SDK, dan kita bisa manggil mode non-interaktifnya langsung dari terminal pakai flag `-p`. Di internal Anthropic, fitur ini dipakai terus buat jalanin otomasi di CI/CD, bantu investigasi waktu ada *incident response*, sampai disisipin ke macam-macam pipeline internal.

Boris ngibaratkan `claude -p` ini kayak UNIX utility biasa sekelas `grep`, `awk`, atau `jq`, cuma ada otak LLM-nya aja. Kita tinggal kasih prompt, tentuin daftar tool atau command bash apa aja yang diizinin jalan, terus minta keluarannya dalam bentuk JSON biasa atau streaming JSON buat diolah script lain.

Karena sifatnya kayak tool UNIX standar, kita bebas mainan pipe keluar-masuk sesuka hati:

```bash
git status | claude -p "ada file debug atau perubahan nyasar nggak sebelum gua commit?" --allowedTools "Bash(git diff:*)" --output-format json | jq -r '.result'
```

Di talk-nya Boris nyebut contoh pemakaian yang lumayan gokil, kayak narik file log ukuran raksasa langsung dari GCP bucket terus di-pipe masuk ke `claude -p` buat nyari tahu ada yang janggal atau nggak di dalemnya, atau narik data error dari Sentry CLI lalu langsung dilempar ke Claude lewat pipe buat ditelusuri penyebabnya.

## Jalanin banyak Claude paralel ala power user

Waktu masuk ke topik terakhir ini, Boris jujur ngaku kalau dia sendiri sebenernya tergolong pemakai kasual ("Claude normie"). Sehari-hari dia paling cuma nyalain satu sesi Claude, atau mentok buka beberapa tab terminal buat repo yang beda-beda.

Tapi waktu dia ngamatin cara kerja para *power user* baik di dalem maupun di luar Anthropic, polanya hampir sama semua. Mereka ngejalanin banyak sesi Claude secara paralel di satu repo yang sama. Biasanya mereka masuk lewat koneksi SSH yang dipaduin sama `tmux` supaya sesi agennya tetep hidup terus di belakang layar. Biar kerjaan antar agen nggak saling nabrak file yang sama, mereka kalau nggak bikin beberapa folder checkout terpisah dari repo yang sama, ya pakai `git worktree` supaya tiap sesi Claude punya ruang kerja terisolasi sendiri-sendiri.

## Empat obrolan seru dari sesi tanya jawab di akhir

Sisa waktu 5 menit terakhir dipakai buat tanya jawab sama yang hadir, dan ada empat jawaban Boris yang sayang kalau dilewatin.

### Bagian paling pusing waktu ngebangun Claude Code dari nol
Waktu ditanya bagian implementasi apa yang paling bikin pusing, Boris bilang urusan paling ribet itu nyari titik tengah supaya eksekusi Bash tetep aman tanpa bikin engineer frustrasi karena harus mencet approve tiap detik. Bash itu kan dari sananya bahaya karena bisa ngubah isi mesin seenaknya, sementara nggak semua developer ngoding di dalem container Docker yang terisolasi. Ujung-ujungnya mereka ngegabungin tiga cara. Mereka misahin daftar command yang murni *read-only*, pasang *static analysis* buat ngecek apakah gabungan beberapa command bash aman dijalanin bareng, terus bikin sistem permission bertingkat buat ngatur allowlist sama blocklist di berbagai level.

### Kirim gambar langsung ke dalam terminal
Ada yang nanya soal ucapan Boris tentang ngasih gambar desain ke Claude Code, emangnya terminal bisa baca gambar? Ternyata Claude Code itu udah *multimodal* penuh dari hari pertama rilis, cuma gara-gara bungkusnya terminal jadi jarang orang yang kepikiran nyoba. Kita bisa langsung *drag-and-drop* file gambar ke jendela terminal, ngetik alamat file path gambarnya, atau langsung *copy-paste* gambar dari clipboard. Kerjaan rutin Boris kalau dapet desain mockup UI baru ya tinggal *drag-and-drop* gambarnya ke terminal, nyalain Puppeteer server, terus biarin Claude ngoding sambil nyocokin hasilnya sendiri.

### Kenapa dibikin jadi CLI, bukannya bikin IDE baru sekalian?
Jawaban Boris ada dua. Pertama karena di internal Anthropic sendiri editor favorit orang-orang udah beda-beda banget, dari VS Code, Zed, Xcode, sampai kubu Vim dan Emacs, jadi terminal adalah satu-satunya titik temu yang masuk ke semua orang. Alasan keduanya lumayan bikin mikir. Karena tiap hari mereka ngelihat sendiri secepat apa lompatan kemampuan model AI di internal Anthropic, Boris ngerasa ada peluang besar di akhir tahun nanti orang-orang udah nggak pakai IDE lagi buat ngoding. Makanya tim mereka sengaja nggak mau jor-joran investasi bikin tampilan UI tebel di atasnya yang belum tentu masih kepake dalam waktu dekat.

### Dipakai buat riset Machine Learning dan AutoML juga nggak?
Pertanyaan terakhir soal seberapa sering Claude Code dipakai buat kerjaan modeling ML. Kata Boris, sekitar 80% orang teknikal di Anthropic pakai Claude Code tiap hari, dan itu udah termasuk software engineer sama anak-anak riset ML mereka. Buat para researcher yang sehari-harinya ngulik eksperimen model, mereka rajin pakai *notebook tool* bawaan Claude Code buat ngedit sekaligus ngejalanin Jupyter Notebook secara langsung.

---

Segitu aja catetannya. Kalau ada detail kecil yang pengen dicek kalimat lengkapnya per menit, langsung intip aja transkrip Bahasa Indonesia di [TRANSCRIPT_ID.md](./TRANSCRIPT_ID.md) atau versi Inggrisnya di [TRANSCRIPT.md](./TRANSCRIPT.md).
