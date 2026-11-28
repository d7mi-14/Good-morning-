
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>رسالة إلى إسراء ❤️</title>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;500;600;700&display=swap');

    :root {
      --burgundy: #641d32;
      --dark-burgundy: #3b101f;
      --wine: #812b43;
      --cream: #f5ead5;
      --gold: #c9a45c;
      --dark-gold: #96713a;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      background:
        radial-gradient(ellipse at 50% 35%, #652c3c 0%, #321522 55%, #190c13 100%);
      font-family: 'Cairo', sans-serif;
      color: var(--cream);
    }

    .glow {
      position: fixed;
      width: 350px;
      height: 350px;
      border-radius: 50%;
      background: rgba(165, 75, 91, 0.13);
      filter: blur(85px);
      pointer-events: none;
    }

    .glow.one {
      top: -100px;
      right: -100px;
    }

    .glow.two {
      bottom: -130px;
      left: -100px;
    }

    .scene {
      width: 100%;
      max-width: 500px;
      min-height: 100vh;
      padding: 25px 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      position: relative;
      z-index: 1;
    }

    h1 {
      font-family: 'Amiri', serif;
      font-size: clamp(32px, 8vw, 45px);
      color: var(--cream);
      margin: 0 0 8px;
      font-weight: 700;
      text-shadow: 0 3px 20px rgba(0,0,0,.25);
    }

    .subtitle {
      font-size: 13px;
      color: #e4cbb9;
      margin-bottom: 65px;
      line-height: 2;
    }

    .envelope-area {
      position: relative;
      width: min(320px, 85vw);
      height: 220px;
      perspective: 1000px;
      cursor: pointer;
      -webkit-tap-highlight-color: transparent;
    }

    .envelope {
      position: absolute;
      bottom: 0;
      width: 100%;
      height: 175px;
      background: linear-gradient(145deg, #812b43, #51172b);
      border-radius: 5px 5px 12px 12px;
      box-shadow:
        0 25px 55px rgba(0,0,0,.4),
        inset 0 1px 1px rgba(255,255,255,.15);
      z-index: 3;
    }

    .envelope::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(35deg, transparent 49.5%, rgba(35,5,17,.22) 50%, transparent 51%);
      border-radius: inherit;
    }

    .front-left,
    .front-right,
    .front-bottom {
      position: absolute;
      inset: 0;
      pointer-events: none;
    }

    .front-left {
      background: linear-gradient(135deg, #72243b, #5b192f);
      clip-path: polygon(0 0, 51% 52%, 0 100%);
      z-index: 4;
    }

    .front-right {
      background: linear-gradient(225deg, #842d46, #641d34);
      clip-path: polygon(100% 0, 49% 52%, 100% 100%);
      z-index: 4;
    }

    .front-bottom {
      background: linear-gradient(0deg, #4a1427, #71243c);
      clip-path: polygon(0 100%, 50% 48%, 100% 100%);
      z-index: 5;
    }

    .flap {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 110px;
      background: linear-gradient(160deg, #91364e, #651c34);
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      transform-origin: top;
      transition: transform 1s ease;
      z-index: 6;
      filter: drop-shadow(0 5px 5px rgba(0,0,0,.18));
    }

    .wax-seal {
      position: absolute;
      width: 55px;
      height: 55px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 30%, #e0c17c, #ad813e 70%, #775326);
      border: 2px solid #e6cc91;
      box-shadow:
        0 4px 12px rgba(0,0,0,.35),
        inset 0 2px 5px rgba(255,255,255,.35);
      left: 50%;
      top: 77px;
      transform: translateX(-50%);
      z-index: 8;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #512137;
      font-family: 'Amiri', serif;
      font-size: 17px;
      font-weight: bold;
      letter-spacing: -2px;
      transition: opacity .5s ease, transform .7s ease;
    }

    .ribbon {
      position: absolute;
      top: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 13px;
      height: 100%;
      background: linear-gradient(90deg, #b18b4b, #f1d99c, #b18b4b);
      z-index: 7;
      transition: transform 1s ease, opacity .5s ease;
      transform-origin: top;
    }

    .ribbon::after {
      content: "";
      position: absolute;
      bottom: -7px;
      left: -8px;
      width: 28px;
      height: 28px;
      border: 3px solid #d5b875;
      border-radius: 50%;
      background: transparent;
    }

    .letter {
      position: absolute;
      bottom: 25px;
      left: 5%;
      width: 90%;
      min-height: 270px;
      padding: 28px 20px;
      background: linear-gradient(145deg, #fff8e9, #ead9bd);
      color: #542537;
      border: 1px solid rgba(201,164,92,.7);
      border-radius: 5px;
      box-shadow: 0 12px 35px rgba(0,0,0,.25);
      z-index: 2;
      opacity: 0;
      transform: translateY(0) scale(.92);
      transition:
        transform 1.4s cubic-bezier(.2,.8,.2,1),
        opacity .8s ease;
      pointer-events: none;
    }

    .letter::before {
      content: "";
      position: absolute;
      inset: 8px;
      border: 1px solid rgba(150,113,58,.35);
      pointer-events: none;
    }

    .letter h2 {
      font-family: 'Amiri', serif;
      font-size: 23px;
      margin: 0 0 18px;
      color: #762c42;
    }

    .message {
      font-family: 'Amiri', serif;
      font-size: 21px;
      line-height: 2.1;
      color: #542537;
      margin: 0;
    }

    .signature {
      margin-top: 20px;
      font-family: 'Amiri', serif;
      font-size: 18px;
      color: #8a344b;
    }

    .opened .flap {
      transform: rotateX(180deg);
      z-index: 1;
    }

    .opened .wax-seal {
      opacity: 0;
      transform: translateX(-50%) scale(.3) rotate(30deg);
    }

    .opened .ribbon {
      transform: translate(-50%, 210px) rotate(12deg);
      opacity: 0;
    }

    .opened .letter {
      opacity: 1;
      transform: translateY(-245px) scale(1);
      pointer-events: auto;
      transition-delay: .65s;
    }

    .opened .envelope {
      transition: transform 1s ease;
    }

    .hint {
      margin-top: 45px;
      color: #d9bfae;
      font-size: 13px;
      transition: opacity .5s ease;
    }

    .opened ~ .hint {
      opacity: 0;
    }

    .bottom-note {
      position: fixed;
      bottom: 18px;
      color: rgba(245,234,213,.45);
      font-size: 11px;
      letter-spacing: 1px;
    }

    .sparkle {
      position: absolute;
      color: #d8b979;
      opacity: .7;
      animation: twinkle 3s infinite ease-in-out;
      pointer-events: none;
    }

    .s1 { top: 20%; right: 12%; font-size: 19px; }
    .s2 { top: 35%; left: 10%; font-size: 14px; animation-delay: 1s; }
    .s3 { bottom: 20%; right: 15%; font-size: 13px; animation-delay: 2s; }
    .s4 { bottom: 30%; left: 13%; font-size: 20px; animation-delay: .5s; }

    @keyframes twinkle {
      0%, 100% { opacity: .25; transform: scale(.8); }
      50% { opacity: .9; transform: scale(1.2); }
    }

    @media (max-height: 650px) {
      .scene { transform: scale(.82); }
    }

    @media (max-width: 380px) {
      .letter { padding: 25px 15px; }
      .message { font-size: 19px; }
    }
  </style>
</head>

<body>
  <div class="glow one"></div>
  <div class="glow two"></div>

  <span class="sparkle s1">✦</span>
  <span class="sparkle s2">✧</span>
  <span class="sparkle s3">✦</span>
  <span class="sparkle s4">✧</span>

  <main class="scene">
    <h1>صباح الخير يا إسرائي</h1>

    <p class="subtitle">
      وصلت لك رسالة صغيرة من شخص يحبك…
      <br>
      اضغطي على الظرف وافتحيها
    </p>

    <div class="envelope-area" id="envelopeArea" onclick="openLetter()">

      <div class="letter" id="letter">
        <h2>إلى أجمل إسراء ❤️</h2>

        <p class="message">
          صباح الخير يا اول من سكن قلبي و اخر منتهى غرامي
          <br>
          يا اجمل اقداري و يا من له في خافقي حب ما تغيره الايام
        </p>

        <div class="signature">
          من عبدالرحمن، بكل الحب ❤️
        </div>
      </div>

      <div class="envelope">
        <div class="flap"></div>
        <div class="ribbon"></div>
        <div class="front-left"></div>
        <div class="front-right"></div>
        <div class="front-bottom"></div>
        <div class="wax-seal">A & E</div>
      </div>

    </div>

    <p class="hint" id="hint">
      اضغطي هنا لتكتشفي ما بداخل الظرف ✨
    </p>
  </main>

  <div class="bottom-note">
    MADE WITH LOVE · A ❤️ E
  </div>

  <script>
    let isOpened = false;

    function openLetter() {
      if (isOpened) return;

      isOpened = true;

      document
        .getElementById('envelopeArea')
        .classList.add('opened');

      document.getElementById('hint').textContent =
        'هذه الرسالة لكِ وحدكِ ❤️';
    }
  </script>
</body>
</html>
