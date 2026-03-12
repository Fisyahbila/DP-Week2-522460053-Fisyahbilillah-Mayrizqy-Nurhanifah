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