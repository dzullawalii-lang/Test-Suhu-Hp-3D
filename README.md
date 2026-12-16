# Test-Suhu-Hp-3D
Test suhu HP 3d (simulation)
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UJI PANAS HP 3D</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#0a0a12;color:white;margin:0;padding:16px;text-align:center;overflow-x:hidden}
.status{display:flex;justify-content:space-between;max-width:420px;margin:0 auto;font-size:13px;opacity:.8}
h1{font-size:18px;margin:10px 0 2px} p.sub{opacity:.6;font-size:12px;margin:0}
.phone-select{display:flex;gap:10px;justify-content:center;margin:16px 0}
.phone-select button{padding:10px 18px;border-radius:20px;border:2px solid #333;background:#1a1a28;color:white;cursor:pointer;font-weight:bold}
.phone-select button.active{background:#ff3d00;border-color:#ff3d00}
.stage{position:relative;width:300px;height:560px;margin:10px auto;perspective:1000px}
.phone{width:230px;height:480px;border-radius:38px;position:absolute;left:35px;top:20px;transition:0.3s;overflow:hidden;border:6px solid #111;box-shadow:0 20px 50px rgba(0,0,0,.6);transform:rotateY(-12deg);background:#1e88e5}
.phone.vivo{background:linear-gradient(160deg,#3bb6ff,#0b4fd8 60%,#081a4a)}
.phone.redmagic{background:linear-gradient(160deg,#222,#000);border:6px solid #222}
.camera{position:absolute;top:18px;left:18px;width:92px;height:92px;background:rgba(255,255,255,.25);border-radius:22px;padding:8px;display:grid;grid-template-columns:1fr 1fr;gap:6px;backdrop-filter:blur(2px)}
.redmagic .camera{left:50%;transform:translateX(-50%);top:18px;width:70px;height:180px;grid-template-columns:1fr;border-radius:40px;background:#111}
.lens{border-radius:50%;background:radial-gradient(circle at 35% 35%,#444,#000 70%);border:2px solid #999}
.lens.main{grid-column:span 2;width:38px;height:38px;margin:auto}
.redmagic .lens.main{grid-column:span 1;width:38px;height:38px}
.fan{position:absolute;top:250px;left:50%;transform:translateX(-50%);width:110px;height:110px;border-radius:50%;background:conic-gradient(#333,#666,#333,#666,#333);display:none;align-items:center;justify-content:center;font-weight:bold;font-size:11px;color:#00e5ff}
.redmagic .fan{display:flex}
.logo{position:absolute;bottom:30px;left:50%;transform:translateX(-50%);font-weight:900;letter-spacing:3px;opacity:.9}
.heat{position:absolute;inset:0;background:radial-gradient(circle at 50% 85%,rgba(255,60,0,.9),transparent 70%);opacity:0;pointer-events:none;transition:.2s}
.smoke{position:absolute;top:-10px;left:50%;font-size:28px;opacity:0;animation:smoke 1s infinite}
@keyframes smoke{0%{transform:translateY(0);opacity:.8}100%{transform:translateY(-30px);opacity:0}}
.explode{position:absolute;inset:0;display:none;align-items:center;justify-content:center;font-size:80px;background:rgba(255,80,0,.7);z-index:5}
.shake{animation:shake .1s infinite}
@keyframes shake{0%{transform:translateX(0)}50%{transform:translateX(3px)}100%{transform:translateX(-3px)}}
.controls{max-width:420px;margin:10px auto;background:#151525;padding:16px;border-radius:16px}
input[type=range]{width:100%;accent-color:#ff3d00}
.labels{display:flex;justify-content:space-between;font-size:11px;opacity:.7}
.temp{font-size:42px;font-weight:900;margin:6px 0}
.status-text{font-weight:bold;padding:6px 12px;border-radius:20px;display:inline-block}
.btns{display:flex;gap:10px;margin-top:12px}
.btns button{flex:1;padding:12px;border:none;border-radius:12px;font-weight:bold;cursor:pointer}
.reset{background:#333;color:white}.auto{background:#ff3d00;color:white}
small{opacity:.5}
</style>
</head>
<body>
<div class="status"><span>19:42</span><span>📶 📡 🔋 87%</span></div>
<h1>TAMPILAN BELAKANG / UJI PANAS</h1>
<p class="sub">Pilih HP lu dulu bro</p>

<div class="phone-select">
<button id="btnVivo" class="active" onclick="pilih('vivo')">VIVO Y33t</button>
<button id="btnRed" onclick="pilih('redmagic')">RED MAGIC</button>
</div>

<div class="stage">
<div id="phone" class="phone vivo">
<div class="camera"><div class="lens main"></div><div class="lens"></div><div class="lens"></div></div>
<div class="fan" id="fan">🌀 FAN<br>COOLING</div>
<div class="logo" id="logo">vivo</div>
<div class="heat" id="heat"></div>
<div class="smoke" id="smoke">💨</div>
<div class="explode" id="explode">💥</div>
</div>
</div>

<div class="controls">
<div class="temp"><span id="tempVal">20</span>°C</div>
<div><span class="status-text" id="statusText" style="background:#00c853">DINGIN 🧊</span></div>
<div style="margin-top:12px">PANAS MAKS · 120°C</div>
<input type="range" id="slider" min="20" max="120" value="20" oninput="update(this.value)">
<div class="labels"><span>DINGIN</span><span>PANAS</span><span>MELEDAK</span></div>
<div class="btns">
<button class="reset" onclick="resetHp
