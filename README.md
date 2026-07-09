# -WCAG-AA-talablariga-mos-dizayn
1 va 2. Matn va fon kontrast nisbati (Contrast Ratio)
Ko'rish qobiliyati zaif yoki yorug'lik past joyda saytdan foydalanayotgan odamlar matnni qiynalmasdan o'qiy olishlari kerak.

Standart matn uchun (4.5:1): Oddiy matnlar (18px dan kichik yoki qalin bo'lmagan matnlar) uchun fon va matn rangi o'rtasidagi kontrast nisbati kamida 4.5:1 bo'lishi shart.

Katta matn uchun (3:1): Katta matnlar (18px/14pt dan katta va qalin bold matnlar yoki 24px/18pt dan katta oddiy matnlar) ko'zga tez tashlangani sababli, ular uchun minimal kontrast nisbati 3:1 bo'lishi yetarli.

3. Rangni yagona ma'lumot manbai sifatida ishlatmaslik
Rang ko'rligi (daltonizm) bor insonlar ranglarni ajrata olmasligi mumkin. Shuning uchun faqat rang orqali biror muhim ma'lumotni (masalan, xatolik yoki muvaffaqiyatni) bildirish noto'g'ri.

Noto'g'ri: Input xato to'ldirilganda uning chetini shunchaki qizil qilish.

To'g'ri: Qizil rang bilan birga xatolik matnini yozish yoki ikonka (belgi) qo'shish.

4. Ko'rinadigan fokus indikatori (Visible Focus Indicator)
Klaviaturadan foydalanuvchilar Tab tugmasini bosganda sahifaning qayerida turganini vizual tarzda ko'rib turishi shart. outline: none yoki outline: 0 qilib fokus chizig'ini butunlay o'chirib tashlash eng katta xatolardan biridir. Foydalanuvchi adashib ketmasligi uchun har bir tugma, havola va input elementida fokus yorqin va aniq ko'rinishi kerak.

5. prefers-reduced-motion media so'rovi
Ayrim foydalanuvchilarda kuchli animatsiyalar va harakatlar tufayli bosh aylanishi yoki ko'ngil aynishi (vestibulyar apparat kasalliklari) kuzatilishi mumkin.

Agar foydalanuvchi o'z qurilmasi (Windows/MacOS/Android) sozlamalarida "Harakatlarni kamaytirish" (Reduce motion) funksiyasini yoqqan bo'lsa, ushbu CSS media so'rovi buni aniqlaydi va saytdagi barcha og'ir animatsiyalarni o'chiradi yoki sekinlashtiradi.

To'liq CSS va HTML namunasi:
Aytib o'tilgan barcha talablar (to'g'ri kontrast, rangga tayanmaslik, fokus va animatsiyani cheklash) amalda ko'rsatilgan:

HTML
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>WCAG Standartlari Namunasi</title>
  <style>
    body {
      font-family: sans-serif;
      /* 1. Kontrast: To'q kulrang (#222) oq fonda 15.6:1 kontrast beradi (4.5:1 dan ancha yuqori) */
      color: #222222;
      background-color: #ffffff;
      padding: 20px;
    }

    /* 2. Katta matn uchun kamida 3:1 kontrast (Bu ko'k rang oq fonda 4.5:1 kontrast beradi) */
    h1 {
      font-size: 24px;
      color: #0056b3; 
    }

    /* Form uslublari */
    .form-group {
      margin-bottom: 15px;
    }
    
    input {
      padding: 8px;
      border: 2px solid #767676;
      border-radius: 4px;
    }

    /* 4. Barcha interaktiv elementlarda ko'rinadigan aniq fokus indikatori */
    input:focus-visible, 
    button:focus-visible {
      outline: 3px solid #0056b3;
      outline-offset: 2px;
    }

    /* 3. Rangga tayanmaslik: Xatolik faqat qizil chegara bilan emas, balki ikonka va matn bilan ham ko'rsatilgan */
    .input-error {
      border-color: #d32f2f; /* Qizil chegara */
    }
    .error-message {
      color: #d32f2f;
      font-size: 14px;
      margin-top: 5px;
      display: flex;
      align-items: center;
      gap: 5px;
    }

    /* Saytdagi umumiy silliq o'tish animatsiyasi */
    .animated-box {
      width: 100px;
      height: 100px;
      background-color: #0056b3;
      transition: transform 0.5s ease-in-out;
    }
    .animated-box:hover {
      transform: scale(1.5) rotate(45deg);
    }

    /* 5. prefers-reduced-motion: Foydalanuvchi animatsiyani cheklagan bo'lsa, uni o'chirish */
    @media (prefers-reduced-motion: reduce) {
      .animated-box {
        transition: none !important;
      }
      .animated-box:hover {
        transform: none !important; /* Animatsiyani butunlay to'xtatish */
      }
      
      /* Agar saytda silliq skroll (smooth scroll) bo'lsa uni ham oddiy holatga keltirish */
      html {
        scroll-behavior: auto !important;
      }
    }
  </style>
</head>
<body>

  <h1>WCAG Standartlari bo'yicha Forma</h1>

  <div class="form-group">
    <label Lik="email">Elektron pochta:</label><br>
    <input type="email" id="email" class="input-error" aria-invalid="true" aria-describedby="email-error-msg" value="not-an-email">
    
    <div id="email-error-msg" class="error-message">
      <span aria-hidden="true">⚠️</span> 
      Xatolik: Iltimos, to'g'ri elektron pochta manzili kiriting.
    </div>
  </div>

  <button type="submit">Yuborish</button>

  <hr>

  <h2>Animatsiya testi (Sichqonchani ustiga olib keling)</h2>
  <div class="animated-box"></div>
  Forma elementlarini hamma uchun tushunarli va qulay (accessible) qilish nafaqat qonun-qoidalar, balki foydalanuvchi tajribasini (UX) yaxshilashning eng asosiy shartidir. Kelgan 6 ta qoidani amaliy jihatdan ko'rib chiqamiz:

1. label va inputni for/id orqali bog'lash
Ekran o'quvchi dastur foydalanuvchi inputga kelganda aynan nima kiritish kerakligini bilishi uchun label va input bir-biriga chambarchas bog'langan bo'lishi shart. Bunda labelning for atributi qiymati inputning id qiymati bilan bir xil bo'lishi kerak.

2. Majburiy maydonlar (aria-required="true")
HTML5 ning standart required atributidan tashqari, aria-required="true" atributini qo'shish ekran o'quvchi dasturlarga ushbu maydonni to'ldirish shart ekanligini aniqroq yetkazadi.

3. Xato xabarlarini aria-describedby orqali bog'lash
Input noto'g'ri to'ldirilganda chiquvchi xato matnini input bilan bog'lash kerak. aria-describedby atributiga xato matni yozilgan blokning idsi beriladi. Shunda foydalanuvchi inputga fokuslanganda xatolikni ham eshitadi.

4. Muvaffaqiyatli yuborilganda aria-live xabar
Forma muvaffaqiyatli yuborilganda sahifa qayta yuklanmasa (AJAX orqali bo'lsa), paydo bo'lgan "Forma muvaffaqiyatli yuborildi!" degan matnli blokda aria-live="polite" bo'lishi kerak. Bu foydalanuvchiga muvaffaqiyat haqida darhol ovozli xabar beradi.

5. fieldset va legend guruhlash uchun
Bir nechta bir-biriga bog'liq elementlar (masalan, jinsni tanlash uchun bir nechta radio tugmalar yoki qiziqishlarni tanlash uchun checkboxlar) bitta umumiy guruhga olinishi kerak:

<fieldset>: Guruhni o'rab turadi.

<legend>: Shu guruhning umumiy sarlavhasi (savoli) hisoblanadi.

6. autocomplete atributlari
Foydalanuvchilar o'z ma'lumotlarini (ism, pochta, telefon) qayta-qayta yozaverib charchamasliklari va brauzer ularga avtomatik to'ldirishni taklif qilishi uchun autocomplete atributidan to'g'ri foydalanish shart (masalan: autocomplete="given-name", autocomplete="email").

Mukammal To'ldirilgan HTML va JavaScript Kodu
Ushbu namunada yuqoridagi barcha 6 ta qoida amalda to'liq qo'llanilgan:

HTML
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Aksessibilliti talablariga mos Forma</title>
  <style>
    body { font-family: sans-serif; max-width: 400px; margin: 20px auto; }
    .form-group { margin-bottom: 20px; }
    .error-text { color: #d32f2f; font-size: 14px; margin-top: 5px; display: none; }
    .input-error { border: 2px solid #d32f2f; }
    .success-alert { background: #e8f5e9; color: #2e7d32; padding: 10px; border-radius: 4px; margin-bottom: 20px; display: none; }
    label { font-weight: bold; }
    fieldset { border: 1px solid #ccc; padding: 10px 20px; border-radius: 4px; }
  </style>
</head>
<body>

  <div id="form-status" class="success-alert" aria-live="polite"></div>

  <form id="accessible-form" novalidate>
    
    <div class="form-group">
      <label for="user-name">Ismingiz:</label>
      <input type="text" id="user-name" name="username" autocomplete="given-name">
    </div>

    <div class="form-group">
      <label for="user-email">Elektron pochta (Majburiy):</label>
      <input type="email" id="user-email" name="email" autocomplete="email" aria-required="true">
      <div id="email-error" class="error-text">⚠️ Xatolik: Iltimos, to'g'ri elektron pochta manzili kiriting.</div>
    </div>

    <fieldset class="form-group">
      <legend>Sizga qaysi dasturlash tili ko'proq yoqadi?</legend>
      
      <div>
        <input type="radio" id="lang-js" name="fav-lang" value="JavaScript">
        <label for="lang-js">JavaScript</label>
      </div>
      
      <div>
        <input type="radio" id="lang-py" name="fav-lang" value="Python">
        <label for="lang-py">Python</label>
      </div>
    </fieldset>

    <button type="submit">Formani yuborish</button>
  </form>

  <script>
    const form = document.getElementById('accessible-form');
    const emailInput = document.getElementById('user-email');
    const emailError = document.getElementById('email-error');
    const formStatus = document.getElementById('form-status');

    form.addEventListener('submit', function(event) {
      event.preventDefault(); // Sahifa qayta yuklanishini to'xtatamiz
      
      // Oddiy email tekshirish (Validatsiya)
      const emailValue = emailInput.value.trim();
      const isEmailValid = emailValue.includes('@') && emailValue.includes('.');

      if (!isEmailValid) {
        // 3. Xatolik bo'lsa input va xato matnini ARIA orqali bog'laymiz
        emailInput.classList.add('input-error');
        emailInput.setAttribute('aria-invalid', 'true');
        emailInput.setAttribute('aria-describedby', 'email-error');
        emailError.style.display = 'block';
        emailInput.focus(); // Foydalanuvchi diqqatini xatoga qaratamiz
      } else {
        // Xatoliklarni tozalash
        emailInput.classList.remove('input-error');
        emailInput.removeAttribute('aria-invalid');
        emailInput.removeAttribute('aria-describedby');
        emailError.style.display = 'none';

        // 4. Muvaffaqiyatli yuborilgan xabarni aria-live blokiga yozamiz
        formStatus.textContent = "✓ Rahmat! Ma'lumotlaringiz muvaffaqiyatli qabul qilindi.";
        formStatus.style.display = 'block';
        form.reset(); // Formani tozalash
      }
    });
  </script>
</body>
</html>

</body>
</html>
