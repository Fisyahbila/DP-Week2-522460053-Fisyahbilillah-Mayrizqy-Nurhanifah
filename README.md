Design Pattern - Week 2 - Task 2

Core Loop Design
Game kali ini terinspirasi dari Balatro.
Player menarik beberapa kartu dari deck dan sistem menghitung score berdasarkan kartu yang didapat.
Player juga dapat membeli infusion dari shop untuk memodifikasi score ronde berikutnya.

Core Loop
Core loop dari game ini berisi:
1. System shuffle deck
2. Player draws a hand of cards
3. System calculates base score using scoring rule
4. Infusion chain modifies the score
5. Reward or result is applied
6. Shop phase allows player to buy infusion
7. Next round starts
Loop ini berulang selama 3 ronde permainan.

Invariant Identification
Berikut merupakan urutan invariant structure dari game:
1. Draw cards
2. Calculate base score
3. Apply infusion modifiers
4. Apply reward or result
5. Shop phase
6. Next round
Urutan di atas tidak boleh berubah.
Jika urutannya berubah, logika permainan akan berubah atau bisa juga rusak.

Mutable Elements
Beberapa elemen dalam game ini bersifat mutable, karena mutable sendiri memiliki arti dapat berubah tanpa mengubah struktur loop.
1. Scoring formula
    Cara memnghitung score dapat berubah. Misalnya dari penjumlahan nilai kartu menjadi kombinasi kartu tertentu.
2. Infusion effect
    Jenis infusion di game ini berbeda, yaitu:
    FlatEnhancer (+10 score) dam MultiAmplifier (score x2)
    Infusion baru dapat ditambah tanpa merubah urutan loop.
3. Shop Inventory
    Item yang muncul di shop dapat berubah. Misalnya menambah infusion baru atau mengubah harga item.
4. Deck composition
    Jumlah kartu atau jenis kartu dalam deck dapat dimodifikasi tanpa mempengaruhi struktur core loop.
Elemen-elemen di atas mutable karena hanya mempengaruhi perilaku sistem, bukan urutan fase permainan.


Reflection

Invariant sturcture dari game ini adalah urutan fase yang dikontrol oleh RunSession.
Dalam setiap ronde permainan, sistem selalu menjalankan langkahnya secara berurutan, seperti: draw cards, calculate base score, apply infusion modifiers, dan shop phase sebelum ronde berikutnya dimulai. Urutani ni merupakan struktur utama dari gameplay dan tidak boleh diubah. Jika urutannya berubah, logika permainan berubah atau bisa juga rusak dan jadi tidak konsisten. Misalnya, jika infusion diterapkan sebelum base score dihitung, maka modifier tidak memiliki nilai dasar untuk dimodifikasi. Sama halnya dengan shop phase jika muncul sebelum proses scoring selesai, player dapat upgrade tanpa mengetahui hasil ronde yang sedang berjalan.

Beberapa bagian dari sistem bersifat mutable. Contohnya scoring formula, jenis infusion, dan isi shop. Scoring formula dapat diubah dari penjumlahan nilai dan kartu menjadi sistem kombinasi kartu tertentu. Jenis infusion juga dapat ditambah, misalnya modifier baru yang memberikan bonus score atau multiplier tambahan. Shop inventory juga bisa berubah, seperti harga dan jenis item yang ditawarkan.
Elemen-elemen di atas dianggap mutable karena perubahan pada bagian tadi tidak mengubah struktur loop permainan.

Kalau mau menambah fitur baru, perubahan umumnya ada pada class tanpa mengubah RunSession. Contohnya saat mau menambah jenis infusion baru, hanya membuat implementasi baru dari interface infusion yang sudah ada. Kalau ingi merubah cara perhitungan score, perubahan tinggal dilakukan di class ScoringSystem. 
Dengan cara ini RunSession tetap berfungsi sebagai controller dari loop permainan tanpa mengetahui detail implementasi setiap mekanik.

Kalau urutan loop diubah, beberapa bagian sistem tidak akan berfungsi dengan baik. Contohnya scoring dilakukan setelah shop phase, maka reward yang diperoleh player tidak akan akurat. jaidnya, memisahkan invariant structure dan mutable mechanics sangat penting dalam perancangan. Hal ini membuat sistem lebih stabil, mudah dikembangkan, dan meminimalkan risiko bug saat ada fitur baru yang ditambah.