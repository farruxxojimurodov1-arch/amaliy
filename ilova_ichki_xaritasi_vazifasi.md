# O'z ilovamning ichki xaritasi

**1. Sevimli ilova va undagi ma'lumotlar:**
Mening sevimli ilovam — **onlayn mebel do'koni**, unda foydalanuvchilar, mebel mahsulotlari va ularning bergan buyurtmalari haqidagi ma'lumotlar saqlanadi.

**2. 3 ta jadval:**

* `users(id, name, phone)`

* `products(id, title, price, category)`

* `orders(id, user_id, product_id, quantity, status)`

**3. Bog'lanishlar (vilka ⌁ va rozetka ◎):**

* **`orders` jadvalidagi `user_id` ustuni (vilka ⌁)** → **`users` jadvalidagi `id` ustuniga (rozetka ◎)** ulanadi (bitta foydalanuvchi ko'p buyurtma bera oladi, shuning uchun `user_id` ko'p tomondagi `orders` jadvalida joylashgan).

* **`orders` jadvalidagi `product_id` ustuni (vilka ⌁)** → **`products` jadvalidagi `id` ustuniga (rozetka ◎)** ulanadi (bitta mahsulot ko'p marta buyurtma qilinishi mumkin, shuning uchun `product_id` ko'p tomondagi `orders` jadvalida joylashgan).