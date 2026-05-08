<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Запрошення • Оля 40</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400;1,600&family=IM+Fell+English:ital@0;1&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { min-height: 100vh; background: #0d1a12; font-family: 'Cormorant Garamond', Georgia, serif; overflow-x: hidden; }
  
  .petals-container { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; overflow: hidden; }
  .petal { position: absolute; top: -40px; opacity: 0; animation: petalFall linear infinite; }
  @keyframes petalFall {
    0% { transform: translateX(0) rotate(0deg); opacity: 0; }
    10% { opacity: 0.7; }
    100% { transform: translateX(80px) rotate(720deg); opacity: 0; top: 110vh; }
  }

  .envelope-wrapper { position: fixed; inset: 0; display: flex; align-items: center; justify-content: center; z-index: 10; background: #0d1a12; transition: all 0.8s; }
  .envelope-wrapper.hidden { opacity: 0; visibility: hidden; }
  .envelope { width: 340px; height: 240px; cursor: pointer; filter: drop-shadow(0 20px 50px rgba(0,0,0,0.8)); }

  .invitation-wrapper { position: relative; z-index: 5; min-height: 100vh; display: flex; align-items: center; justify-content: center; padding: 20px; opacity: 0; transition: all 1s ease 0.3s; }
  .invitation-wrapper.visible { opacity: 1; }

  .card { max-width: 540px; width: 100%; background: linear-gradient(160deg, #0f2218, #0d1a12, #091510); border: 1px solid #2d5a3a; border-radius: 4px; overflow: hidden; }

  .card-inner { padding: 50px 40px; text-align: center; }

  @media (max-width: 600px) {
    .envelope { width: 280px; height: 200px; }
    .card-inner { padding: 40px 25px; }
    .main-title { font-size: 42px !important; }
  }

  .main-title { font-size: 52px; line-height: 1; color: #e8f0e2; margin-bottom: 10px; }
  .main-title em { display: block; font-size: 26px; color: #a0c8a4; font-style: italic; }

  .rsvp-btn {
    background: #7aaa7e; color: #0d1a12; padding: 14px 40px; font-size: 15px; font-weight: 600;
    border: none; border-radius: 4px; cursor: pointer; margin-top: 10px;
  }
</style>
</head>
<body>

<div class="petals-container" id="petals"></div>

<div class="envelope-wrapper" id="envelopeWrapper">
  <div>
    <div class="envelope" onclick="openEnvelope()">
      <svg viewBox="0 0 380 260" fill="none" xmlns="http://www.w3.org/2000/svg">
        <rect x="0" y="0" width="380" height="260" rx="2" fill="#0f2218" stroke="#3a6b42"/>
        <path class="envelope-flap" d="M0 10 L190 140 L380 10 Z" fill="#142b1c" stroke="#3a6b42"/>
      </svg>
    </div>
    <p style="text-align:center; margin-top:20px; color:#7aaa7e;">Натисни, щоб розкрити</p>
  </div>
</div>

<div class="invitation-wrapper" id="invitationWrapper">
  <div class="card">
    <div class="card-inner">
      <h1 class="main-title">Оля<br><em>запрошує вас</em></h1>
      <p style="margin:20px 0; font-size:18px; color:#b8d4bc;">на свій 40-й день народження</p>
      
      <div style="background:rgba(30,70,38,0.4); padding:20px; margin:30px 0; border:1px solid #2d5a3a;">
        <p><strong>23 травня 2026</strong><br>16:00</p>
        <p style="margin-top:15px;">На дачі • Garden Party</p>
      </div>

      <button class="rsvp-btn" onclick="alert('Дякую! ❤️ Чекаю на тебе.')">Я приду!</button>
    </div>
  </div>
</div>

<script>
  function createPetal() {
    const petal = document.createElement('div');
    petal.className = 'petal';
    petal.textContent = ['🌸','🌺','🍃','✿','❀'][Math.floor(Math.random()*5)];
    petal.style.left = Math.random()*100 + 'vw';
    petal.style.fontSize = (12 + Math.random()*16) + 'px';
    petal.style.animationDuration = (8 + Math.random()*10) + 's';
    document.getElementById('petals').appendChild(petal);
    setTimeout(() => petal.remove(), 20000);
  }

  setInterval(createPetal, 400);

  function openEnvelope() {
    document.getElementById('envelopeWrapper').classList.add('hidden');
    document.getElementById('invitationWrapper').classList.add('visible');
  }
</script>
</body>
</html>