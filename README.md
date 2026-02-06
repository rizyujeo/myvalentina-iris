<!DOCTYPE html>
<html lang="en">
<head>
  <title>Valentine — With Love</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap" rel="stylesheet">

  <style>
    @keyframes fadeSlideUp { from { opacity: 0; transform: translateY(20px) scale(0.95); } to { opacity: 1; transform: translateY(0) scale(1); } }

    body {
      margin: 0;
      font-family: 'Montserrat', sans-serif;
      background: url("her.png") center/cover fixed;
      color: white;
      overflow-x: hidden;
    }

    /* HEADER */
    .riz {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 40px;
      border-bottom: 2px solid white;
      position: relative;
    }

    .riz-left {
      display: flex;
      align-items: center;
      gap: 12px;
      position: relative;
      z-index: 2;
    }

    .site-name {
      font-size: 2.3rem;
      font-weight: 700;
      cursor: pointer;
      color: white;
      text-shadow: 0 0 10px rgba(255,255,255,0.8);
      transition: transform 0.3s ease;
    }
    .site-name:hover { transform: scale(1.05); text-shadow: 0 0 18px rgba(255,255,255,1); }

    .music-heart {
      font-size: 1.8rem;
      cursor: pointer;
      color: #9fd3ff;
      transition: transform 0.3s ease, text-shadow 0.3s ease;
    }
    .music-heart:hover { transform: scale(1.3); text-shadow: 0 0 15px rgba(159,211,255,0.9); }

    .riz-nav { display: flex; gap: 35px; z-index: 2; }
    .riz-nav a {
      position: relative;
      text-decoration: none;
      color: white;
      font-weight: 600;
      font-size: 1.1rem;
      letter-spacing: 1px;
      transition: transform 0.3s ease, text-shadow 0.3s ease;
    }
    .riz-nav a:hover { transform: translateY(-3px); text-shadow: 0 0 12px rgba(159,211,255,0.9); }
    .riz-nav a:active { transform: scale(1.15); }
    .riz-nav a::after {
      content: "";
      position: absolute;
      width: 0%;
      height: 2px;
      background: #d9b3ff;
      left: 0;
      bottom: -6px;
      transition: width 0.3s ease;
    }
    .riz-nav a:hover::after { width: 100%; }

    /* SPOTIFY PLAYER IN HEADER */
    #headerSpotify {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      display: none;
      width: 380px;
      height: 70px;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 8px 20px rgba(0,0,0,0.5);
      z-index: 1;
    }

    /* ICE CONTAINERS */
    .ice-container {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      grid-template-rows: auto auto;
      gap: 20px;
      margin-top: 40px;
      justify-items: center;
      align-items: center;
    }

    .ice1, .ice2, .ice3, .ice4, .ice5 {
      box-shadow: 0 8px 30px rgba(0,0,0,0.3);
      transition: transform 0.4s ease, box-shadow 0.4s ease;
      opacity: 0;
      transform: translateY(30px);
      animation: fadeSlideUp 1s forwards;
      border-radius: 0;
    }

    .ice1:hover, .ice2:hover, .ice3:hover, .ice4:hover, .ice5:hover {
      transform: scale(1.05);
      box-shadow: 0 15px 40px rgba(0,0,0,0.4);
    }

    .ice1 { grid-column: 1; grid-row: 1 / 3; width: 400px; height: 580px; }
    .ice2 { grid-column: 3; grid-row: 1 / 3; width: 400px; height: 580px; }
    .ice3 { grid-column: 2; grid-row: 1; width: 500px; height: 240px; }
    .ice4 { grid-column: 2; grid-row: 2; width: 500px; height: 240px; }
    .ice5 { grid-column: 2; grid-row: 3; width: 950px; height: 580px; }

    /* TEXT SECTIONS */
    .text-section, .comeback-section {
      margin-top: 60px;
      padding: 50px 20px;
      background: rgba(0,0,0,0.5);
      text-align: center;
    }

    .text-section h2, .comeback-section h2 {
      font-size: 2.5rem;
      margin-bottom: 15px;
    }

    .fade-up {
      opacity: 0;
      transform: translateY(20px);
      transition: opacity 0.8s ease, transform 0.8s ease;
    }
    .fade-up.show {
      opacity: 1;
      transform: translateY(0);
    }

    /* FOOTER */
    footer {
      margin-top: 60px;
      padding: 40px;
      text-align: center;
      background: rgba(0,0,0,0.4);
      border-top: 2px solid rgba(255,255,255,0.6);
    }
    footer p { color: #ccc; }
  </style>
</head>

<body>

<!-- HEADER -->
<header class="riz">
  <div class="riz-left">
    <span class="site-name" onclick="window.open('https://www.instagram.com/herusername','_blank')">IRIS</span>
    <div class="music-heart" onclick="toggleMusic()">💙</div>
  </div>

  <nav class="riz-nav">
    <a href="#">YOU’RE</a>
    <a href="#">MY</a>
    <a href="#">LOVE</a>
  </nav>

  <!-- Spotify in header -->
  <div id="headerSpotify">
    <iframe style="border-radius:12px" src="https://open.spotify.com/embed/track/18gHmYZHV9JHZ0VUpjYlFs" width="100%" height="70" frameborder="0" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
  </div>
</header>

<!-- ICE5 -->
<div class="ice-container">
  <img src="photobooth.png" class="ice5">
</div>

<section class="text-section">
  <h2 class="fade-up">Happy Valentine’s Day, My Iris! 💗</h2>

  <p class="fade-up">Even though we’re apart right now and I’m in Malaysia, I want you to know that I’m celebrating this day with you in my heart.</p>
  
  <p class="fade-up">This is our first Valentine’s together, and I can’t help but feel so grateful for every moment we’ve shared—even the little ones that we sometimes only get through messages or calls.</p>

  <p class="fade-up">Iris, I admire so much about you. The way you stay calm and composed even in tough situations, your patience, your kindness, and how you care deeply for the people close to you—it’s all so inspiring.</p>
  
  <p class="fade-up">You have this amazing ability to understand others without judgment, to listen with your whole heart, and to stay true to yourself no matter what.</p>
  
  <p class="fade-up">You’ve shown me that a strong connection isn’t just about grand gestures, but about consistency, trust, and being present for each other, even when life gets busy.</p>

  <p class="fade-up">I’m so thankful that you’ve entered my life. You’ve brought light, warmth, and a sense of calm that I didn’t even realize I was missing.</p>
  
  <p class="fade-up">Knowing you has made me reflect, grow, and become more aware—not just of my feelings, but of the little ways we can support and care for each other.</p>
  
  <p class="fade-up">Even when things get hard, like last month when I couldn’t be around as much, you’ve remained patient, understanding, and committed, waiting for me without complaint. That means more to me than words can ever express.</p>

  <p class="fade-up">Today, I want to celebrate not just you, but us. Our connection, our shared laughs, our conversations that make time fly, and the trust we’re building every single day.</p>
  
  <p class="fade-up">I hope this Valentine’s reminds you that, even from miles away, you are cherished, valued, and deeply appreciated.</p>
  
  <p class="fade-up">I’m excited for all the memories we’ll create together, all the moments where we’ll grow, and every step of life we’ll navigate side by side.</p>

  <p class="fade-up">Thank you for being you—for your heart, your patience, your strength, and the care you show. I feel so lucky that we found each other, and I promise to keep appreciating, supporting, and cherishing you, always.</p>

  <p class="fade-up">With all my heart, Isobel</p>
</section>

<!-- ICE GRID -->
<div class="ice-container">
  <img src="20260113_1.jpg" class="ice1">
  <img src="20260113_2.jpg" class="ice2">
  <video src="uss.mp4" class="ice3" muted autoplay loop></video>
  <img src="rcy.jpg" class="ice4">
</div>

<footer>
  &copy; 2026 • Made with love, iso
</footer>

<script>
  // Toggle Spotify in header
  function toggleMusic() {
    const player = document.getElementById("headerSpotify");
    if(player.style.display === "block"){
      player.style.display = "none";
    } else {
      player.style.display = "block";
      const iframe = player.querySelector("iframe");
      const src = iframe.src;
      iframe.src = src; // reload for autoplay
    }
  }

  // Scroll fade-up
  const faders = document.querySelectorAll('.fade-up');
  const handleFadeUp = () => {
    faders.forEach(el => {
      const rect = el.getBoundingClientRect();
      if(rect.top <= window.innerHeight - 100) { el.classList.add('show'); }
      else { el.classList.remove('show'); }
    });
  };
  window.addEventListener('scroll', handleFadeUp);
  window.addEventListener('resize', handleFadeUp);
  window.addEventListener('load', handleFadeUp);
</script>

</body>
</html>
