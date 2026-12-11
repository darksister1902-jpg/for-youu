<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>It's for you "Meow"</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="scene">
    <div class="petals-layer" id="petals-layer"></div>

    <!-- Letter Box -->
    <div class="letter-box" id="letterBox">
      <div class="letter-header">It's for you "Meow"</div>
      <p class="letter-body">
        "besi eka eka vable nijeke dekhbi tor gal tipe lal kore debo jedin dekha hobe abar tokhon bujhbi moja meoww"
      </p>
    </div>

    <!-- Bouquet -->
    <div class="bouquet">
      <div class="flowers">
        <div class="lily lily-left"></div>
        <div class="lily lily-right"></div>
        <div class="rose rose-back-left"></div>
        <div class="rose rose-back-right"></div>
        <div class="rose rose-center"></div>
        <div class="rose rose-front-left"></div>
        <div class="rose rose-front-right"></div>
      </div>
      <div class="stems"></div>
      <div class="wrapper">
        <div class="ribbon"></div>
      </div>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: radial-gradient(circle at top, #1b1626, #09080d 75%);
  font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
  overflow: hidden;
}

.scene {
  position: relative;
  width: min(440px, 94vw);
  height: min(820px, 94vh);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 24px 16px;
}

.petals-layer {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 1;
}

.petal {
  position: absolute;
  top: -24px;
  width: 14px;
  height: 10px;
  border-radius: 100% 0 100% 0;
  background: linear-gradient(135deg, #ff758f, #c9184a);
  opacity: 0.85;
  animation: fall linear forwards;
}

@keyframes fall {
  0% {
    transform: translate3d(0, -10px, 0) rotate(0deg);
    opacity: 0.9;
  }
  100% {
    transform: translate3d(var(--drift, 40px), 105vh, 0) rotate(540deg);
    opacity: 0.15;
  }
}

/* Letter Box */
.letter-box {
  position: relative;
  z-index: 5;
  width: 100%;
  background: #fffaf2;
  color: #2b2329;
  border: 2px solid #ff8fa3;
  border-radius: 18px;
  padding: 18px 20px;
  box-shadow: 0 14px 35px rgba(0, 0, 0, 0.45);
  animation: popIn 0.8s ease-out both;
}

.letter-header {
  font-size: 1.25rem;
  font-weight: 700;
  color: #b5173b;
  margin-bottom: 10px;
  text-align: center;
}

.letter-body {
  font-size: 0.98rem;
  line-height: 1.55;
  text-align: center;
  background: #fff0f3;
  padding: 12px 14px;
  border-radius: 12px;
  border: 1px dashed #ffb3c6;
}

/* Bouquet */
.bouquet {
  position: relative;
  z-index: 3;
  width: 280px;
  height: 390px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-end;
  animation: floatBouquet 3.6s ease-in-out infinite;
}

.flowers {
  position: relative;
  width: 240px;
  height: 170px;
  z-index: 3;
}

.rose {
  position: absolute;
  width: 66px;
  height: 66px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 35%, #ff758f, #c9184a 65%, #800f2f);
  box-shadow:
    inset 0 0 12px rgba(255, 255, 255, 0.35),
    0 8px 18px rgba(0, 0, 0, 0.35);
  transform: scale(0);
  animation: bloom 0.9s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

.rose::after {
  content: "";
  position: absolute;
  inset: 14px;
  border-radius: 50%;
  border: 2px solid rgba(255, 214, 224, 0.55);
}

.rose-center { top: 24px; left: 87px; animation-delay: 0.2s; z-index: 4; }
.rose-back-left { top: 10px; left: 42px; animation-delay: 0.35s; z-index: 2; }
.rose-back-right { top: 10px; left: 132px; animation-delay: 0.4s; z-index: 2; }
.rose-front-left { top: 62px; left: 54px; animation-delay: 0.5s; z-index: 5; }
.rose-front-right { top: 62px; left: 120px; animation-delay: 0.55s; z-index: 5; }

.lily {
  position: absolute;
  top: 6px;
  width: 78px;
  height: 78px;
  border-radius: 50%;
  background: radial-gradient(circle, #fffdfd 45%, #f7b2bd 100%);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.28);
  transform: scale(0);
  animation: bloom 0.95s cubic-bezier(0.22, 1, 0.36, 1) forwards;
  z-index: 1;
}

.lily-left { left: 12px; animation-delay: 0.45s; }
.lily-right { right: 12px; animation-delay: 0.5s; }

.stems {
  width: 14px;
  height: 85px;
  background: linear-gradient(to bottom, #40916c, #1b4332);
  margin-top: -12px;
  z-index: 2;
}

.wrapper {
  position: relative;
  width: 0;
  height: 0;
  border-left: 95px solid transparent;
  border-right: 95px solid transparent;
  border-top: 155px solid #e6ddd3;
  margin-top: -18px;
  filter: drop-shadow(0 12px 20px rgba(0, 0, 0, 0.45));
  z-index: 4;
}

.ribbon {
  position: absolute;
  top: -105px;
  left: -26px;
  width: 52px;
  height: 14px;
  background: #f4a261;
  border-radius: 999px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
}

@keyframes bloom {
  to {
    transform: scale(1);
  }
}

@keyframes popIn {
  from {
    opacity: 0;
    transform: translateY(-16px) scale(0.97);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@keyframes floatBouquet {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-7px);
  }
}
const petalsLayer = document.getElementById("petals-layer");

function spawnPetal() {
  const petal = document.createElement("div");
  petal.className = "petal";

  const leftPercent = Math.random() * 100;
  const duration = 4.5 + Math.random() * 4.0;
  const sizeScale = 0.7 + Math.random() * 0.75;
  const drift = (Math.random() - 0.5) * 140;

  petal.style.left = `${leftPercent}%`;
  petal.style.width = `${14 * sizeScale}px`;
  petal.style.height = `${10 * sizeScale}px`;
  petal.style.setProperty("--drift", `${drift}px`);
  petal.style.animationDuration = `${duration}s`;

  petalsLayer.appendChild(petal);

  setTimeout(() => {
    petal.remove();
  }, duration * 1000);
}

for (let i = 0; i < 14; i++) {
  setTimeout(spawnPetal, i * 250);
}

setInterval(spawnPetal, 450);
# Meow Bouquet Letter

Animated bouquet with falling petals and a letter box message.

## Push to GitHub

```bash
git init
git add index.html style.css script.js README.md
git commit -m "Add bouquet and letter box animation"
git branch -M main
git remote add origin [https://github.com/](https://github.com/)<your-username>/meow-bouquet-letter.git
git push -u origin main
