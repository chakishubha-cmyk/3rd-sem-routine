# 3rd-sem-routine
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Hey Bestie 😘</title>
<style>
  body {
    margin: 0;
    font-family: "Poppins", sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    overflow: hidden;
    height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  h1 {
    color: #fff;
    font-size: 2.5rem;
    text-align: center;
    margin-bottom: 1rem;
    text-shadow: 0 0 10px rgba(255,255,255,0.7);
  }

  .buttons {
    display: flex;
    gap: 20px;
  }

  button {
    background: #fff;
    border: none;
    border-radius: 30px;
    padding: 12px 25px;
    font-size: 1rem;
    cursor: pointer;
    transition: 0.2s;
  }

  button:hover {
    background: #ff6f91;
    color: white;
    transform: scale(1.1);
  }

  #noBtn {
    position: relative;
  }

  .heart {
    position: absolute;
    color: #ff1744;
    font-size: 24px;
    animation: float 2s linear infinite;
    pointer-events: none;
  }

  @keyframes float {
    0% { transform: translateY(0) scale(1); opacity: 1; }
    100% { transform: translateY(-200px) scale(1.5); opacity: 0; }
  }
</style>
</head>
<body>
  <h1 id="message">Hey Shreya my bestie 😏<br>Do you secretly like me?</h1>

  <div class="buttons">
    <button id="yesBtn">Yes 😘</button>
    <button id="noBtn">No 😒</button>
  </div>

  <script>
    const msg = document.getElementById("message");
    const yesBtn = document.getElementById("yesBtn");
    const noBtn = document.getElementById("noBtn");

    // Floating hearts
    function createHeart() {
      const heart = document.createElement("div");
      heart.innerHTML = "❤️";
      heart.classList.add("heart");
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.top = Math.random() * 100 + "vh";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 2000);
    }
    setInterval(createHeart, 500);

    // When clicking "Yes"
    yesBtn.addEventListener("click", () => {
      msg.innerHTML = "Awww I knew it! you like your Arup💖 You're mine now 😘";
      yesBtn.style.display = "none";
      noBtn.style.display = "none";
      for (let i = 0; i < 15; i++) setTimeout(createHeart, i * 200);
      alert("No take-backs now 😍");
    });

    // When hovering over "No" button
    noBtn.addEventListener("mouseover", () => {
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
      noBtn.style.position = "absolute";
      noBtn.style.left = `${x}px`;
      noBtn.style.top = `${y}px`;
    });

    // On mobile tap, make it move too
    noBtn.addEventListener("click", () => {
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
      noBtn.style.position = "absolute";
      noBtn.style.left = `${x}px`;
      noBtn.style.top = `${y}px`;
    });
  </script>
</body>
</html>
