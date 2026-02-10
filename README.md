<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Gauri 💕</title>

<style>
  body {
    margin: 0;
    height: 100vh;
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #ffe6f0, #fff5fa);
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .card {
    width: 92%;
    max-width: 550px;
    background: rgba(255,255,255,0.85);
    backdrop-filter: blur(20px);
    border-radius: 35px;
    padding: 45px 35px 50px;
    text-align: center;
    box-shadow: 0 35px 70px rgba(255,79,135,0.2);
    animation: pop 0.75s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    z-index: 2;
    border: 2px solid rgba(255,79,135,0.1);
  }

  @keyframes pop {
    from { transform: scale(0.9); opacity: 0; }
    to { transform: scale(1); opacity: 1; }
  }

  h1 {
    font-size: 36px;
    color: #ff4f87;
    margin-bottom: 8px;
    font-weight: 700;
    letter-spacing: 0.5px;
  }

  p {
    font-size: 18px;
    color: #666;
    margin-bottom: 35px;
    font-weight: 500;
    line-height: 1.6;
  }

  .buttons {
    display: flex;
    gap: 25px;
    justify-content: center;
    flex-wrap: wrap;
  }

  button {
    font-size: 18px;
    padding: 16px 40px;
    border-radius: 35px;
    border: none;
    cursor: pointer;
    font-weight: 600;
    transition: all 0.2s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  }

  button:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 28px rgba(0,0,0,0.15);
  }

  #yes {
    background: linear-gradient(135deg, #ff4f87, #ff8fb3);
    color: #fff;
    box-shadow: 0 12px 30px rgba(255,79,135,0.4);
    min-width: 140px;
  }

  #yes:hover {
    box-shadow: 0 16px 40px rgba(255,79,135,0.5);
  }

  #no {
    background: linear-gradient(135deg, #f5f5f5, #ffffff);
    color: #333;
    border: 2px solid #ff4f87;
    min-width: 140px;
  }

  #no:hover {
    background: linear-gradient(135deg, #ffeef5, #ffe6f0);
  }

  .letter {
    display: none;
    margin-top: 18px;
    animation: reveal 0.65s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    max-height: 60vh;
    overflow-y: auto;
    padding: 0 5px;
  }

  @keyframes reveal {
    from { opacity: 0; transform: translateY(20px) scale(0.95); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }

  .letter img {
    width: 100%;
    max-width: 100%;
    height: auto;
    max-height: 55vh;
    object-fit: contain;
    border-radius: 18px;
    box-shadow: 0 18px 35px rgba(0,0,0,0.2);
    animation: imageZoom 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
  }

  .letter-message {
    font-size: 24px;
    font-weight: 700;
    color: #ff4f87;
    margin-bottom: 18px !important;
    letter-spacing: 0.8px;
    font-family: 'Comic Sans MS', 'Trebuchet MS', cursive, sans-serif;
    animation: messagePop 0.75s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
  }

  @keyframes messagePop {
    from { opacity: 0; transform: scale(0.8) rotate(-5deg); }
    to { opacity: 1; transform: scale(1) rotate(0deg); }
  }

  @keyframes imageZoom {
    from {
      opacity: 0;
      transform: scale(0.8) rotateY(90deg);
      filter: blur(5px);
    }
    to {
      opacity: 1;
      transform: scale(1) rotateY(0deg);
      filter: blur(0);
    }
  }

  /* Floating hearts */
  .heart {
    position: absolute;
    font-size: 18px;
    opacity: 0.6;
    animation: floatUp linear infinite;
  }

  @keyframes floatUp {
    from { transform: translateY(100vh); opacity: 0; }
    to { transform: translateY(-10vh); opacity: 1; }
  }
</style>
</head>

<body>

<div class="card">
  <h1>Hey Gauri 💕</h1>
  <p>Will you be my Valentine? 🌷</p>

  <div class="buttons">
    <button id="yes">YES 💖</button>
    <button id="no">NO 🙈</button>
  </div>

  <div class="letter" id="letter">
    <p class="letter-message">This is for you 🥹💌</p>
    <img src="VD!.png" alt="Love Letter">
  </div>
</div>

<script>
  const noBtn = document.getElementById("no");
  const yesBtn = document.getElementById("yes");
  const letter = document.getElementById("letter");

  // NO button escape (mobile-safe)
  noBtn.addEventListener("touchstart", moveNo);
  noBtn.addEventListener("mouseenter", moveNo);
  noBtn.addEventListener("click", moveNo);

  function moveNo() {
    const x = Math.random() * 180 - 90;
    const y = Math.random() * 60 - 30;
    noBtn.style.transition = 'transform 0.2s cubic-bezier(0.25, 0.46, 0.45, 0.94)';
    noBtn.style.transform = `translate(${x}px, ${y}px)`;
  }

  // YES click
  yesBtn.addEventListener("click", () => {
    document.querySelector(".buttons").style.display = "none";
    document.querySelector("h1").style.display = "none";
    document.querySelector("p").style.display = "none";
    letter.style.display = "block";
    navigator.vibrate?.(50); // tiny vibration on mobile 💗
  });

  // Floating hearts generator
  setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = ["💗","💕","🌸","🌷","💖"][Math.floor(Math.random()*5)];
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.animationDuration = (3.5 + Math.random()*2) + "s";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 5500);
  }, 400);
</script>

</body>
</html>
