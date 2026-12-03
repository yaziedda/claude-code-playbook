# Transkrip Lengkap (Bahasa Indonesia): Tips & Trik Praktis Claude Code

Pembicara: Boris Cherny (Member of Technical Staff di Anthropic, Pembuat Claude Code)
Sumber video: [x.com/jmnzdev/status/2127865665017295044](https://x.com/jmnzdev/status/2127865665017295044)
Durasi: 27:52
Rangkuman catatan: [README.md](./README.md)
Transkrip bahasa Inggris: [TRANSCRIPT.md](./TRANSCRIPT.md)

---

## Pembuka & Apa Itu Claude Code?

**[00:01]** Halo semuanya. Saya Boris, anggota staf teknikal di Anthropic, dan saya yang bikin Claude Code. Hari ini saya mau cerita sedikit soal tips dan trik praktis pakai Claude Code. Isinya bakal langsung ke praktik aja, saya nggak bakal bahas panjang lebar soal sejarah atau teorinya. Sebelum mulai, boleh angkat tangan dulu siapa di sini yang udah pernah pakai Claude Code? Oke, mantap, senang lihatnya.

**[00:31]** Buat teman-teman yang tadi belum angkat tangan, saya tahu biasanya kita nggak disaranin buka laptop waktu ada yang lagi presentasi, tapi kalau mau buka laptop sekarang dan ketik perintah install ini biar bisa sambil ngikutin sampai akhir sesi, silakan aja. Syaratnya cuma perlu Node.js. Kalau udah terpasang, harusnya langsung jalan. Nggak wajib sambil praktik juga sih, tapi kalau belum punya, mumpung sekarang bisa sekalian install. Jadi sebenarnya apa itu Claude Code?

**[01:12]** Claude Code ini jenis asisten AI yang beda dari sebelumnya. Selama ini udah ada beberapa generasi asisten AI buat ngoding, dan kebanyakan fokusnya cuma ngelengkapin satu baris atau beberapa baris kode waktu kita ngetik. Claude Code bukan buat itu. Sifatnya full agentic, jadi emang dirancang buat ngebangun fitur utuh, nulis satu fungsi penuh, satu file penuh, sampai benerin bug secara menyeluruh sekaligus. Enaknya lagi, Claude Code bisa langsung nyambung sama semua tool yang udah kalian pakai sekarang tanpa harus ngubah workflow kerja.

**[01:43]** Kita nggak perlu bongkar pasang ulang setup kerja cuma buat mulai pakai ini. Mau pakai IDE apa aja bebas, entah VS Code, Xcode, atau keluarga JetBrains. Di Anthropic sendiri ada beberapa orang yang sampai mati pun nggak bakal mau lepas dari Vim, dan mereka tetap pakai Claude Code karena tool ini jalan di semua IDE dan semua terminal yang ada. Mau dijalanin lokal, lewat remote SSH, di dalam `tmux`, atau di environment apa pun semuanya jalan. Sifatnya general-purpose.

**[02:17]** Justru karena sifatnya sebebas itu, kalau belum terbiasa pakai asisten sejenis, awalnya mungkin agak bingung harus mulai dari mana. Pas pertama kali dibuka, yang kelihatan cuma prompt bar kosong dan kita bakal mikir, "Ini harus diisi apa? Mau ngetik apa?" Ini pada dasarnya *power tool* yang bisa dipakai buat banyak hal. Karena kemampuannya luas, kami sengaja nggak maksa pengguna ngikutin satu alur kerja tertentu, biar kalian sebagai engineer bebas pakai sesuai gaya kerja masing-masing.

---

## Tips Setup Awal

**[02:44]** Waktu pertama kali buka Claude Code, ada beberapa setelan awal yang kami saranin dan caranya gampang banget:
- Jalankan `/terminal-setup`. Ini bikin `Shift+Enter` bisa dipakai buat ganti baris baru, jadi nggak perlu repot ketik backslash (`\`) tiap mau bikin baris baru. Pemakaian sehari-hari jadi lebih nyaman.
- Jalankan `/theme` buat milih light mode, dark mode, atau tema Daltonized (ramah buta warna).
- Jalankan `/install-github-app`. Hari ini kami baru aja rilis GitHub App yang bikin kita bisa langsung mention `@claude` di GitHub Issue atau Pull Request mana pun. Buat masangnya cukup jalanin perintah ini dari terminal.
- Atur daftar *allowed tools* supaya nggak ditanya konfirmasi terus setiap kali jalan. Buat perintah-perintah yang sering banget muncul dan minta izin, biasanya langsung saya atur di sini biar nggak capek mencet setuju berulang kali.

**[03:38]** Satu hal lagi yang sering saya lakuin sendiri: untuk banyak prompt, saya jarang ngetik manual pakai tangan ke Claude Code. Kalau kalian pakai macOS, coba masuk ke *System Settings* di bagian *Accessibility -> Dictation* lalu aktifkan fiturnya. Saya tinggal pencet tombol shortcut dikte dua kali, terus langsung ngomong aja instruksinya. Prompt yang spesifik itu ngebantu banget, dan pakai cara ini enak sekali karena kita tinggal ngobrol ke Claude Code persis kayak lagi ngobrol sama engineer lain tanpa harus capek ngetik panjang.

---

## Tips #1: Mulai dari Tanya-Jawab Codebase

**[04:07]** Karena Claude Code bentuknya bebas banget dan bisa ngerjain macam-macam, langkah pertama enaknya mulai dari mana? Hal nomor satu yang paling saya rekomendasikan di atas segalanya adalah mulai dari tanya-jawab codebase (*Codebase Q&A*). Cukup tanya apa aja soal codebase kalian. Ini materi hari pertama yang kami ajarin ke karyawan baru di Anthropic. Begitu masuk sesi technical onboarding di hari pertama, mereka kenalan sama Claude Code, download, beresin setup, lalu langsung mulai nanya-nanya soal isi codebase.

**[04:31]** Dulu sebelum ada cara ini, proses technical onboarding lumayan menguras waktu satu tim. Anak baru harus sering nanya ke engineer lain, keliling baca isi kode sendiri, terus nyari tahu cara pakai berbagai tool internal. Itu makan waktu lama. Pakai Claude Code, mereka tinggal tanya langsung dan Claude bakal menjelajahi isi codebase buat ngejawab pertanyaan tadi. Di Anthropic, onboarding teknikal yang dulunya makan waktu sekitar dua sampai tiga minggu sekarang turun jadi sekitar dua sampai tiga hari aja.

**[04:56]** Hal keren lainnya dari fitur Q&A ini adalah kami sama sekali nggak melakukan proses indexing. Nggak ada database remote yang nyimpan kode kalian. Kami nggak meng-upload kodenya ke mana-mana, semuanya tetap tersimpan lokal di komputer kalian, dan kami nggak melatih model generatif pakai kode tersebut. Semuanya tetap di bawah kendali kalian tanpa index eksternal apa pun. Efek sampingnya, nggak ada proses setup yang bikin nunggu: tinggal download, nyalain Claude, nggak perlu nunggu indexing, detik itu juga langsung bisa dipakai.

**[05:21]** Berhubung ini sesi teknikal, saya mau kasih lihat beberapa contoh prompt dan kasus spesifik yang bisa langsung dicoba biar pemakaian Claude Code kalian makin maksimal. Contoh pertanyaan yang bisa dilempar misalnya: *"Bagian kode ini dipakainya gimana?"* atau *"Gimana cara bikin instance dari class ini?"* Claude Code nggak cuma sekadar jalanin pencarian teks biasa buat ngejawab itu. Sering kali dia bakal menggali satu level lebih dalam, nyari contoh nyata gimana class itu di-instantiate dan dipakai di tempat lain, terus ngasih jawaban mendalam yang rasanya kayak baca wiki atau dokumentasi, bukan cuma hasil `Cmd+F`.

**[05:49]** Hal lain yang sering banget saya lakuin adalah nanya soal Git history. Contohnya: *"Kenapa fungsi ini punya 15 argumen? Terus kenapa nama argumennya aneh begini?"* Saya yakin di hampir semua codebase kita pasti nyempil satu fungsi atau class macam ini. Claude Code bisa menelusuri Git history buat nyari tahu gimana ceritanya argumen-argumen itu bisa masuk, siapa yang nambahin, gimana situasi waktu itu, sampai issue mana aja yang nyambung sama commit tersebut, lalu merangkum semuanya. Kita bahkan nggak perlu jelasin langkahnya sedetail itu, cukup bilang *"cek lewat git history"* dan dia langsung ngerti harus ngapain. Ngomong-ngomong, alasan dia ngerti itu bukan karena kami tulis di system prompt. Di system prompt sama sekali nggak ada instruksi soal baca Git history. Dia bisa murni karena modelnya emang bagus, jadi begitu disuruh pakai Git, dia langsung tahu cara pakainya.

**[06:34]** Kami cukup beruntung ngebangun produk di atas model sebagus ini. Saya juga sering nanya soal GitHub Issues; dia bisa pakai fitur web fetch buat narik isi issue dan baca konteksnya. Terus ada satu kebiasaan yang rutin saya jalanin tiap Senin pagi waktu weekly standup: saya tanya, *"Minggu ini saya rilis apa aja?"* ("What did I ship this week?"). Claude Code bakal ngecek Git log, ngenalin username saya, terus ngasih daftar rapi berisi semua kerjaan yang udah saya rilis. Tinggal saya copy-paste aja ke dokumen catatan.

**[07:06]** Jadi itu tips nomor satu. Buat yang belum pernah nyoba Claude Code, atau kalau kalian lagi ngenalin ini pertama kali waktu onboarding tim, saran utama kami jelas: mulai dari tanya-jawab codebase dulu. Jangan buru-buru pakai tool aneh-aneh, jangan langsung ngedit kode. Mulai aja dari nanya soal isi repo. Dari situ orang bakal belajar cara nulis prompt sekaligus mulai paham batas kemampuannya: mana yang bisa dikerjain mandiri sama Claude Code, mana yang masih perlu dituntun, mana yang kelar sekali jalan (*one-shot*), mana yang butuh dua atau tiga kali revisi, dan mana yang enaknya dikerjain bolak-balik lewat mode interaktif di REPL.

---

## Mengedit Kode, Bikin Rencana & Alur Kerja

**[07:26]** Kalau udah mulai nyaman sama tanya-jawab codebase, baru kita masuk ke tahap berikutnya: ngedit kode. Bagian paling seru dari pemakaian LLM secara agentic itu adalah begitu kita kasih beberapa tool, rasanya kayak sulap, dia bisa ngulik sendiri cara pakainya. Di Claude Code sebenarnya daftar tool bawaan yang kami kasih itu sedikit banget: ada tool buat edit file, tool buat jalanin perintah bash, dan tool buat cari file. Dia bakal merangkai ketiganya sendiri untuk eksplorasi kode, cari ide, sampai akhirnya nulis perubahan kode. Kita nggak perlu nyuruh satu-satu harus pakai tool ini lalu tool itu; cukup kasih tahu tujuannya apa dan dia bakal nyusun langkahnya sendiri.

**[08:22]** Cara pakainya ada banyak. Kebiasaan yang sering saya lakuin sebelum nyuruh Claude langsung nulis kode adalah minta dia cari ide (*brainstorm*) atau nyusun rencana dulu. Ini sangat kami sarankan. Kadang saya lihat orang pakai Claude Code terus langsung bilang, *"Tolong implementasikan fitur raksasa 3.000 baris ini."* Kadang sekali tembak langsung bener, tapi nggak jarang juga hasil akhirnya beda total dari yang sebenarnya kita inginkan.

**[08:49]** Cara paling gampang supaya hasilnya sesuai kemauan kita adalah suruh dia mikir dulu di awal: *"Cari beberapa ide, buat rencana kerjanya, kasih lihat ke saya, dan minta persetujuan sebelum mulai nulis kode."* Nggak perlu pakai plan mode atau tool khusus apa pun buat ngelakuin ini. Cukup minta langsung lewat kalimat biasa, *"sebelum nulis kode, bikin rencana dulu,"* dan Claude langsung paham. Sesimpel itu.

**[09:10]** Ada juga satu "mantra" pendek yang sering banget saya pakai: `"commit push pr"`. Nggak ada yang spesial dari kalimat ini, tapi Claude cukup pintar buat nangkep maksudnya. Dia bakal bikin commit, bikin branch baru, push ke branch tersebut, lalu sekalian bukain Pull Request di GitHub buat saya. Tanpa perlu dijelasin apa-apa, dia bakal ngecek isi kode dan baca riwayat `git log` sendiri buat nyamain format pesan commit yang berlaku di repo itu, terus nge-push dengan cara yang bener. Sekali lagi, ini nggak kami tulis di system prompt; modelnya emang udah paham sendiri.

**[09:36]** Begitu pemakaian kalian mulai lebih lanjut, langkah berikutnya adalah nyambungin tool internal milik tim. Di titik inilah Claude Code bener-bener kerasa tenaganya. Secara umum ada dua jenis tool. Pertama adalah tool berbasis bash CLI. Sebagai contoh karangan aja, anggap kita punya tool bernama `barley-cli` (ini cuma nama contoh), kita bisa bilang ke Claude Code buat pakai CLI itu dan suruh dia jalanin flag `--help` supaya dia belajar sendiri cara pakainya. Cara ini efisien banget. Kalau ternyata sering dipakai, tinggal catat aja di dalam file `CLAUDE.md` (habis ini kita bahas) supaya Claude terus ingat lintas sesi. Pola ini sering dipakai di internal Anthropic maupun di tempat pelanggan kami. Jenis kedua adalah MCP: Claude Code bisa pakai bash tool maupun MCP tool. Tinggal daftarin MCP tool-nya, kasih tahu cara pakainya, dan dia langsung jalan. Ini ngebantu banget karena pas masuk ke codebase baru, semua tool yang sehari-hari udah dipakai tim bisa langsung diserahkan ke Claude Code buat dijalanin atas nama kita.

**[10:50]** Ada beberapa pola alur kerja yang umum dipakai. Yang pertama udah sempat saya bahas tadi: eksplorasi sedikit, bikin rencana kerja, lalu minta konfirmasi dulu sebelum mulai nulis kode.

**[10:59]** Dua pola lainnya jauh lebih menarik lagi: yaitu ketika Claude punya cara buat memeriksa hasil kerjanya sendiri, misalnya lewat nulis unit test, ngambil screenshot browser lewat Puppeteer, atau ngambil screenshot dari iOS Simulator. Begitu dia bisa ngecek hasilnya, dia bisa melakukan iterasi mandiri. Efeknya luar biasa, karena kalau kita kasih gambar mockup lalu bilang *"bikinin tampilan web UI ini,"* percobaan pertamanya mungkin udah cukup lumayan, tapi kalau dia disuruh iterasi dua atau tiga kali, hasilnya sering kali nyaris sempurna. Jadi triknya adalah kasih dia alat umpan balik (*feedback*) buat melihat hasil kerjanya sendiri. Apa pun bidang kerjaan kalian, mau itu unit test, integration test, atau screenshot tampilan web maupun aplikasi mobile, kasih dia cara buat melihat output-nya dan dia bakal memperbaiki hasilnya sendiri.

**[11:54]** Jadi itu langkah lanjutannya: ajarin Claude cara pakai tool tim kalian dan tentukan alur kerja yang pas, kapan mau langsung nyuruh ngoding, kapan minta rencana dulu, dan kapan nyuruh dia iterasi lewat pengecekan otomatis.

---

## Konteks, `CLAUDE.md`, Slash Commands & Hierarki Konfigurasi

**[12:05]** Makin dalam pemakaiannya, di luar urusan tool kita perlu ngasih konteks yang lebih banyak ke Claude. Makin lengkap konteksnya, makin cerdas juga keputusan kode yang diambil, soalnya sebagai engineer yang kerja di suatu codebase, ada segudang konteks di kepala kita tentang sistem, sejarah kode, dan segala macam aturannya.

**[12:22]** Ada beberapa cara buat menuangkan konteks itu, dan yang paling simpel adalah lewat file khusus bernama `CLAUDE.md`. Tempat paling dasar buat naruh file ini adalah di root project, tepat di folder tempat kita ngejalanin perintah Claude. File ini bakal otomatis dibaca masuk ke konteks setiap kali sesi dimulai, kurang lebih ikut disisipkan di giliran pesan pertama pengguna. Kita juga bisa bikin `CLAUDE.local.md` yang biasanya nggak ikut di-commit ke Git. Jadi `CLAUDE.md` utama di-commit ke source control supaya cukup ditulis sekali dan bisa dipakai bareng satu tim, sedangkan versi `.local` khusus buat catatan pribadi kita sendiri.

**[13:00]** Isi yang biasa ditaruh di `CLAUDE.md` itu seperti perintah bash yang sering dipakai, daftar MCP tool, keputusan arsitektur, daftar file penting, pokoknya hal-hal standar yang perlu diketahui orang buat kerja di codebase tersebut. Usahakan isinya tetap singkat, karena kalau kepanjangan malah bakal ngabisin jatah context window dan biasanya jadi kurang efektif. Di codebase kami contohnya cuma berisi perintah bash umum, panduan gaya penulisan kode (*style guide*), dan beberapa file inti.

**[13:30]** Kita juga bisa naruh file `CLAUDE.md` lain di dalam subfolder (*nested directories*), dan Claude baru akan menarik isinya secara *on-demand* waktu dia lagi ngerjain sesuatu di folder tersebut. Dan tentu aja buat skala perusahaan yang pengen punya satu `CLAUDE.md` seragam lintas semua repo yang dikelola terpusat buat seluruh karyawan, file-nya bisa ditaruh di enterprise root supaya otomatis termuat.

**[14:00]** Cara memasukkan konteks itu banyak banget, jujur saya sempat bingung waktu nyusun slide bagian ini saking banyaknya opsi yang tersedia. Selain `CLAUDE.md` yang dimuat otomatis, kita juga bisa pakai slash commands di folder `.claude/commands`, baik di home directory pribadi maupun di-commit ke dalam project. Di layar ini ada beberapa contoh slash command yang kami pakai di repo Claude Code sendiri. Kalau kalian mampir ke repo Claude Code dan ngelihat issue yang masuk langsung dapet label otomatis, itu sebenarnya hasil kerja workflow `label-github-issues`. Kami pasang GitHub Action (yang baru diumumin pagi tadi) di mana Claude Code ngejalanin slash command tersebut buat ngasih label ke setiap issue baru supaya manusia nggak perlu ngerjain manual. Lumayan banget menghemat waktu kami. Selain itu tentu kita tetap bisa nge-mention file pakai tanda `@` buat narik isinya ke konteks kapan aja.

**[15:00]** Jadi sempatkan waktu buat ngasih konteks dan merapikan isinya. Kalian bisa coba poles isinya pakai *prompt improver*, pertimbangkan konteks itu ditujukan buat siapa, apakah perlu dimuat di setiap sesi atau cukup *on-demand*, apakah buat dibagi ke satu tim atau preferensi pribadi. Luangkan waktu buat menyetel bagian ini karena dampaknya ke performa bakal kerasa jauh bedanya kalau disusun dengan bener.

**[15:30]** Untuk pemakaian tingkat lanjut, semua pengaturan di Claude (bukan cuma `CLAUDE.md`, tapi juga config dan izin akses) bisa diatur mengikuti hierarki serupa:
- Level Project: spesifik untuk satu repo Git, bisa di-commit buat tim atau disimpan lokal buat sendiri.
- Global config: berlaku lintas semua project di komputer kita.
- Enterprise policies: konfigurasi global yang didistribusikan otomatis ke seluruh karyawan di perusahaan.

Hierarki ini berlaku buat slash commands maupun perizinan (*permissions*). Misalnya semua karyawan di kantor rutin ngejalanin satu perintah test tertentu; perintah itu bisa langsung dimasukkan ke file enterprise policy supaya otomatis disetujui (*auto-approved*) setiap kali dijalankan karyawan mana pun. Sebaliknya, fitur ini juga bisa dipakai buat memblokir perintah. Misalnya ada satu alamat URL sensitif yang sama sekali pantang diakses, tinggal masukkan ke daftar blokir di config ini supaya nggak bisa di-override karyawan dan URL tersebut nggak bakal pernah bisa di-fetch. Praktis buat memperlancar kerja orang sekaligus menjaga keamanan codebase.

**[16:40]** Hal yang sama berlaku untuk MCP server: taruh file `.mcp.json` lalu commit ke dalam codebase. Begitu ada anggota tim yang ngejalanin Claude Code di repo itu, mereka bakal langsung ditawari buat memasang MCP server tersebut sehingga setup-nya langsung merata di satu tim.

**[16:57]** Kalau kalian bingung harus pakai opsi yang mana karena tabel kombinasinya kelihatan rumit banget (berhubung alur kerja tiap engineer dan tiap perusahaan beda-beda jadi kami mendukung semuanya), saran saya mulai aja dari *shared project context*. Cukup satu orang nulis sekali lalu dibagi ke seluruh anggota tim, jadi ada efek berantai di mana kerja sedikit dari satu orang langsung ngebantu satu tim penuh.

**[17:20]** Di dalam Claude udah disediain tool bawaan buat ngatur semua memori ini. Contohnya kalau kita jalanin `/memory`, bakal kelihatan semua file memori yang lagi aktif ditarik ke sesi tersebut (mulai dari enterprise policy, user memory, project `CLAUDE.md`, sampai nested `CLAUDE.md`), dan kita bisa langsung memilih file mana yang mau diedit. Waktu kita ngetik tanda pagar (`#`) buat nyuruh Claude mengingat sesuatu, kita juga bisa milih catatannya mau disimpan ke file memori yang mana.

**[17:55]** Contoh nyata penerapan setup tim ini ada di repo aplikasi internal Anthropic (tempat seluruh kode web dan aplikasi kami berada). Di sana ada Puppeteer MCP server yang dibagikan ke satu tim lewat file `.mcp.json` yang di-commit ke repo. Jadi siapa pun engineer yang kerja di repo itu bisa langsung pakai Puppeteer buat ngejalanin end-to-end test dan ambil screenshot otomatis untuk iterasi UI, tanpa tiap orang harus repot install dan konfigurasi sendiri-sendiri.

---

## Pro Tips: Shortcut & Keybinding Terminal

**[18:30]** Berhubung judul sesinya soal pro tips, saya mau selipkan bahasan singkat tentang beberapa keybinding umum yang sering nggak diketahui orang. Ngebangun aplikasi di terminal itu susah, tapi seru banget, rasanya kayak menemukan ulang bahasa desain baru. Cuma karena tampilan terminal itu super minimalis, kadang shortcut-shortcut ini susah ketahuan sendiri. Ini daftar singkatnya:

- `Shift+Tab`: Mengubah sesi ke mode *auto-accept edits*. Perintah bash tetap butuh persetujuan manual, tapi editan file bakal langsung diterima otomatis, dan kapan pun kita tetap bisa minta Claude buat membatalkan (*undo*) perubahannya nanti. Biasanya saya nyalain ini kalau Claude udah kelihatan bener arah kerjanya atau waktu dia lagi nulis dan iterasi unit test, jadi saya nggak perlu nge-klik setuju di tiap editan.
- `#` (tanda pagar): Kapan pun pengen Claude mengingat suatu aturan, misalnya dia salah cara waktu pakai sebuah tool dan kita pengen seterusnya dia pakai dengan bener, cukup ketik `#` diikuti instruksinya, nanti otomatis bakal dimasukkan ke `CLAUDE.md`.
- `!` (tanda seru): Masuk ke mode bash buat ngejalanin perintah langsung secara lokal. Perintah beserta hasil output-nya bakal ikut masuk ke dalam context window, jadi Claude bisa melihatnya di giliran berikutnya. Enak dipakai buat perintah yang jalan agak lama atau perintah apa pun yang output-nya pengen kita kasih lihat ke Claude.
- `@`-mention: Buat menyebut nama file atau folder supaya langsung ditarik ke dalam konteks.
- `Esc`: Menghentikan apa pun yang lagi dikerjain Claude kapan aja. Lagi ngapain pun dia, tombol `Esc` selalu aman dipencet tanpa bikin sesi korup atau berantakan. Misalnya waktu Claude ngasih usulan edit 20 baris, 19 baris udah pas tapi ada 1 baris yang perlu diganti; saya tinggal pencet `Esc`, kasih tahu bagian mana yang harus diubah, lalu suruh dia ulangi.
- `Esc` dua kali: Melompat mundur ke riwayat percakapan sebelumnya.
- `--resume` / `--continue`: Setelah selesai dan keluar dari sesi, jalankan ulang Claude pakai flag `--resume` atau `--continue` kalau mau ngelanjutin sesi sebelumnya.
- `Ctrl+R`: Menampilkan seluruh output secara utuh, persis sama seperti isi yang dilihat Claude di dalam context window-nya.

---

## Claude Code SDK (`claude -p`)

**[20:39]** Bahasan berikutnya adalah Claude Code SDK. Persis setelah sesi saya ini, Sid bakal bawain sesi khusus tepat di ruangan seberang dan dia bakal mengupas SDK ini jauh lebih dalam. Buat yang belum sempat nyobain, kalau kalian pakai flag `-p` di Claude, itulah wujud SDK-nya. Kami baru aja nambahin banyak fitur beberapa minggu terakhir, dan SDK ini persis SDK yang sama yang dipakai untuk ngebangun Claude Code itu sendiri.

**[21:05]** Sebagai contoh, lewat CLI SDK `claude -p` ini kita bisa ngirim prompt, nentuin daftar tool yang diizinkan (`--allowedTools`, termasuk perintah bash spesifik), lalu memilih format output yang diinginkan, entah JSON biasa atau streaming JSON kalau mau diproses lagi pakai kode. Di Anthropic kami pakai ini terus-menerus di CI, untuk *incident response*, dan di bermacam-macam pipeline otomatis.

**[21:35]** Anggap aja ini kayak UNIX utility biasa: kita kasih prompt, keluarnya JSON, bisa di-pipe masuk dan bisa di-pipe keluar ke program lain. Misalnya kita jalanin `git status`, terus hasilnya di-pipe masuk ke `claude -p`, lalu ujungnya diolah pakai `jq` buat ngambil bagian tertentu. Kombinasinya nggak terbatas. Konsep "UNIX utility super cerdas" ini masih baru banget dan rasanya kita baru menyentuh permukaannya aja. Kita bisa baca file log raksasa dari GCP bucket, pipe isinya ke Claude, lalu suruh dia nyari bagian mana yang mencurigakan dari log tersebut. Atau tarik data error dari Sentry CLI, pipe masuk ke Claude, dan suruh dia mengolahnya.

---

## Sesi Paralel (Gaya Power User)

**[22:27]** Hal terakhir, dan ini mungkin pola pemakaian paling tingkat lanjut yang kami temui. Jujur saya sendiri termasuk pemakai biasa aja ("Claude normie"), jadi sehari-hari paling cuma nyalain satu sesi Claude dalam satu waktu, atau buka beberapa tab terminal buat beberapa repo berbeda. Tapi kalau saya perhatiin para *power user* baik di dalam maupun di luar Anthropic, hampir semuanya punya sesi SSH dan tunnel `tmux` yang ngejalanin banyak sesi Claude sekaligus. Mereka bikin banyak folder checkout dari satu repo yang sama supaya bisa ngejalanin beberapa Claude secara paralel di repo itu, atau memanfaatkan `git worktree` biar tiap sesi terisolasi rapi waktu kerja barengan. Kami lagi aktif ngerjain cara biar pola kerja paralel ini makin gampang dipakai ke depannya, tapi buat sekarang itu beberapa ide kalau kalian pengen nyelesaiin banyak kerjaan sekaligus secara paralel bareng Claude.

**[23:10]** Kurang lebih itu semua materi dari saya. Saya sengaja nyisain waktu buat tanya jawab. Di sisi kanan dan kiri udah ada mikrofon, silakan kalau ada yang mau ditanyakan.

---

## Sesi Tanya Jawab Audiens

### Q1: Bagian tersulit waktu membangun Claude Code?
**[23:25] Audiens:** Hai Boris, makasih udah bikin Claude Code. Saya penasaran, bagian implementasi apa yang paling sulit buat kamu waktu membangun tool ini?

**[23:55] Boris:** Sebenarnya ada banyak bagian yang rumit, tapi salah satu yang paling menantang adalah gimana caranya bikin eksekusi perintah bash tetap aman. Bash itu dari sananya cukup berbahaya dan bisa mengubah state sistem dengan cara yang nggak terduga. Tapi di sisi lain, kalau sebagai engineer kita dipaksa menyetujui setiap perintah bash satu per satu secara manual, itu bakal ngeselin banget dan kita nggak bakal bisa produktif karena kerjaannya cuma mencet approve terus. Mencari jalan tengah yang aman sekaligus tetap jalan di berbagai macam bentuk codebase orang, mengingat nggak semua orang ngejalanin kodenya di dalam container Docker, itu lumayan pelik. Solusi yang akhirnya kami pakai terdiri dari beberapa lapis: ada daftar perintah yang dikategorikan murni *read-only*, lalu kami jalankan *static analysis* buat ngecek perintah mana aja yang tetap aman kalau digabung berurutan, ditambah sistem permission bertingkat yang cukup kompleks supaya pengguna bisa mengatur allowlist dan blocklist perintah di berbagai level.

### Q2: Dukungan multimodal / gambar di terminal?
**[24:48] Audiens:** Hai Boris. Tadi kamu sempat nyebut soal ngasih gambar ke Claude Code, jadi saya penasaran apakah memang ada fitur multimodal yang selama ini belum saya tahu? Caranya cukup nunjukin path file gambar di komputer atau gimana?

**[25:03] Boris:** Iya, Claude Code itu udah mendukung multimodal penuh sejak awal rilis. Cuma karena bentuknya di dalam terminal, fiturnya jadi agak tersembunyi. Kalian bisa langsung tarik (*drag and drop*) file gambar ke dalam terminal dan itu langsung jalan. Kasih alamat file path-nya juga jalan. Langsung *copy and paste* gambar dari clipboard juga bisa. Saya sendiri sering banget pakai cara ini kalau lagi pegang gambar mockup UI: tinggal *drag and drop* mockup-nya ke terminal, suruh Claude bikin implementasinya, kasih dia server Puppeteer supaya bisa ngecek dan iterasi sendiri, dan semuanya jalan otomatis.

### Q3: Kenapa bikin CLI, bukannya IDE?
**[25:34] Audiens:** Hai, kenapa kalian memilih bikin tool berbasis CLI ketimbang bikin IDE sendiri?

**[25:40] Boris:** Pertanyaan bagus. Menurut saya ada dua alasan utama. Pertama, proyek ini berawal dari kebutuhan internal di Anthropic, dan orang-orang di Anthropic pakai IDE yang campur aduk banget. Ada yang pakai VS Code, ada yang pakai Zed, Xcode, Vim, sampai Emacs. Susah banget bikin satu produk yang cocok buat semua editor itu, jadi terminal adalah titik temu yang bisa dipakai semua orang. Alasan kedua, di dalam Anthropic kami melihat langsung dari dekat seberapa cepat kemampuan model AI berkembang. Menurut saya ada kemungkinan besar di akhir tahun nanti orang-orang udah mulai jarang pakai IDE lagi. Jadi kami pengen bersiap menghadapi masa depan tersebut dan menghindari investasi berlebihan di lapisan UI atau antarmuka tambahan di atasnya, karena melihat laju perkembangan model sekarang, pekerjaan UI semacam itu bisa jadi sebentar lagi udah nggak terlalu dibutuhkan.

### Q4: Pemakaian Claude Code untuk modeling & riset Machine Learning?
**[26:25] Audiens:** Seberapa jauh kalian pakai Claude Code untuk kerjaan machine learning modeling atau semacam pengalaman AutoML gitu? Penasaran gimana pengalamannya sejauh ini.

**[26:41] Boris:** Oke, pertanyaannya seberapa banyak kami memakai Claude Code untuk machine learning dan modeling ya? Kami pakai banyak banget buat urusan ini. Baik engineer maupun researcher di Anthropic pakai Claude Code setiap hari. Kalau nggak salah sekitar 80% staf teknikal di Anthropic pakai Claude Code tiap harinya, dan mudah-mudahan itu kerasa dari kualitas produknya karena kami bener-bener memakainya sendiri (*dogfooding*) setiap hari. Itu termasuk para researcher kami yang memanfaatkan fitur seperti *notebook tool* di Claude Code buat mengedit sekaligus menjalankan Jupyter Notebook.

**[27:09] Audiens:** Oke, keren banget. Terima kasih.
**[27:12] Boris:** Sip, kayaknya segitu aja waktunya. Terima kasih semuanya!
