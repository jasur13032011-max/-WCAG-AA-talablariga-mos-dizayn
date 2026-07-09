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

</body>
</html>
