# Orzu ilovam uchun ma'lumotlar bazasi tanlash

**1. Orzu ilovam:**
Mening orzu ilovam — bu onlayn kitob do'koni va ijara tizimi bo'lib, unda foydalanuvchilar, kitoblar katalogi, buyurtmalar va to'lovlar haqidagi ma'lumotlar saqlanadi.

**2. Qaror (4 mezon bo'yicha):**
* **Bog'lanish bormi?** Ha, foydalanuvchilar, ularning buyurtmalari va kitoblar o'rtasida kuchli va aniq bog'lanishlar bor.
* **Shakli qat'iymi?** Ha, har bir kitobning nomi, muallifi, narxi va har bir foydalanuvchining ismi, telefoni kabi ma'lumotlar qat'iy bir xil shaklda bo'lishi kerak.
* **Xato zarar keltiradimi?** Ha, moliyaviy to'lovlar va buyurtmalar bilan ishlagani uchun ma'lumotlarda xato ketishi yoki yo'qolishi katta zarar keltiradi.
* **Hajmi qanday?** Dastlabki bosqichda o'rtacha hajmda bo'lib, foydalanuvchilar soni oshishi bilan asta-sekin kengayib boradi.
* **Xulosa:** SQL (masalan, PostgreSQL).

**3. SQL jadvallar strukturasi:**
* `users` (id, full_name, phone, email)
* `orders` (id, user_id, book_title, total_price, order_date)

*(Bu yerda `orders` jadvalidagi `user_id` ustuni `users` jadvalidagi `id` ustuni bilan bog'langan).*

**4. postgresql.org sayti haqida:**
postgresql.org bosh sahifasida fil rasmidan tashqari, "The World's Most Advanced Open Source Relational Database" (Dunyodagi eng ilg'or ochiq kodli relyatsion ma'lumotlar bazasi) shiori, "Download" (Yuklab olish) tugmasi hamda dasturning yangi versiyalari va so'nggi yangiliklari ro'yxatini ko'rdim.