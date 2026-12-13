# P01 — DormFlow: Talabalar yotoqxonasini boshqarish portali

## Muammo tavsifi
Talabalar yotoqxonasiga ariza topshirish, hujjatlarni tekshirish va xonalarga joylashtirish jarayonida o‘rinlar hisobini qo‘lda yuritish xatoliklarga va bitta xonaga sig‘imidan ortiq talaba joylashtirib qo‘yish (overbooking) holatlariga olib keladi.

## Asosiy biznes qoida
**Xona sig‘imini nazorat qilish (Room Capacity Rule):**
- Har bir xonaning maksimal sig‘imi (`cap`, standart 4 o‘rin) mavjud.
- Admin arizani tasdiqlayotganda faqat bo‘sh o‘rni bor xonalargina ro‘yxatda ko‘rinadi.
- Xonadagi barcha o‘rinlar band bo‘lganda, tizim xonani avtomatik **"To‘lgan"** holatiga o‘tkazadi va unga yangi talaba joylashtirishni **rad etadi**.

## Ishga tushirish tartibi
1. Repozitoriyni kompyuterga yuklab oling yoki ZIP shaklida oching.
2. Loyiha papkasidagi `index.html` faylini istalgan zamonaviy brauzerda (Chrome, Edge) ikki marta bosib oching.
3. **Sinov uchun kirish ma'lumotlari:**
   - **Admin login:** `admin` | **Parol:** `admin123` (yoki tizimdagi joriy parol)
   - **Talaba login:** `talaba` | **Parol:** `talaba123`