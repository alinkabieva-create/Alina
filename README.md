# Alina
Invite valentine 
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Приглашение 💕</title>
  <style>
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, sans-serif;
      background: linear-gradient(180deg, #ffd6e8, #ffeef5);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .card {
      background: #fff;
      border-radius: 20px;
      padding: 20px;
      width: 90%;
      max-width: 350px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.15);
    }
    h1 {
      font-size: 18px;
      margin-bottom: 15px;
    }
    img {
      width: 100%;
      border-radius: 15px;
      margin-bottom: 15px;
    }
    p {
      font-size: 16px;
      margin-bottom: 20px;
    }
    .buttons {
      position: relative;
      height: 60px;
    }
    button {
      border: none;
      border-radius: 25px;
      padding: 12px 25px;
      font-size: 16px;
      cursor: pointer;
      position: absolute;
    }
    #yes {
      background: #ff4d88;
      color: white;
      left: 50%;
      transform: translateX(-50%);
    }
    #no {
      background: #ddd;
      color: #555;
      right: 0;
    }
  </style>
</head>
<body>

<div class="card">
  <h1>Когда парень программист 👨‍💻</h1>

  <img src="https://i.imgur.com/7yUvePI.jpg" alt="котик">

  <p><strong>Рауан, пойдёшь со мной на свидание 14 февраля? 💕</strong></p>

  <div class="buttons">
    <button id="yes" onclick="yesClick()">Да 💖</button>
    <button id="no" onmouseover="moveNo()">Нет 🙄</button>
  </div>
</div>

<script>
  function moveNo() {
    const btn = document.getElementById('no');
    const x = Math.random() * 200 - 100;
    const y = Math.random() * 80 - 40;
    btn.style.transform = `translate(${x}px, ${y}px)`;
  }

  function yesClick() {
    document.body.innerHTML = `
      <div style="
        height:100vh;
        display:flex;
        justify-content:center;
        align-items:center;
        background:linear-gradient(180deg,#ffb6d5,#ffe6f0);
        font-family:-apple-system,BlinkMacSystemFont,sans-serif;
        text-align:center;
        padding:20px;">
        <h1>УРААА 💕<br>Рауан сказал «ДА» 💘<br>14 февраля — наше 😌</h1>
      </div>
    `;
  }
</script>

</body>
</html>
