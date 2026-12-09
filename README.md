<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
  <meta name="theme-color" content="#071d2b">
  <title>Skipper - Pilotage</title>
  <link rel="stylesheet" href="style.css">

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: Arial, sans-serif;
      color: #eefaff;
      background: linear-gradient(145deg, #061725, #103b50);
    }

    header {
      padding: 22px 18px;
      text-align: center;
      background: rgba(3, 17, 29, 0.9);
      border-bottom: 2px solid #21b6c8;
    }

    header h1 {
      margin: 0 0 12px;
      font-size: 27px;
      letter-spacing: 1px;
    }

    #status {
      display: block;
      margin-bottom: 14px;
      color: #ffca65;
      font-size: 14px;
    }

    button {
      border: none;
      border-radius: 12px;
      padding: 13px 20px;
      color: #062033;
      background: #35c5d5;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 4px 12px #0005;
    }

    button:active {
      transform: scale(0.97);
    }

    main {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
      max-width: 900px;
      margin: 25px auto;
      padding: 0 15px;
    }

    .zone {
      min-width: 0;
      padding: 20px 12px;
      text-align: center;
      background: rgba(15, 49, 71, 0.95);
      border: 1px solid #28647c;
      border-radius: 20px;
      box-shadow: 0 8px 25px #0004;
    }

    .zone h2 {
      margin: 0 0 18px;
      color: #62dce8;
      font-size: 21px;
      text-transform: uppercase;
      letter-spacing: 2px;
    }

    #wheelBox {
      width: min(100%, 230px);
      margin: 0 auto 12px;
      padding: 8px;
      border-radius: 50%;
      background: radial-gradient(circle, #1d5268, #09283a);
      touch-action: none;
    }

    #wheelSvg {
      display: block;
      width: 100%;
      height: auto;
      overflow: visible;
    }

    #wheel {
      transform-origin: 100px 100px;
    }

    .readout {
      margin: 15px 0;
      padding: 12px;
      border-radius: 10px;
      color: #ffffff;
      background: #082538;
      font-size: 19px;
      font-weight: bold;
    }

    #btnCenter {
      background: #f0bd58;
    }

    #throttle {
      position: relative;
      width: 76px;
      height: 245px;
      margin: 0 auto 15px;
      overflow: hidden;
      border: 3px solid #6b9cad;
      border-radius: 20px;
      background: #092638;
      touch-action: none;
    }

    #track {
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, #168b70, #35c5a5);
      opacity: 0.65;
    }

    #lblFwd, #lblBack {
      position: absolute;
      left: 0;
      z-index: 2;
      width: 100%;
      font-size: 11px;
      font-weight: bold;
      pointer-events: none;
    }

    #lblFwd {
      top: 8px;
    }

    #lblBack {
      bottom: 8px;
    }

    #handle {
      position: absolute;
      z-index: 3;
      left: 5px;
      width: 60px;
      height: 28px;
      border: 3px solid #ffffff;
      border-radius: 9px;
      background: #f2c15f;
      box-shadow: 0 2px 8px #0008;
      touch-action: none;
    }

    #btnStop {
      width: 100%;
      max-width: 150px;
      color: white;
      background: #e05252;
    }

    details {
      max-width: 870px;
      margin: 20px auto;
      padding: 15px;
      color: #d9f5ff;
      background: #0b2b3d;
      border: 1px solid #28647c;
      border-radius: 14px;
    }

    summary {
      font-weight: bold;
      cursor: pointer;
    }

    .filebox {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 15px;
    }

    #progress {
      width: 100%;
    }

    #log {
      max-height: 150px;
      overflow: auto;
      white-space: pre-wrap;
    }

    @media (max-width: 600px) {
      main {
        gap: 10px;
        margin-top: 15px;
        padding: 0 9px;
      }

      .zone {
        padding: 16px 8px;
      }

      .zone h2 {
        font-size: 16px;
      }

      #throttle {
        height: 220px;
      }

      header h1 {
        font-size: 23px;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>⛵ SKIPPER</h1>
  <span id="status">● Non connecté</span>
  <button id="btnConnect">Connecter le micro:bit</button>
</header>

<main>

  <section class="zone">
    <h2>🧭 Direction</h2>

    <div id="wheelBox">
      <svg id="wheelSvg" viewBox="0 0 200 200">
        <g id="wheel">
          <g stroke="#6e4a1f" stroke-width="7" stroke-linecap="round">
            <line x1="100" y1="100" x2="100" y2="12"/>
            <line x1="100" y1="100" x2="162" y2="38"/>
            <line x1="100" y1="100" x2="188" y2="100"/>
            <line x1="100" y1="100" x2="162" y2="162"/>
            <line x1="100" y1="100" x2="100" y2="188"/>
            <line x1="100" y1="100" x2="38" y2="162"/>
            <line x1="100" y1="100" x2="12" y2="100"/>
            <line x1="100" y1="100" x2="38" y2="38"/>
          </g>

          <circle cx="100" cy="100" r="62" fill="none"
            stroke="#b5803f" stroke-width="14"/>

          <circle cx="100" cy="100" r="62" fill="none"
            stroke="#6e4a1f" stroke-width="2"/>

          <g fill="#b5803f" stroke="#6e4a1f" stroke-width="2">
            <circle cx="100" cy="12" r="8" fill="#22b8cf"/>
            <circle cx="162" cy="38" r="8"/>
            <circle cx="188" cy="100" r="8"/>
            <circle cx="162" cy="162" r="8"/>
            <circle cx="100" cy="188" r="8"/>
            <circle cx="38" cy="162" r="8"/>
            <circle cx="12" cy="100" r="8"/>
            <circle cx="38" cy="38" r="8"/>
          </g>

          <circle cx="100" cy="100" r="16"
            fill="#d9a05b" stroke="#6e4a1f" stroke-width="3"/>
        </g>
      </svg>
    </div>

    <div class="readout" id="rudderVal">Droit</div>
    <button id="btnCenter">Recentrer le safran</button>
  </section>

  <section class="zone">
    <h2>⚡ Moteur</h2>

    <div id="throttle">
      <div id="track"></div>
      <span id="lblFwd">100 %</span>
      <span id="lblBack">ARRÊT</span>
      <div id="handle" style="top: calc(100% - 18px)"></div>
    </div>

    <div class="readout" id="motorVal">Arrêt</div>
    <button id="btnStop">ARRÊT MOTEUR</button>
  </section>

</main>

<details>
  <summary>⚙️ Fichiers et journal technique</summary>

  <div class="filebox">
    <input type="file" id="file" disabled>
    <button id="btnSend" disabled>Envoyer</button>
    <progress id="progress" value="0" max="100"></progress>
  </div>

  <pre id="log"></pre>
</details>

<script src="script.js"></script>

</body>
</html>
