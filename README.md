# 1-ulang-tahung-cipa-
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Selamat Ulang Tahun, Ade Cipa! 🥳</title>
  <style>
    /* 🌈 DASAR LATAR BELAKANG */
    body {
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      height: 100vh;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      background: linear-gradient(180deg, #ffe0f0 0%, #fff8e1 100%);
      position: relative;
    }

    /* 🌌 PLAFON LANGIT ANIMASI */
    .sky {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      z-index: 0;
    }

    .star {
      position: absolute;
      width: 3px;
      height: 3px;
      background: white;
      border-radius: 50%;
      animation: twinkle 3s infinite ease-in-out;
    }

    @keyframes twinkle {
      0%, 100% { opacity: 0.2; transform: scale(0.8); }
      50% { opacity: 1; transform: scale(1.2); }
    }

    .plafon-glow {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 200px;
      background: radial-gradient(circle at center, rgba(255,255,255,0.8), transparent 70%);
      animation: pulse 5s infinite ease-in-out;
      z-index: 1;
    }

    @keyframes pulse {
      0%, 100% { opacity: 0.5; }
      50% { opacity: 1; }
    }

    /* 💌 INTRO SCREEN */
    #intro-screen {
      background-color: #fff3e0;
      padding: 50px;
      border-radius: 20px;
      box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
      text-align: center;
      z-index: 10;
      transition: opacity 0.5s ease-in-out;
    }

    #intro-screen h2 {
      color: #ff5722;
      font-size: 2em;
      margin-bottom: 30px;
    }

    #start-button {
      background-color: #ff4081;
      color: white;
      border: none;
      padding: 15px 35px;
      border-radius: 30px;
      cursor: pointer;
      font-size: 1.2em;
      font-weight: bold;
      box-shadow: 0 5px 15px rgba(233, 30, 99, 0.4);
      transition: transform 0.2s, background-color 0.3s;
    }

    #start-button:hover {
      background-color: #e91e63;
      transform: scale(1.05);
    }

    /* 🎁 KONTEN UTAMA */
    .container {
      background-color: rgba(255, 255, 255, 0.9);
      padding: 40px;
      border-radius: 15px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
      text-align: center;
      max-width: 500px;
      z-index: 10;
      display: none;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }

    h1 {
      color: #e91e63;
      font-size: 2.5em;
      margin-bottom: 5px;
    }

    .message {
      font-size: 1.2em;
      margin-bottom: 20px;
      color: #880e4f;
    }

    /* 🖼️ FOTO PROFIL */
    .profile-picture {
      width: 200px;
      height: 200px;
      border-radius: 50%;
      object-fit: cover;
      border: 5px solid #ff9ff3;
      margin-top: 20px;
      margin-bottom: 30px;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
    }

    /* ✍️ FORM UCAPAN */
    #ucapan-form label {
      display: block;
      margin-top: 15px;
      text-align: left;
      font-weight: bold;
      color: #d81b60;
    }

    #ucapan-form textarea {
      width: 95%;
      padding: 10px;
      margin-top: 5px;
      border: 2px solid #f8bbd0;
      border-radius: 8px;
      resize: vertical;
      min-height: 100px;
    }

    #ucapan-form button {
      background-color: #ff4081;
      color: white;
      border: none;
      padding: 10px 25px;
      margin-top: 20px;
      border-radius: 5px;
      cursor: pointer;
      font-size: 1em;
      transition: background-color 0.3s;
    }

    #ucapan-form button:hover {
      background-color: #e91e63;
    }

    #response-message {
      margin-top: 20px;
      font-size: 1.1em;
      color: green;
      display: none;
      font-weight: bold;
    }

    /* 🎈 BALON ANIMASI */
    @keyframes fly {
      0% {
        transform: translateY(100vh) rotate(0deg);
        opacity: 0.9;
      }
      100% {
        transform: translateY(-120vh) rotate(360deg);
        opacity: 0;
      }
    }

    .balloon {
      position: absolute;
      border-radius: 50%;
      bottom: -100px;
      animation: fly 8s linear infinite;
      z-index: 2;
      box-shadow: inset -5px -10px rgba(0, 0, 0, 0.1);
    }

    .balloon:before {
      content: "";
      position: absolute;
      width: 2px;
      height: 50px;
      background: rgba(0, 0, 0, 0.3);
      top: 100%;
      left: 50%;
      transform: translateX(-50%);
    }
  </style>
</head>
<body>
  <div class="sky"></div>
  <div class="plafon-glow"></div>

  <div id="intro-screen">
    <h2>Pesan Spesial Untuk Ade Cipa!</h2>
    <button id="start-button">KLIK UNTUK SELAMAT ULANG TAHUN! 🎁</button>
  </div>

  <div class="container" id="main-content">
    <h1>🎉 Selamat Ulang Tahun Ade Cipa! 🥳</h1>
    <p class="message">Website ini dibuat spesial untuk kamu. Semoga hari-harimu penuh kebahagiaan!</p>

    <img src="cipa 01.png" alt="Foto Ade Cipa" class="profile-picture" />
    <hr />

    <h2>Tulis Ucapanmu di Sini!</h2>
    <p>Tuliskan perasaan atau harapanmu untuk tahun ini.</p>

    <form id="ucapan-form">
      <label for="ucapan-text">Ucapan Spesialku:</label>
      <textarea id="ucapan-text" name="ucapan" required placeholder="Contoh: Tahun ini aku janji akan lebih rajin belajar dan selalu happy!"></textarea>
      <button type="submit">Kirim Ucapan & Rayakan!</button>
    </form>

    <div id="response-message">
      Terima kasih, Ade Cipa! Ucapanmu sudah tersimpan! Sekarang mari kita rayakan! 💖
    </div>
  </div>

  <script>
    const body = document.body;
    const mainContent = document.getElementById('main-content');
    const introScreen = document.getElementById('intro-screen');
    const startButton = document.getElementById('start-button');
    const colors = ['#ff6b6b', '#feca57', '#48dbfb', '#ff9ff3', '#1dd1a1', '#ffd166', '#a29bfe'];

    // ⭐ BINTANG DI LANGIT
    const sky = document.querySelector('.sky');
    for (let i = 0; i < 70; i++) {
      const star = document.createElement('div');
      star.classList.add('star');
      star.style.top = Math.random() * 100 + 'vh';
      star.style.left = Math.random() * 100 + 'vw';
      star.style.animationDelay = Math.random() * 5 + 's';
      sky.appendChild(star);
    }

    startButton.addEventListener('click', function () {
      introScreen.style.opacity = '0';
      setTimeout(() => {
        introScreen.style.display = 'none';
        mainContent.style.display = 'flex';
        startBalloonAnimation();
      }, 500);
    });

    // 🎈 BUAT BALON BERWARNA DAN BERBENTUK UNIK
    function createBalloon() {
      const balloon = document.createElement('div');
      balloon.classList.add('balloon');

      // acak posisi horizontal
      balloon.style.left = Math.random() * 100 + 'vw';

      // warna acak
      const color = colors[Math.floor(Math.random() * colors.length)];
      balloon.style.backgroundColor = color;

      // ukuran acak
      const size = 60 + Math.random() * 60;
      balloon.style.width = size + 'px';
      balloon.style.height = size * 1.1 + 'px';

      // durasi animasi acak
      const duration = 8 + Math.random() * 6;
      balloon.style.animationDuration = duration + 's';

      // arah sedikit miring
      balloon.style.transform = `rotate(${Math.random() * 20 - 10}deg)`;

      body.appendChild(balloon);

      // hapus balon setelah animasi selesai
      setTimeout(() => balloon.remove(), duration * 1000);
    }

    let balloonInterval;
    function startBalloonAnimation() {
      if (!balloonInterval) {
        balloonInterval = setInterval(createBalloon, 500);
      }
    }

    // 💌 FORM UCAPAN
    const ucapanForm = document.getElementById('ucapan-form');
    const responseMessage = document.getElementById('response-message');
    ucapanForm.addEventListener('submit', function (e) {
      e.preventDefault();
      ucapanForm.style.display = 'none';
      responseMessage.style.display = 'block';
      document.querySelector('h1').textContent = "TERIMA KASIH, ADE CIPA! MAKIN BAHAGIA! 🥳🎉";
      document.querySelector('.message').textContent = "Selamat menikmati hari spesialmu! Semua orang menyayangimu. ❤️";
    });
  </script>
</body>
</html>
