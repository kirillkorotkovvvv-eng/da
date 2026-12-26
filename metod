<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3301</title>
<style>
  * { box-sizing: border-box; }

  body {
    margin: 0; min-height: 100vh;
    background: #ffffff;
    color: #333333;
    font-family: "Courier New", monospace;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    padding: 20px;
    overflow-x: hidden;
    position: relative;
  }

  .logo {
    display: block;
    margin: 0 auto 6px auto;
    z-index: 3;
    filter: drop-shadow(0 2px 4px rgba(0,0,0,.25));
  }

  .card {
    position: relative; z-index: 1;
    max-width: 660px; width: 100%;
    background: #ffffff;
    border: 1px solid #e5e5e5;
    border-radius: 10px;
    padding: 30px;
    box-shadow: 0 0 40px rgba(0,0,0,.08);
    text-align: center;
  }

  .card::before {
    content: "0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9";
    position: absolute; top: -12px; left: 20px; right: 20px;
    font-size: 10px; letter-spacing: 2px;
    color: #dc2626;
    opacity: .5;
    text-align: center;
  }

  p { line-height: 1.8; color: #555555; }

  .code {
    display: block;
    font-family: "Courier New", monospace;
    background: #f8f8f8;
    border: 1px solid #e5e5e5;
    border-left: 3px solid #dc2626;
    padding: 16px; border-radius: 6px;
    color: #dc2626;
    margin: 16px auto;
    word-break: break-word;
    font-size: 15px; letter-spacing: 1px; line-height: 1.7;
    text-align: center;
  }

  .multi {
    display: block;
    text-align: left;
    font-size: 14px;
    line-height: 2;
  }
  .multi span { color: #dc2626; font-weight: bold; }

  input {
    width: 100%; padding: 12px 14px; margin-top: 12px;
    border-radius: 6px;
    border: 1px solid #dc2626;
    background: #fff5f5;
    color: #b91c1c;
    font-size: 16px;
    font-family: "Courier New", monospace;
    text-align: center;
  }
  input::placeholder { color: #fca5a5; }
  input:focus {
    outline: none;
    border-color: #ff4d4d;
    box-shadow: 0 0 12px rgba(220,38,38,.35);
    background: #fff0f0;
  }

  button {
    margin-top: 12px; width: 100%; padding: 12px;
    border: 1px solid #dc2626;
    border-radius: 6px;
    background: #b91c1c;
    color: #fff;
    font-size: 15px; font-weight: bold;
    font-family: "Courier New", monospace;
    cursor: pointer; letter-spacing: 3px;
    transition: 0.2s;
  }
  button:hover {
    background: #dc2626;
    box-shadow: 0 0 14px rgba(220,38,38,.5);
  }
  button:active { background: #7f1d1d; }

  .msg {
    margin-top: 12px; font-size: 13px; min-height: 20px; letter-spacing: 1px;
    opacity: 0; transform: translateY(6px);
    transition: opacity .45s ease, transform .45s ease;
  }
  .msg.show { opacity: 1; transform: translateY(0); }
  .ok  { color: #16a34a; }
  .err { color: #dc2626; }
  .hidden { display: none; }

  @keyframes slideOut { to { opacity: 0; transform: translateY(-24px); } }
  @keyframes slideIn  { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: translateY(0); } }
  .leaving  { animation: slideOut .45s ease forwards; }
  .entering { animation: slideIn  .45s ease forwards; }

  .final-code { font-size: 20px; letter-spacing: 4px; color: #dc2626; }

  #taunt-wrap {
    position: fixed; inset: 0; pointer-events: none; z-index: 9999; overflow: hidden;
  }
  .taunt {
    position: absolute;
    font-family: "Courier New", monospace;
    font-weight: bold;
    white-space: nowrap;
    text-shadow: 0 0 10px currentColor;
    animation: tauntPop .5s ease forwards;
  }
  @keyframes tauntPop {
    from { opacity: 0; transform: scale(.4); }
    to   { opacity: 1; transform: scale(1); }
  }
  @keyframes rollDown {
    to { transform: translate(-50%, 12vh); opacity: 1; }
  }

  #blackout {
    position: fixed; inset: 0; background: #000;
    opacity: 0; pointer-events: none; z-index: 10000;
    transition: opacity 4s ease-in-out;
  }
  #blackout.on { opacity: 1; }
</style>
</head>
<body>

  <svg class="logo" width="220" height="120" viewBox="0 0 220 120" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <radialGradient id="bodyGrad" cx="35%" cy="30%" r="75%">
        <stop offset="0%" stop-color="#6b7280"/>
        <stop offset="45%" stop-color="#374151"/>
        <stop offset="100%" stop-color="#111827"/>
      </radialGradient>
      <radialGradient id="headGrad" cx="35%" cy="30%" r="75%">
        <stop offset="0%" stop-color="#9ca3af"/>
        <stop offset="50%" stop-color="#4b5563"/>
        <stop offset="100%" stop-color="#1f2937"/>
      </radialGradient>
      <radialGradient id="eyeGrad" cx="35%" cy="35%" r="65%">
        <stop offset="0%" stop-color="#ff6b6b"/>
        <stop offset="60%" stop-color="#dc2626"/>
        <stop offset="100%" stop-color="#7f1d1d"/>
      </radialGradient>
      <linearGradient id="legGrad" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="#9ca3af"/>
        <stop offset="40%" stop-color="#4b5563"/>
        <stop offset="100%" stop-color="#111827"/>
      </linearGradient>
      <filter id="shadow" x="-40%" y="-40%" width="180%" height="180%">
        <feDropShadow dx="0" dy="3" stdDeviation="3" flood-color="#000" flood-opacity=".35"/>
      </filter>
      <filter id="legShadow" x="-50%" y="-50%" width="200%" height="200%">
        <feDropShadow dx="0" dy="2" stdDeviation="2" flood-color="#000" flood-opacity=".45"/>
      </filter>
    </defs>

    <style>
      .leg { fill: none; stroke: url(#legGrad); stroke-width: 3; stroke-linecap: round; transform-origin: 110px 72px; }
      .leg-shine { fill: none; stroke: #e5e7eb; stroke-width: 0.8; stroke-linecap: round; opacity: .5; transform-origin: 110px 72px; }

      .leg-l1, .leg-shine.l1 { animation: hitL1 1.6s ease-in-out infinite; }
      .leg-l2, .leg-shine.l2 { animation: hitL2 1.8s ease-in-out infinite; }
      .leg-l3, .leg-shine.l3 { animation: hitL3 2.0s ease-in-out infinite; }
      .leg-l4, .leg-shine.l4 { animation: hitL4 2.2s ease-in-out infinite; }
      .leg-r1, .leg-shine.r1 { animation: hitR1 1.6s ease-in-out infinite; }
      .leg-r2, .leg-shine.r2 { animation: hitR2 1.8s ease-in-out infinite; }
      .leg-r3, .leg-shine.r3 { animation: hitR3 2.0s ease-in-out infinite; }
      .leg-r4, .leg-shine.r4 { animation: hitR4 2.2s ease-in-out infinite; }

      @keyframes hitL1 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(7deg)} }
      @keyframes hitL2 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(-6deg)} }
      @keyframes hitL3 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(6deg)} }
      @keyframes hitL4 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(-7deg)} }
      @keyframes hitR1 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(-7deg)} }
      @keyframes hitR2 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(6deg)} }
      @keyframes hitR3 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(-6deg)} }
      @keyframes hitR4 { 0%,60%,100%{transform:rotate(0)} 30%{transform:rotate(7deg)} }
    </style>

    <ellipse cx="110" cy="112" rx="38" ry="6" fill="#000" opacity=".18"/>

    <g filter="url(#legShadow)">
      <path class="leg leg-l1" d="M100 58 Q82 44 64 46"/>
      <path class="leg leg-l2" d="M98 66 Q78 60 58 64"/>
      <path class="leg leg-l3" d="M98 76 Q78 82 58 86"/>
      <path class="leg leg-l4" d="M100 86 Q82 98 66 102"/>
      <path class="leg leg-r1" d="M120 58 Q138 44 156 46"/>
      <path class="leg leg-r2" d="M122 66 Q142 60 162 64"/>
      <path class="leg leg-r3" d="M122 76 Q142 82 162 86"/>
      <path class="leg leg-r4" d="M120 86 Q138 98 154 102"/>
    </g>

    <g>
      <path class="leg-shine l1" d="M100 56 Q82 42 64 44"/>
      <path class="leg-shine l2" d="M98 64 Q78 58 58 62"/>
      <path class="leg-shine l3" d="M98 74 Q78 80 58 84"/>
      <path class="leg-shine l4" d="M100 84 Q82 96 66 100"/>
      <path class="leg-shine r1" d="M120 56 Q138 42 156 44"/>
      <path class="leg-shine r2" d="M122 64 Q142 58 162 62"/>
      <path class="leg-shine r3" d="M122 74 Q142 80 162 84"/>
      <path class="leg-shine r4" d="M120 84 Q138 96 154 100"/>
    </g>

    <ellipse cx="110" cy="78" rx="16" ry="22" fill="url(#bodyGrad)" stroke="#111827" stroke-width="1.5" filter="url(#shadow)"/>
    <ellipse cx="104" cy="68" rx="5" ry="8" fill="#ffffff" opacity=".18"/>

    <ellipse cx="110" cy="54" rx="11" ry="10" fill="url(#headGrad)" stroke="#111827" stroke-width="1.5"/>
    <ellipse cx="106" cy="50" rx="3" ry="4" fill="#ffffff" opacity=".22"/>

    <circle cx="105" cy="52" r="2.8" fill="url(#eyeGrad)"/>
    <circle cx="115" cy="52" r="2.8" fill="url(#eyeGrad)"/>
    <circle cx="104" cy="51" r="1" fill="#fff"/>
    <circle cx="114" cy="51" r="1" fill="#fff"/>
    <circle cx="101" cy="56" r="1.3" fill="url(#eyeGrad)"/>
    <circle cx="119" cy="56" r="1.3" fill="url(#eyeGrad)"/>

    <path d="M107 46 Q106 42 108 40" stroke="#111827" stroke-width="1.5" fill="none"/>
    <path d="M113 46 Q114 42 112 40" stroke="#111827" stroke-width="1.5" fill="none"/>

    <line x1="110" y1="66" x2="110" y2="98" stroke="#9ca3af" stroke-width="1" opacity=".45"/>
    <path d="M104 72 Q110 76 116 72" stroke="#9ca3af" stroke-width="1" fill="none" opacity=".45"/>
    <path d="M104 82 Q110 86 116 82" stroke="#9ca3af" stroke-width="1" fill="none" opacity=".45"/>
  </svg>

<div class="card">

  <div id="lvl1">
    <div class="code">Меня все любят, но когда меня нет — скучают. Кто я?</div>
    <input id="a1" placeholder="..."><button onclick="check(1)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m1"></div>
  </div>

  <div id="lvl2" class="hidden">
    <div class="code">Я иду, но никогда не прихожу. Что это?</div>
    <input id="a2" placeholder="..."><button onclick="check(2)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m2"></div>
  </div>

  <div id="lvl3" class="hidden">
    <div class="code">У меня есть города, но нет домов. Есть горы, но нет деревьев. Есть вода, но нет рыбы. Что это?</div>
    <input id="a3" placeholder="..."><button onclick="check(3)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m3"></div>
  </div>

  <div id="lvl4" class="hidden">
    <div class="code">Чем больше из меня берут, тем больше я становлюсь. Что это?</div>
    <input id="a4" placeholder="..."><button onclick="check(4)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m4"></div>
  </div>

  <div id="lvl5" class="hidden">
    <div class="code">Я не имею рук, но могу стучать. Кто я?</div>
    <input id="a5" placeholder="..."><button onclick="check(5)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m5"></div>
  </div>

  <div id="lvl6" class="hidden">
    <div class="code">Я говорю, но не имею рта. Что это?</div>
    <input id="a6" placeholder="..."><button onclick="check(6)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m6"></div>
  </div>

  <div id="lvl7" class="hidden">
    <div class="code">Меня можно поймать, но нельзя бросить. Что это?</div>
    <input id="a7" placeholder="..."><button onclick="check(7)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m7"></div>
  </div>

  <div id="lvl8" class="hidden">
    <div class="code">Я есть у всех, но меня никто не видит. Что это?</div>
    <input id="a8" placeholder="..."><button onclick="check(8)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m8"></div>
  </div>

  <div id="lvl9" class="hidden">
    <div class="code">Я могу быть твёрдым, жидким и газообразным. Что это?</div>
    <input id="a9" placeholder="..."><button onclick="check(9)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m9"></div>
  </div>

  <div id="lvl10" class="hidden">
    <div class="code">У меня есть руки, но я не могу хлопать. Кто я?</div>
    <input id="a10" placeholder="..."><button onclick="check(10)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m10"></div>
  </div>

  <div id="lvl11" class="hidden">
    <div class="code">Я лечу, но у меня нет крыльев. Что это?</div>
    <input id="a11" placeholder="..."><button onclick="check(11)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m11"></div>
  </div>

  <div id="lvl12" class="hidden">
    <div class="code">Я могу быть в небе, но не имею крыльев. Что это?</div>
    <input id="a12" placeholder="..."><button onclick="check(12)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m12"></div>
  </div>

  <div id="lvl13" class="hidden">
    <div class="code">Я зелёный, но не трава. У меня есть листья, но я не дерево. Что это?</div>
    <input id="a13" placeholder="..."><button onclick="check(13)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m13"></div>
  </div>

  <div id="lvl14" class="hidden">
    <div class="code">Чем больше меня, тем меньше видишь. Что это?</div>
    <input id="a14" placeholder="..."><button onclick="check(14)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m14"></div>
  </div>

  <div id="lvl15" class="hidden">
    <div class="code multi">
      <span>1)</span> ... --- .-..<br>
      <span>2)</span> 102 105 110 97 108<br>
      <span>3)</span> snyy<br>
      <span>4)</span> 6d 6f 72 65<br>
      <span>5)</span> 01100110 01100101 01100001 01110010<br>
      <span>6)</span> imay<br>
      <span>7)</span> uhdg<br>
      <span>8)</span> 10210 10220 11002 10121 11000
    </div>
    <div class="hint" style="font-size:11px; color:#999; letter-spacing:2px;">
      РАСШИФРУЙ ВСЕ 8 СЛОВ И ВВЕДИ ИХ ЧЕРЕЗ ПРОБЕЛ
    </div>
    <input id="a15" placeholder="8 слов через пробел...">
    <button onclick="check(15)">ПРОВЕРИТЬ</button>
    <div class="msg" id="m15"></div>
  </div>

  <div id="final" class="hidden">
    <div class="code final-code">СПАСИБО ЗА ИГРУ</div>
    <p style="color:#555; letter-spacing:2px; margin-top:10px;">
      УВИДИМСЯ ЧЕРЕЗ 3 НЕДЕЛИ
    </p>
  </div>

</div>

<script>
const answers = {
  1: ["друг", "друзья"],
  2: ["время", "часы"],
  3: ["карта"],
  4: ["дыра", "яма"],
  5: ["дождь", "гром"],
  6: ["эхо"],
  7: ["холод", "ветер"],
  8: ["тень"],
  9: ["вода"],
  10: ["часы"],
  11: ["время"],
  12: ["облако", "ветер"],
  13: ["лист", "клевер"],
  14: ["тьма", "темнота"],
  15: ["sol fall more fear yami read final"]
};

const OWNER_CODE = "metod";

function showMsg(msg, text, cls) {
  msg.className = "msg " + cls;
  msg.textContent = text;
  msg.classList.remove("show");
  void msg.offsetWidth;
  msg.classList.add("show");
}

function skipToLast() {
  for (let i = 1; i <= 15; i++) {
    const el = document.getElementById("lvl" + i);
    if (el) el.classList.add("hidden");
  }
  document.getElementById("final").classList.add("hidden");

  const last = document.getElementById("lvl15");
  last.classList.remove("hidden");
  last.classList.add("entering");
  setTimeout(() => last.classList.remove("entering"), 500);
}

function startTaunt() {
  if (document.getElementById("taunt-wrap")) return;

  const wrap = document.createElement("div");
  wrap.id = "taunt-wrap";
  document.body.appendChild(wrap);

  const text = "легко да???";
  const colors = ["#dc2626", "#f59e0b", "#22c55e", "#06b6d4", "#8b5cf6", "#ec4899", "#eab308"];

  // ПЕРВАЯ НАДПИСЬ — ВЫКАТЫВАЕТСЯ СВЕРХУ
  const first = document.createElement("div");
  first.className = "taunt";
  first.textContent = text;
  first.style.fontSize = "34px";
  first.style.color = "#dc2626";
  first.style.left = "50%";
  first.style.top = "0";
  first.style.transform = "translate(-50%, -100%)";
  first.style.animation = "rollDown 1s cubic-bezier(.2,1.2,.4,1) forwards";
  wrap.appendChild(first);

  // КОПИИ ПО ВСЕМУ ЭКРАНУ
  setTimeout(() => {
    for (let i = 0; i < 60; i++) {
      const t = document.createElement("div");
      t.className = "taunt";
      t.textContent = text;
      t.style.fontSize = (14 + Math.random() * 32) + "px";
      t.style.color = colors[Math.floor(Math.random() * colors.length)];
      t.style.left = (Math.random() * 100) + "%";
      t.style.top = (Math.random() * 100) + "%";
      t.style.transform = "translate(-50%, -50%)";
      t.style.animationDelay = (Math.random() * 1.5) + "s";
      wrap.appendChild(t);
    }

    // плавное затемнение
    setTimeout(() => {
      const blackout = document.createElement("div");
      blackout.id = "blackout";
      document.body.appendChild(blackout);
      requestAnimationFrame(() => blackout.classList.add("on"));
    }, 2500);
  }, 1000);
}

function check(level) {
  const input = document.getElementById("a" + level).value.trim().toLowerCase();
  const msg = document.getElementById("m" + level);

  if (input === OWNER_CODE) {
    showMsg(msg, "✓ КОД ВЛАДЕЛЬЦА", "ok");
    setTimeout(() => skipToLast(), 700);
    return;
  }

  if (answers[level].includes(input)) {
    showMsg(msg, "✓ ПРИНЯТО", "ok");
    setTimeout(() => {
      const current = document.getElementById("lvl" + level);
      current.classList.add("leaving");

      setTimeout(() => {
        current.classList.add("hidden");
        current.classList.remove("leaving");

        if (level === 15) {
          const fin = document.getElementById("final");
          fin.classList.remove("hidden");
          fin.classList.add("entering");
          setTimeout(() => fin.classList.remove("entering"), 500);
        } else {
          const next = document.getElementById("lvl" + (level + 1));
          next.classList.remove("hidden");
          next.classList.add("entering");
          setTimeout(() => next.classList.remove("entering"), 500);
        }
      }, 450);
    }, 900);
  } else {
    showMsg(msg, "✗ ОТКАЗАНО", "err");
    startTaunt();
  }
}
</script>
</body>
</html>
