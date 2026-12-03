# tense-boxes
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Science Verb Tense Machine</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700&family=Playfair+Display:ital,wght@0,600;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --bg-color: #EDE8E0;
    --panel-bg: #F8F5F0;
    --primary: #B37D5D;
    --primary-dark: #8C5C42;
    --text-main: #3D332F;
    --text-light: #7A6E68;
    --border: #DCD3C8;
    --accent-green: #7D8C78;
    --accent-red: #C06A62;
    --accent-gold: #D4AF37;
  }

  * { box-sizing: border-box; }
  body { 
    font-family: "Georgia", "Noto Serif SC", "Times New Roman", serif; 
    max-width: 1100px; margin: 0 auto; padding: 20px 16px 60px; 
    color: var(--text-main); 
    background-color: var(--bg-color);
    background-image: radial-gradient(var(--border) 1px, transparent 1px);
    background-size: 20px 20px;
  }
  
  h1 { font-family: "Playfair Display", serif; font-size: 1.8rem; margin: 0 0 8px; color: var(--primary-dark); letter-spacing: 1px; text-align: center; }
  .sub { color: var(--text-light); font-size: 14px; margin-bottom: 20px; font-style: italic; text-align: center; }
  
  .panel { 
    background: var(--panel-bg); border-radius: 16px; padding: 24px; 
    box-shadow: 0 4px 20px rgba(140, 92, 66, 0.08); 
    border: 1px solid var(--border);
    margin-bottom: 20px; position: relative; overflow: hidden;
  }
  .panel::before {
    content: ''; position: absolute; width: 150px; height: 150px; border-radius: 50%;
    border: 1px solid rgba(179, 125, 93, 0.15); top: -75px; right: -75px; pointer-events: none;
  }
  .panel::after {
    content: ''; position: absolute; width: 100px; height: 100px; border-radius: 50%;
    border: 1px solid rgba(179, 125, 93, 0.1); bottom: -50px; left: -50px; pointer-events: none;
  }

  label { font-size: 14px; color: var(--text-main); font-weight: 600; display: block; margin-bottom: 6px; }
  input[type=text], input[type=number], select { 
    padding: 9px 12px; border: 1.5px solid var(--border); border-radius: 10px; 
    font-size: 14px; background: #fff; color: var(--text-main); font-family: inherit; outline: none;
    width: 100%;
  }
  input[type=text]:focus, input[type=number]:focus, select:focus { border-color: var(--primary); }
  
  button { 
    padding: 10px 16px; border: none; border-radius: 10px; 
    background: var(--primary); color: #fff; font-size: 14px; font-weight: 600;
    font-family: "Noto Serif SC", serif; cursor: pointer; transition: 0.2s;
    box-shadow: 0 2px 6px rgba(179, 125, 93, 0.3);
  }
  button:hover { filter: brightness(1.08); transform: translateY(-1px); }
  button:active { transform: translateY(1px); }
  button.ghost { background: transparent; color: var(--primary); border: 1.5px solid var(--primary); box-shadow: none; }
  button.good { background: var(--accent-green); box-shadow: 0 2px 6px rgba(125, 140, 120, 0.3); }
  button.bad { background: var(--accent-red); box-shadow: 0 2px 6px rgba(192, 106, 98, 0.3); }
  .hidden { display: none !important; }

  /* === 初始页面 (Landing) === */
  #landingView {
    max-width: 500px; margin: 60px auto; text-align: center;
  }
  .role-tabs { display: flex; gap: 10px; margin-bottom: 20px; }
  .role-tabs button { flex: 1; border-radius: 12px; padding: 14px; font-size: 16px; }
  .role-tabs button.active { background: var(--primary-dark); }
  .login-form { display: flex; flex-direction: column; gap: 16px; text-align: left; }

  /* === 倒计时 === */
  .timer-display {
    position: fixed; top: 20px; right: 20px; z-index: 1000;
    background: var(--panel-bg); border: 2px solid var(--primary);
    padding: 10px 18px; border-radius: 30px;
    font-family: monospace; font-size: 1.3rem; font-weight: 700; color: var(--primary-dark);
    box-shadow: 0 4px 15px rgba(140, 92, 66, 0.15);
    display: flex; align-items: center; gap: 8px;
  }
  .timer-display.warning { color: var(--accent-red); border-color: var(--accent-red); animation: pulse 1s infinite; }
  @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.6; } }

  /* === 转盘 & 老虎机 === */
  .teacher-grid { display: grid; grid-template-columns: 320px 1fr; gap: 30px; position: relative; z-index: 2; }
  @media (max-width: 760px) { .teacher-grid { grid-template-columns: 1fr; } }

  .wheel-wrap { position: relative; width: 240px; height: 240px; margin: 10px auto 20px; }
  .wheel { 
    width: 100%; height: 100%; border-radius: 50%; position: relative;
    background: conic-gradient(#B37D5D 0 72deg, #D3A588 72deg 144deg, #8C9C88 144deg 216deg, #A89F91 216deg 288deg, #D9C7B8 288deg 360deg);
    transition: transform 4.2s cubic-bezier(.17,.67,.12,1);
    box-shadow: 0 8px 24px rgba(140, 92, 66, 0.2); border: 4px solid #fff;
  }
  .wheel::after { content:''; position:absolute; inset:38%; background:#fff; border-radius:50%; box-shadow: inset 0 2px 8px rgba(0,0,0,.1); }
  .wheel-labels { position: absolute; inset: 0; pointer-events: none; }
  .wheel-labels span { position: absolute; left: 50%; top: 50%; font-size: 11px; font-weight: 700; color: #fff; text-shadow: 0 1px 3px rgba(0,0,0,.4); white-space: nowrap; letter-spacing: 0.5px; }
  .pointer { position: absolute; top: -16px; left: 50%; transform: translateX(-50%); font-size: 24px; color: var(--primary-dark); z-index: 3; }
  .topic-result { text-align: center; font-weight: 700; font-size: 18px; color: var(--primary-dark); margin: 10px 0 16px; font-family: "Playfair Display", serif; }

  .slot { 
    background: #3D332F; color: #E8D5C4; border-radius: 12px; padding: 16px 20px; 
    font-family: "Courier New", monospace; font-size: 24px; font-weight: bold; text-align: center; 
    min-height: 64px; display: flex; align-items: center; justify-content: center; 
    box-shadow: inset 0 4px 12px rgba(0,0,0,0.5); border: 2px solid #5C4A43; margin-top: 10px;
    letter-spacing: 1px; cursor: pointer; transition: transform 0.1s, filter 0.2s; user-select: none;
  }
  .slot:hover { filter: brightness(1.15); }
  .slot:active { transform: scale(0.98); }
  .slot.spinning { color: #D3A588; cursor: default; pointer-events: none; }

  .diff-row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-bottom: 12px; }
  .diff-pill { padding: 6px 14px; border: 1.5px solid var(--border); background: #fff; color: var(--text-light); font-weight: 600; border-radius: 20px; cursor: pointer; font-size: 13px; transition: 0.2s; font-family: inherit; }
  .diff-pill.active { border-color: var(--primary); background: var(--primary); color: #fff; }
  .pool-info { font-size: 13px; color: var(--text-light); margin-bottom: 12px; font-style: italic; }

  .passive-toggle { display: flex; align-items: center; gap: 10px; margin: 16px 0; padding: 12px 16px; background: #F0EAE3; border-radius: 12px; border: 1px solid var(--border); }
  .passive-toggle input { width: 18px; height: 18px; cursor: pointer; accent-color: var(--primary); }
  .passive-toggle label { margin-bottom: 0; cursor: pointer; color: var(--primary-dark); }

  /* === 盲盒卡片 === */
  .box-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(330px, 1fr)); gap: 20px; position: relative; z-index: 2; }
  .box { 
    background: #fff; border: 1.5px solid var(--border); border-radius: 16px; padding: 20px; 
    position: relative; overflow: hidden; transition: 0.3s; box-shadow: 0 4px 12px rgba(140, 92, 66, 0.05);
  }
  .box.opened { border-color: var(--primary); box-shadow: 0 6px 16px rgba(140, 92, 66, 0.12); }
  .box.celebrating { border-color: var(--accent-gold); animation: gold-pulse 0.8s ease-in-out infinite; }
  .box.locked { background: #F0EAE3; border-style: dashed; opacity: 0.7; }
  @keyframes gold-pulse { 0%, 100% { box-shadow: 0 0 0 0 rgba(212, 175, 55, 0); } 50% { box-shadow: 0 0 0 8px rgba(212, 175, 55, 0.3); } }
  
  .box h3 { margin: 0 0 12px; font-size: 1.1rem; font-family: "Playfair Display", serif; color: var(--primary-dark); }
  .box h3 .en { font-style: italic; }
  .voice-badge { display:inline-block; font-size: 11px; font-weight: 700; padding: 3px 8px; border-radius: 999px; vertical-align: middle; margin-left: 8px; letter-spacing: 0.5px; }
  .voice-active { background: #E8F0E5; color: var(--accent-green); }
  .voice-passive { background: #F5E4E3; color: var(--accent-red); }
  
  .blind { text-align: center; padding: 30px 0; }
  .blind .gift { font-size: 48px; display: block; margin-bottom: 12px; filter: drop-shadow(0 4px 6px rgba(0,0,0,0.1)); }
  .blind b { font-size: 18px; color: var(--primary-dark); font-family: "Playfair Display", serif; }
  
  .stage { border-top: 1px dashed var(--border); padding: 14px 0 6px; }
  .stage:first-of-type { border-top: none; }
  .stage-label { font-size: 12px; font-weight: 700; color: var(--text-light); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; font-family: "Playfair Display", serif; }
  .stage p { margin: 0 0 10px; font-size: 14px; line-height: 1.6; color: var(--text-main); }
  
  .cue-options { display: flex; flex-wrap: wrap; gap: 8px; margin: 8px 0 12px; }
  .cue-option { padding: 8px 14px; border: 1.5px solid var(--border); border-radius: 20px; cursor: pointer; font-size: 13px; background: #fff; user-select: none; transition: 0.2s; color: var(--text-light); }
  .cue-option:hover { border-color: var(--primary); color: var(--primary); }
  .cue-option.selected { background: var(--primary); color: #fff; border-color: var(--primary); }
  .cue-option.locked { opacity: 0.6; cursor: default; }
  
  .msg { font-size: 14px; font-weight: 600; margin-top: 8px; }
  .ok { color: var(--accent-green); }
  .no { color: var(--accent-red); }
  .wait { color: #D3A588; }
  .hint { color: var(--text-light); font-size: 13px; line-height: 1.6; margin-bottom: 12px; font-style: italic; }
  .subject-tag { display: inline-block; background: #F0EAE3; color: var(--primary-dark); border-radius: 6px; padding: 2px 8px; font-weight: 700; }

  /* === 烟花 === */
  .firework-overlay {
    position: absolute; inset: 0; pointer-events: none; overflow: hidden;
    border-radius: 16px; z-index: 20; background: rgba(240, 234, 227, 0.4); backdrop-filter: blur(1px);
  }
  .firework-overlay::before {
    content: '🎉 Box Complete!'; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    font-size: 22px; font-weight: 900; color: var(--primary-dark); text-shadow: 0 2px 10px rgba(255,255,255,0.9);
    z-index: 25; letter-spacing: 0.5px; animation: pop 0.6s ease-out; white-space: nowrap; font-family: "Playfair Display", serif;
  }
  @keyframes pop { 0% { transform: translate(-50%, -50%) scale(0); } 70% { transform: translate(-50%, -50%) scale(1.1); } 100% { transform: translate(-50%, -50%) scale(1); } }
  .particle { position: absolute; border-radius: 50%; animation: burst 0.95s cubic-bezier(.2,.7,.3,1) forwards; will-change: transform, opacity; }
  @keyframes burst { 0% { transform: translate(-50%, -50%) scale(1); opacity: 1; } 100% { transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(0); opacity: 0; } }
  
  .celebrate-badge {
    position: absolute; top: 12px; right: 14px; z-index: 21;
    background: linear-gradient(135deg, #F3E5AB, #D4AF37); color: #5C4A43;
    font-weight: 800; font-size: 12px; padding: 4px 12px; border-radius: 999px;
    box-shadow: 0 2px 8px rgba(212, 175, 55, 0.4); letter-spacing: 0.5px;
  }

  /* === 老师审阅 === */
  .box-status-list { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 20px; }
  .status-pill { background: #fff; border: 1px solid var(--border); padding: 6px 12px; border-radius: 8px; font-size: 13px; }
  .status-pill.claimed { border-color: var(--primary); background: #F0EAE3; }
  
  .review-card { border: 1.5px solid var(--border); border-radius: 14px; padding: 16px; margin-bottom: 16px; background: #fff; box-shadow: 0 2px 8px rgba(0,0,0,0.02); }
  .review-card h4 { margin: 0 0 10px; font-size: 1.05rem; color: var(--primary-dark); font-family: "Playfair Display", serif; display: flex; justify-content: space-between; }
  .review-card .line { font-size: 14px; margin: 6px 0; color: var(--text-light); }
  .review-card .line b { color: var(--text-main); font-weight: 600; }
  .history-block { background: #F8F5F0; border-radius: 8px; padding: 10px 14px; margin: 8px 0; font-size: 13px; color: var(--text-main); border: 1px solid var(--border); }
  .history-block b { color: var(--primary-dark); }
  .history-block .wrong-item { display: inline-block; background: #F5E4E3; color: var(--accent-red); border-radius: 4px; padding: 2px 8px; margin: 3px 6px 3px 0; }
  .history-block .ok-item { display: inline-block; background: #E8F0E5; color: var(--accent-green); border-radius: 4px; padding: 2px 8px; margin: 3px 6px 3px 0; }
  
  .progress-bar { display: flex; gap: 10px; font-size: 12px; font-weight: 700; color: #aaa; margin-bottom: 12px; }
  .progress-bar .step.done { color: var(--accent-green); }
  .progress-bar .step.err { color: var(--accent-red); }
</style>
</head>
<body>

<!-- 倒计时 -->
<div class="timer-display hidden" id="timerDisplay">
  <span>⏳</span> <span id="timerText">00:00</span>
</div>

<!-- ================= 初始页面 ================= -->
<div id="landingView">
  <h1>🧪 Science Verb Machine</h1>
  <div class="sub">Interactive grammar practice for science topics</div>
  
  <div class="panel">
    <div class="role-tabs">
      <button id="tabTeacher" class="active" onclick="switchRole('teacher')">👩‍🏫 Teacher</button>
      <button id="tabStudent" onclick="switchRole('student')">🧑‍🎓 Student</button>
    </div>

    <!-- 老师登录 -->
    <div id="loginTeacher" class="login-form">
      <div>
        <label>Room Code</label>
        <input type="text" id="teacherRoomCode" placeholder="e.g. A1B2" maxlength="6" style="text-transform:uppercase;">
      </div>
      <button onclick="joinAsTeacher()" style="margin-top:10px;">Open Room →</button>
    </div>

    <!-- 学生登录 -->
    <div id="loginStudent" class="login-form hidden">
      <div>
        <label>Room Code</label>
        <input type="text" id="studentRoomCode" placeholder="Ask your teacher for the code" maxlength="6" style="text-transform:uppercase;">
      </div>
      <div>
        <label>Your Name</label>
        <input type="text" id="studentName" placeholder="e.g. Alice">
      </div>
      <button onclick="joinAsStudent()" style="margin-top:10px;">Join Room →</button>
    </div>
  </div>
</div>

<!-- ================= 老师界面 ================= -->
<div class="panel hidden" id="teacherView">
  <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:20px;">
    <h2 style="margin:0;font-size:1.2rem;font-family:'Playfair Display',serif;">Teacher Dashboard (Room: <span id="displayRoomCode" style="color:var(--primary)"></span>)</h2>
    <button class="ghost" onclick="leaveRoom()">Leave Room</button>
  </div>

  <h2 style="margin-top:0;font-size:1.1rem;font-family:'Playfair Display',serif;">1 · Choose a topic</h2>
  <div class="teacher-grid">
    <div>
      <div class="wheel-wrap">
        <div class="pointer">▼</div>
        <div class="wheel" id="wheel"><div class="wheel-labels" id="wheelLabels"></div></div>
      </div>
      <div style="text-align:center;margin-bottom:16px;"><button onclick="spinWheel()">🎡 Spin Topic</button></div>
      <div class="topic-result" id="topicResult">Physics</div>
      <label>Or pick directly:
        <select id="topicSelect" onchange="setTopic(this.value)" style="margin-top:8px;"></select>
      </label>
    </div>
    <div>
      <h2 style="margin-top:0;font-size:1.1rem;font-family:'Playfair Display',serif;">2 · Choose a verb</h2>
      <div class="diff-row">
        <span style="font-size:13px;color:var(--text-light);font-weight:600;">Difficulty:</span>
        <button class="diff-pill" data-d="0" onclick="setDifficulty(0)">All</button>
        <button class="diff-pill" data-d="1" onclick="setDifficulty(1)">Level 1</button>
        <button class="diff-pill" data-d="2" onclick="setDifficulty(2)">Level 2</button>
        <button class="diff-pill" data-d="3" onclick="setDifficulty(3)">Level 3</button>
      </div>
      <div class="pool-info" id="poolInfo"></div>

      <div class="passive-toggle">
        <input type="checkbox" id="passiveToggle" onchange="setPassive(this.checked)">
        <label for="passiveToggle">Allow passive voice boxes</label>
      </div>

      <p class="hint">Type any verb you like. Leave empty for random. Click the slot machine to spin.</p>
      <input type="text" id="verbInput" placeholder="Type a verb..." style="margin-bottom:10px;">
      <div class="slot" id="slot" onclick="spinSlot()" title="Click to spin">Click to spin 🎰</div>
      
      <h2 style="margin-top:26px;font-size:1.1rem;font-family:'Playfair Display',serif;">3 · Generate the round</h2>
      <div style="display:flex;gap:16px;flex-wrap:wrap;align-items:center;">
        <label style="margin-bottom:0;">Boxes:
          <input type="number" id="boxCount" min="1" max="12" value="5" style="width:60px;margin-left:6px;">
        </label>
        <label style="margin-bottom:0;">Time limit (min):
          <input type="number" id="timeLimitInput" min="1" max="120" value="10" style="width:60px;margin-left:6px;">
        </label>
        <button onclick="generateRound()" style="padding:10px 20px;font-size:15px;">Generate Boxes →</button>
      </div>
    </div>
  </div>
</div>

<div class="panel hidden" id="teacherReviewPanel">
  <h2 style="margin-top:0;font-size:1.2rem;font-family:'Playfair Display',serif;">📝 Student Progress</h2>
  
  <div id="boxStatusContainer" class="box-status-list"></div>
  <div id="teacherReview"></div>
</div>

<!-- ================= 学生界面 ================= -->
<div class="panel hidden" id="studentView">
  <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:20px;">
    <h2 style="margin:0;font-size:1.2rem;font-family:'Playfair Display',serif;">Student: <span id="displayStudentName" style="color:var(--primary)"></span></h2>
    <button class="ghost" onclick="leaveRoom()">Leave Room</button>
  </div>

  <p class="hint">Complete <b>Stage 1</b>, then <b>Stage 2</b>, then <b>Stage 3</b>. Once you open a box, it's yours!</p>
  <p class="hint" id="studentInfo" style="font-size:15px;color:var(--primary-dark);"></p>
  <div class="box-grid" id="boxes"></div>
</div>

<script>
const TOPICS = ['Physics', 'Chemistry', 'Geography', 'Human Body', 'Plants & Animals'];

// 彻底修复黑体问题，并确保生物话题纯粹
const VERB_BANK = {
  'Physics': [
    { v:'evaporate', agents:['The water','The puddle','The liquid'], patients:[], level:2 },
    { v:'melt', agents:['The ice','The snow','The butter'], patients:[], level:1 },
    { v:'freeze', agents:['The water','The lake','The liquid'], patients:[], level:1 },
    { v:'condense', agents:['The steam','The vapor','The gas'], patients:[], level:2 },
    { v:'reflect', agents:['The mirror','The metal surface','The water surface'], patients:['light'], level:2 },
    { v:'refract', agents:['The prism','The glass','The lens'], patients:['light'], level:3 },
    { v:'conduct', agents:['The metal','The wire','The copper'], patients:['electricity','heat'], level:2 },
    { v:'vibrate', agents:['The string','The drum','The membrane'], patients:[], level:2 },
    { v:'radiate', agents:['The sun','The heater','The star'], patients:['heat','light'], level:2 },
    { v:'expand', agents:['The gas','The metal','The balloon'], patients:[], level:1 },
    { v:'contract', agents:['The material','The metal','The gas'], patients:[], level:2 },
    { v:'accelerate', agents:['The object','The car','The ball'], patients:[], level:2 },
    { v:'decelerate', agents:['The car','The object','The ball'], patients:[], level:3 },
    { v:'oscillate', agents:['The pendulum','The wave','The spring'], patients:[], level:3 },
    { v:'rotate', agents:['The Earth','The wheel','The motor'], patients:[], level:2 },
    { v:'revolve', agents:['The planet','The moon','The satellite'], patients:[], level:3 },
    { v:'orbit', agents:['The satellite','The moon','The planet'], patients:['the Earth'], level:2 },
    { v:'attract', agents:['The magnet','Gravity','The charge'], patients:['the iron','the metal'], level:1 },
    { v:'repel', agents:['The magnet','The charge','The field'], patients:['the magnet','the object'], level:3 },
    { v:'compress', agents:['The piston','The pump','The press'], patients:['the gas','the air'], level:2 },
    { v:'transmit', agents:['The wire','The cable','The antenna'], patients:['electricity','the signal'], level:2 },
    { v:'absorb', agents:['The surface','The material','The dark surface'], patients:['heat','light'], level:1 }, // 替换了 black body
    { v:'emit', agents:['The lamp','The star','The LED'], patients:['light','heat'], level:2 },
    { v:'scatter', agents:['The particle','The surface','The atmosphere'], patients:['light'], level:2 },
    { v:'diffract', agents:['The slit','The grating','The edge'], patients:['light','the wave'], level:3 },
    { v:'polarize', agents:['The filter','The material','The crystal'], patients:['light'], level:3 },
    { v:'magnify', agents:['The lens','The microscope','The telescope'], patients:['the image'], level:2 },
    { v:'focus', agents:['The lens','The mirror','The eye'], patients:['light','the beam'], level:1 },
    { v:'deflect', agents:['The magnet','The field','The prism'], patients:['the beam','the electron'], level:3 },
    { v:'collide', agents:['The particles','The atoms','The cars'], patients:[], level:2 },
    { v:'bounce', agents:['The ball','The light','The sound'], patients:[], level:1 },
    { v:'swing', agents:['The pendulum','The rope','The gate'], patients:[], level:1 },
    { v:'spin', agents:['The top','The Earth','The turbine'], patients:[], level:1 },
    { v:'float', agents:['The object','The wood','The boat'], patients:[], level:1 },
    { v:'sink', agents:['The stone','The metal','The ship'], patients:[], level:1 },
    { v:'thaw', agents:['The ice','The snow','The ground'], patients:[], level:1 },
    { v:'sublimate', agents:['The ice','The solid','The snow'], patients:[], level:3 },
    { v:'ionize', agents:['The radiation','The flame','The spark'], patients:['the gas','the atom'], level:3 },
    { v:'charge', agents:['The battery','The generator','The solar panel'], patients:['the capacitor','the phone'], level:1 },
    { v:'discharge', agents:['The battery','The capacitor','The cloud'], patients:[], level:3 },
    { v:'generate', agents:['The generator','The turbine','The solar panel'], patients:['electricity','power'], level:2 },
    { v:'transfer', agents:['The conductor','The wave','The pipe'], patients:['heat','energy'], level:2 },
    { v:'amplify', agents:['The amplifier','The device','The speaker'], patients:['the signal','the sound'], level:3 },
    { v:'resonate', agents:['The chamber','The string','The cavity'], patients:[], level:3 },
    { v:'interfere', agents:['The waves','The beams','The signals'], patients:[], level:2 },
    { v:'disperse', agents:['The prism','The droplet','The fog'], patients:['light'], level:3 },
    { v:'propel', agents:['The engine','The rocket','The propeller'], patients:['the vehicle','the boat'], level:3 },
    { v:'lift', agents:['The wing','The balloon','The rotor'], patients:['the object','the plane'], level:1 },
    { v:'resist', agents:['The material','The circuit','The resistor'], patients:['the current','the force'], level:2 },
    { v:'heat', agents:['The burner','The sun','The heater'], patients:['the water','the metal'], level:1 }
  ],
  'Chemistry': [
    { v:'dissolve', agents:['The salt','The sugar','The powder'], patients:[], level:1 },
    { v:'react', agents:['The chemical','The acid','The metal'], patients:[], level:1 },
    { v:'oxidize', agents:['The oxygen','The air','The acid'], patients:['the iron','the metal'], level:3 },
    { v:'burn', agents:['The fire','The flame','The spark'], patients:['the fuel','the wood'], level:1 },
    { v:'combine', agents:['The heat','The catalyst','The reaction'], patients:['the elements','the atoms'], level:1 },
    { v:'boil', agents:['The heat','The burner','The flame'], patients:['the water','the liquid'], level:1 },
    { v:'neutralize', agents:['The base','The antacid','The alkali'], patients:['the acid'], level:3 },
    { v:'corrode', agents:['The acid','The salt water','The oxygen'], patients:['the metal','the iron'], level:3 },
    { v:'catalyze', agents:['The enzyme','The catalyst','The metal'], patients:['the reaction'], level:3 },
    { v:'precipitate', agents:['The reagent','The chemical','The heat'], patients:['the solid','the salt'], level:3 },
    { v:'evaporate', agents:['The heat','The sun','The burner'], patients:['the water','the solvent'], level:2 },
    { v:'condense', agents:['The cold','The cooler','The glass'], patients:['the vapor','the gas'], level:2 },
    { v:'sublime', agents:['The heat','The vacuum','The sun'], patients:['the solid','the ice'], level:3 },
    { v:'mix', agents:['The stirrer','The chemist','The machine'], patients:['the chemicals','the solutions'], level:1 },
    { v:'stir', agents:['The stirrer','The chemist','The machine'], patients:['the mixture','the solution'], level:1 },
    { v:'filter', agents:['The filter','The paper','The membrane'], patients:['the mixture','the solution'], level:2 },
    { v:'distill', agents:['The apparatus','The heat','The chemist'], patients:['the liquid','the mixture'], level:3 },
    { v:'extract', agents:['The solvent','The chemist','The machine'], patients:['the compound','the element'], level:2 },
    { v:'purify', agents:['The filter','The process','The machine'], patients:['the water','the substance'], level:2 },
    { v:'dilute', agents:['The water','The solvent','The chemist'], patients:['the acid','the solution'], level:3 },
    { v:'concentrate', agents:['The heat','The process','The machine'], patients:['the solution','the acid'], level:3 },
    { v:'saturate', agents:['The solute','The salt','The chemist'], patients:['the solution','the water'], level:3 },
    { v:'crystallize', agents:['The solution','The liquid','The cold'], patients:['the salt','the solid'], level:3 },
    { v:'polymerize', agents:['The monomer','The chemical','The catalyst'], patients:['the compound'], level:3 },
    { v:'decompose', agents:['The heat','The bacteria','The light'], patients:['the compound','the material'], level:2 },
    { v:'synthesize', agents:['The plant','The chemist','The cell'], patients:['the protein','the compound'], level:3 },
    { v:'bond', agents:['The atom','The molecule','The ion'], patients:['the elements'], level:2 },
    { v:'ionize', agents:['The acid','The radiation','The water'], patients:['the molecule'], level:3 },
    { v:'reduce', agents:['The agent','The chemical','The heat'], patients:['the oxide','the metal'], level:2 },
    { v:'displace', agents:['The metal','The ion','The acid'], patients:['the element'], level:3 },
    { v:'replace', agents:['The element','The atom','The ion'], patients:['the metal'], level:2 },
    { v:'adsorb', agents:['The surface','The charcoal','The material'], patients:['the gas','the chemical'], level:3 },
    { v:'release', agents:['The reaction','The cell','The battery'], patients:['the gas','energy'], level:1 },
    { v:'emit', agents:['The reaction','The lamp','The flame'], patients:['the gas','heat'], level:2 },
    { v:'ignite', agents:['The spark','The flame','The match'], patients:['the fuel','the gas'], level:3 },
    { v:'explode', agents:['The bomb','The mixture','The container'], patients:[], level:2 },
    { v:'effervesce', agents:['The mixture','The tablet','The solution'], patients:[], level:3 },
    { v:'ferment', agents:['The yeast','The bacteria','The enzyme'], patients:['the sugar','the mixture'], level:3 },
    { v:'decay', agents:['The material','The substance','The isotope'], patients:[], level:2 },
    { v:'rust', agents:['The iron','The metal','The steel'], patients:[], level:2 },
    { v:'tarnish', agents:['The silver','The metal','The copper'], patients:[], level:3 },
    { v:'titrate', agents:['The chemist','The burette','The student'], patients:['the solution','the acid'], level:3 },
    { v:'bleach', agents:['The chemical','The chlorine','The peroxide'], patients:['the cloth','the color'], level:2 },
    { v:'dye', agents:['The chemical','The pigment','The plant'], patients:['the cloth','the fabric'], level:1 },
    { v:'sterilize', agents:['The heat','The chemical','The steam'], patients:['the equipment','the water'], level:3 },
    { v:'coagulate', agents:['The heat','The acid','The enzyme'], patients:['the protein','the blood'], level:3 },
    { v:'emulsify', agents:['The egg','The agent','The soap'], patients:['the oil','the fat'], level:3 },
    { v:'combust', agents:['The engine','The fire','The furnace'], patients:['the fuel'], level:3 },
    { v:'hydrate', agents:['The water','The moisture','The steam'], patients:['the compound','the salt'], level:3 },
    { v:'dehydrate', agents:['The heat','The chemical','The sun'], patients:['the compound','the salt'], level:3 }
  ],
  'Geography': [
    { v:'erode', agents:['The river','The wind','The glacier'], patients:['the rock','the land'], level:2 },
    { v:'deposit', agents:['The river','The wind','The glacier'], patients:['sediment','the soil'], level:2 },
    { v:'flow', agents:['The lava','The river','The water'], patients:[], level:1 },
    { v:'rise', agents:['The sea level','The temperature','The water'], patients:[], level:1 },
    { v:'fall', agents:['The temperature','The sea level','The rain'], patients:[], level:1 },
    { v:'erupt', agents:['The volcano','The geyser','The vent'], patients:[], level:2 },
    { v:'weather', agents:['The wind','The rain','The frost'], patients:['the rock','the stone'], level:2 },
    { v:'overflow', agents:['The river','The lake','The stream'], patients:[], level:2 },
    { v:'circulate', agents:['The ocean current','The water','The air'], patients:[], level:2 },
    { v:'shift', agents:['The tectonic plate','The fault','The crust'], patients:[], level:2 },
    { v:'condense', agents:['The water vapor','The cloud','The moisture'], patients:[], level:2 },
    { v:'freeze', agents:['The lake','The river','The ground'], patients:[], level:1 },
    { v:'melt', agents:['The ice','The glacier','The snow'], patients:[], level:1 },
    { v:'evaporate', agents:['The water','The ocean','The lake'], patients:[], level:2 },
    { v:'precipitate', agents:['The cloud','The storm','The front'], patients:['the rain','the snow'], level:3 },
    { v:'flood', agents:['The river','The storm','The tide'], patients:['the valley','the land'], level:2 },
    { v:'submerge', agents:['The water','The flood','The sea'], patients:['the land','the city'], level:3 },
    { v:'sink', agents:['The land','The coastline','The crust'], patients:[], level:1 },
    { v:'uplift', agents:['The tectonic plate','The fault','The pressure'], patients:['the land','the rock'], level:3 },
    { v:'fold', agents:['The pressure','The tectonic plate','The crust'], patients:['the rock','the crust'], level:2 },
    { v:'fault', agents:['The pressure','The stress','The crust'], patients:['the rock','the crust'], level:3 },
    { v:'crystallize', agents:['The magma','The lava','The water'], patients:['the mineral','the rock'], level:3 },
    { v:'solidify', agents:['The magma','The lava','The water'], patients:[], level:3 },
    { v:'compact', agents:['The pressure','The weight','The glacier'], patients:['the sediment','the soil'], level:2 },
    { v:'cement', agents:['The mineral','The water','The pressure'], patients:['the sediment','the rock'], level:3 },
    { v:'accumulate', agents:['The sediment','The snow','The sand'], patients:[], level:2 },
    { v:'transport', agents:['The river','The wind','The glacier'], patients:['the sediment','the soil'], level:2 },
    { v:'carve', agents:['The river','The glacier','The wind'], patients:['the valley','the rock'], level:2 },
    { v:'widen', agents:['The river','The glacier','The wind'], patients:['the valley'], level:2 },
    { v:'deepen', agents:['The river','The glacier','The wind'], patients:['the valley'], level:2 },
    { v:'meander', agents:['The river','The stream','The current'], patients:[], level:3 },
    { v:'converge', agents:['The rivers','The plates','The currents'], patients:[], level:3 },
    { v:'diverge', agents:['The plates','The currents','The rivers'], patients:[], level:3 },
    { v:'subduct', agents:['The plate','The crust','The ocean'], patients:['the plate'], level:3 },
    { v:'spread', agents:['The lava','The seafloor','The plate'], patients:[], level:1 },
    { v:'dissolve', agents:['The water','The acid','The rain'], patients:['the rock','the limestone'], level:1 },
    { v:'seep', agents:['The water','The rain','The river'], patients:['the soil','the ground'], level:3 },
    { v:'permeate', agents:['The water','The rain','The liquid'], patients:['the soil','the rock'], level:3 },
    { v:'infiltrate', agents:['The water','The rain','The river'], patients:['the soil','the ground'], level:3 },
    { v:'drain', agents:['The river','The rain','The current'], patients:['the land','the soil'], level:2 },
    { v:'accrete', agents:['The material','The sediment','The lava'], patients:[], level:3 },
    { v:'metamorphose', agents:['The heat','The pressure','The crust'], patients:['the rock'], level:3 },
    { v:'wash', agents:['The rain','The river','The wave'], patients:['the soil','the sediment'], level:1 },
    { v:'drift', agents:['The continent','The plate','The iceberg'], patients:[], level:2 },
    { v:'migrate', agents:['The dune','The glacier','The river'], patients:[], level:2 },
    { v:'bend', agents:['The river','The stream','The current'], patients:[], level:1 },
    { v:'rotate', agents:['The Earth','The planet','The moon'], patients:[], level:2 },
    { v:'revolve', agents:['The Earth','The planet','The moon'], patients:['the Sun'], level:3 },
    { v:'orbit', agents:['The Earth','The satellite','The moon'], patients:['the Sun'], level:2 },
    { v:'tilt', agents:['The Earth','The axis','The planet'], patients:[], level:2 }
  ],
  'Human Body': [
    { v:'pump', agents:['The heart','The ventricle','The atrium'], patients:['blood'], level:1 },
    { v:'digest', agents:['The stomach','The intestine','The enzyme'], patients:['food'], level:1 },
    { v:'absorb', agents:['The intestine','The kidney','The cell'], patients:['water','nutrients'], level:1 },
    { v:'breathe', agents:['The lung','The diaphragm','The body'], patients:[], level:1 },
    { v:'circulate', agents:['The heart','The blood vessel','The body'], patients:['blood'], level:2 },
    { v:'contract', agents:['The muscle','The heart','The diaphragm'], patients:[], level:2 },
    { v:'secrete', agents:['The gland','The cell','The organ'], patients:['hormones','enzymes'], level:3 },
    { v:'filter', agents:['The kidney','The liver','The spleen'], patients:['blood','water'], level:2 },
    { v:'transmit', agents:['The nerve','The neuron','The brain'], patients:['signals'], level:2 },
    { v:'heal', agents:['The skin','The body','The cell'], patients:['the wound'], level:1 },
    { v:'regulate', agents:['The brain','The hypothalamus','The pancreas'], patients:['body temperature','blood sugar'], level:2 },
    { v:'produce', agents:['The liver','The gland','The bone marrow'], patients:['enzymes','hormones'], level:1 },
    { v:'inhale', agents:['The lung','The nose','The body'], patients:['oxygen','air'], level:3 },
    { v:'exhale', agents:['The lung','The mouth','The body'], patients:['carbon dioxide'], level:3 },
    { v:'swallow', agents:['The throat','The mouth','The body'], patients:['food','water'], level:1 },
    { v:'chew', agents:['The teeth','The jaw','The mouth'], patients:['food'], level:1 },
    { v:'blink', agents:['The eye','The eyelid','The body'], patients:[], level:1 },
    { v:'smell', agents:['The nose','The receptor','The brain'], patients:['the scent'], level:1 },
    { v:'taste', agents:['The tongue','The receptor','The brain'], patients:['the flavor'], level:1 },
    { v:'hear', agents:['The ear','The cochlea','The brain'], patients:['the sound'], level:1 },
    { v:'see', agents:['The eye','The retina','The brain'], patients:['the image'], level:1 },
    { v:'touch', agents:['The skin','The receptor','The hand'], patients:['the surface'], level:1 },
    { v:'sense', agents:['The nerve','The receptor','The brain'], patients:['the stimulus'], level:1 },
    { v:'react', agents:['The body','The immune system','The cell'], patients:['the allergen','the virus'], level:1 },
    { v:'fight', agents:['The immune system','The white blood cell','The antibody'], patients:['the infection','the virus'], level:1 },
    { v:'attack', agents:['The immune system','The antibody','The cell'], patients:['the virus','the bacteria'], level:1 },
    { v:'protect', agents:['The skin','The immune system','The bone'], patients:['the body','the organ'], level:1 },
    { v:'support', agents:['The bone','The skeleton','The cartilage'], patients:['the body','the organ'], level:1 },
    { v:'move', agents:['The muscle','The joint','The bone'], patients:['the bone','the limb'], level:1 },
    { v:'store', agents:['The liver','The fat cell','The muscle'], patients:['energy','fat'], level:1 },
    { v:'release', agents:['The gland','The cell','The muscle'], patients:['hormones','energy'], level:1 },
    { v:'break', agents:['The stomach','The enzyme','The teeth'], patients:['food','the nutrient'], level:1 },
    { v:'convert', agents:['The liver','The enzyme','The cell'], patients:['food','glucose'], level:2 },
    { v:'transport', agents:['The blood','The vessel','The cell'], patients:['oxygen','nutrients'], level:2 },
    { v:'carry', agents:['The blood','The vessel','The artery'], patients:['oxygen','nutrients'], level:1 },
    { v:'deliver', agents:['The blood','The artery','The cell'], patients:['oxygen','nutrients'], level:2 },
    { v:'remove', agents:['The kidney','The liver','The lung'], patients:['waste','toxins'], level:1 },
    { v:'excrete', agents:['The kidney','The bladder','The skin'], patients:['waste','urine'], level:3 },
    { v:'sweat', agents:['The skin','The gland','The body'], patients:['water','salt'], level:1 },
    { v:'shiver', agents:['The body','The muscle','The skin'], patients:[], level:2 },
    { v:'yawn', agents:['The body','The mouth','The brain'], patients:[], level:1 },
    { v:'sneeze', agents:['The nose','The body','The lung'], patients:[], level:1 },
    { v:'cough', agents:['The lung','The throat','The body'], patients:[], level:1 },
    { v:'pulse', agents:['The heart','The artery','The blood'], patients:[], level:2 },
    { v:'beat', agents:['The heart','The pulse','The muscle'], patients:[], level:1 },
    { v:'dilate', agents:['The pupil','The blood vessel','The artery'], patients:[], level:3 },
    { v:'constrict', agents:['The blood vessel','The pupil','The artery'], patients:[], level:3 },
    { v:'relax', agents:['The muscle','The heart','The body'], patients:[], level:1 },
    { v:'stretch', agents:['The muscle','The skin','The ligament'], patients:[], level:1 },
    { v:'grow', agents:['The bone','The body','The cell'], patients:[], level:1 }
  ],
  'Plants & Animals': [
    { v:'germinate', agents:['The seed','The spore','The grain'], patients:[], level:3 },
    { v:'pollinate', agents:['The bee','The insect','The butterfly'], patients:['the flower'], level:3 },
    { v:'photosynthesize', agents:['The plant','The leaf','The tree'], patients:[], level:3 },
    { v:'absorb', agents:['The root','The plant','The leaf'], patients:['water','nutrients'], level:1 },
    { v:'transpire', agents:['The leaf','The plant','The tree'], patients:[], level:3 },
    { v:'sprout', agents:['The seedling','The seed','The bud'], patients:[], level:2 },
    { v:'bloom', agents:['The flower','The plant','The tree'], patients:[], level:1 },
    { v:'migrate', agents:['The bird','The whale','The animal'], patients:[], level:2 },
    { v:'hibernate', agents:['The bear','The animal','The frog'], patients:[], level:3 },
    { v:'reproduce', agents:['The organism','The cell','The plant'], patients:[], level:2 },
    { v:'respire', agents:['The cell','The organism','The plant'], patients:[], level:3 },
    { v:'adapt', agents:['The species','The animal','The plant'], patients:[], level:2 },
    { v:'grow', agents:['The plant','The seedling','The tree'], patients:[], level:1 },
    { v:'flower', agents:['The plant','The tree','The cactus'], patients:[], level:1 },
    { v:'fruit', agents:['The plant','The tree','The vine'], patients:[], level:1 },
    { v:'seed', agents:['The plant','The flower','The tree'], patients:[], level:1 },
    { v:'root', agents:['The plant','The cutting','The seedling'], patients:[], level:1 },
    { v:'spread', agents:['The plant','The weed','The vine'], patients:[], level:1 },
    { v:'climb', agents:['The vine','The ivy','The plant'], patients:[], level:1 },
    { v:'wilt', agents:['The plant','The flower','The leaf'], patients:[], level:2 },
    { v:'wither', agents:['The plant','The leaf','The flower'], patients:[], level:2 },
    { v:'decay', agents:['The leaf','The plant','The fruit'], patients:[], level:2 },
    { v:'decompose', agents:['The bacteria','The fungus','The microbe'], patients:['the leaf','the matter'], level:2 },
    { v:'digest', agents:['The animal','The stomach','The enzyme'], patients:['food'], level:1 },
    { v:'hunt', agents:['The predator','The lion','The owl'], patients:['the prey'], level:1 },
    { v:'graze', agents:['The cow','The sheep','The deer'], patients:['the grass'], level:2 },
    { v:'feed', agents:['The animal','The bird','The parent'], patients:['the young','the chick'], level:1 },
    { v:'breed', agents:['The animal','The bird','The fish'], patients:[], level:2 },
    { v:'hatch', agents:['The egg','The chick','The fish'], patients:[], level:2 },
    { v:'spawn', agents:['The fish','The frog','The salmon'], patients:[], level:3 },
    { v:'metamorphose', agents:['The caterpillar','The tadpole','The insect'], patients:[], level:3 },
    { v:'molt', agents:['The insect','The snake','The bird'], patients:[], level:3 },
    { v:'camouflage', agents:['The animal','The insect','The chameleon'], patients:[], level:3 },
    { v:'hide', agents:['The animal','The prey','The insect'], patients:[], level:1 },
    { v:'escape', agents:['The prey','The animal','The fish'], patients:[], level:1 },
    { v:'defend', agents:['The animal','The parent','The soldier ant'], patients:['the young','the nest'], level:2 },
    { v:'compete', agents:['The species','The animal','The plant'], patients:[], level:2 },
    { v:'cooperate', agents:['The ants','The bees','The wolves'], patients:[], level:2 },
    { v:'communicate', agents:['The bees','The birds','The dolphins'], patients:[], level:2 },
    { v:'echolocate', agents:['The bat','The dolphin','The whale'], patients:[], level:3 },
    { v:'navigate', agents:['The bird','The turtle','The salmon'], patients:[], level:3 },
    { v:'forage', agents:['The animal','The bird','The bee'], patients:['food'], level:3 },
    { v:'store', agents:['The squirrel','The animal','The bee'], patients:['food','nuts'], level:1 },
    { v:'bury', agents:['The squirrel','The animal','The bird'], patients:['food','nuts'], level:1 },
    { v:'gnaw', agents:['The rodent','The beaver','The rabbit'], patients:['the wood','the bark'], level:3 },
    { v:'sting', agents:['The bee','The wasp','The scorpion'], patients:[], level:1 },
    { v:'bite', agents:['The snake','The animal','The shark'], patients:[], level:1 },
    { v:'parasitize', agents:['The parasite','The tick','The worm'], patients:['the host'], level:3 },
    { v:'infect', agents:['The virus','The bacteria','The fungus'], patients:['the host','the plant'], level:2 },
    { v:'disperse', agents:['The wind','The animal','The water'], patients:['the seed','the spore'], level:3 }
  ]
};

const FALLBACK_AGENTS = ['The organism','The sample','The subject','The specimen']; // 换成更通用的科学词

const TENSES = [
  { key:'simplePresent', name:'Simple Present',
    cues:['every day','usually','always','on Sundays','twice a week','generally','normally','once a month','seldom','as a rule'] },
  { key:'presentContinuous', name:'Present Continuous',
    cues:['now','at the moment','Look!','Listen!','right now','currently','at present','these days','this morning','for the time being'] },
  { key:'presentPerfect', name:'Present Perfect',
    cues:['already','just','yet','since Monday','for two days','so far','recently','up to now','in the last few years','over the past decade'] },
  { key:'presentPerfectContinuous', name:'Present Perfect Continuous',
    cues:['for two hours','since morning','all day','lately','how long','for the past week','since last year','all morning','over the past month','for ages'] },
  { key:'simplePast', name:'Simple Past',
    cues:['yesterday','last week','two days ago','in 2020','last night','when I was young','then','at that time','once upon a time','back in 2019'] },
  { key:'pastContinuous', name:'Past Continuous',
    cues:['at 8 yesterday','while I was reading','when the phone rang','at that moment','all evening yesterday','from 7 to 9 last night','at noon last Monday','while they were playing','when she arrived','at this time last week'] },
  { key:'pastPerfect', name:'Past Perfect',
    cues:['by the time we arrived','before that day','before we left','by 2019','by that time','until then','prior to that','by the end of last year','when we got there','by the time she called'] },
  { key:'pastPerfectContinuous', name:'Past Perfect Continuous',
    cues:['for two hours before the storm hit','since that morning','all day before the exam','for weeks before the flood','up until that moment','for years before the discovery','for months before the accident','for days before the rescue','for hours before the storm','for weeks before the event'] },
  { key:'simpleFuture', name:'Simple Future',
    cues:['tomorrow','next week','soon','in the future','next month','in 2030','the day after tomorrow','next year','from now on','in ten years'] },
  { key:'futureContinuous', name:'Future Continuous',
    cues:['at 8 tomorrow','this time tomorrow','at noon next Monday','all day tomorrow','from 7 to 9 next week','tomorrow morning','next week at this time','at this moment tomorrow','during the concert tomorrow','all evening next Friday'] },
  { key:'futurePerfect', name:'Future Perfect',
    cues:['by tomorrow','by next week','by 2030','by the end of this year','by next year','before you arrive','by the time you come','by next month','by Friday','by the end of the month'] },
  { key:'futurePerfectContinuous', name:'Future Perfect Continuous',
    cues:['for two hours by 2030','for ten years by 2030','for three weeks by next month','for a week by tomorrow','for two hours by the time you arrive','for five years by 2025','for a month by Friday','for a decade by next year','for six hours by midnight tomorrow','for two days by the end of the week'] }
];

const PASSIVE_OK = new Set([
  'simplePresent','presentContinuous','presentPerfect',
  'simplePast','pastContinuous','pastPerfect',
  'simpleFuture','futurePerfect'
]);

const IRREGULAR = {
  be:['was','been'], grow:['grew','grown'], freeze:['froze','frozen'], rise:['rose','risen'],
  fall:['fell','fallen'], sink:['sank','sunk'], blow:['blew','blown'], break:['broke','broken'],
  catch:['caught','caught'], come:['came','come'], do:['did','done'], drink:['drank','drunk'],
  drive:['drove','driven'], eat:['ate','eaten'], find:['found','found'], fly:['flew','flown'],
  get:['got','got'], give:['gave','given'], go:['went','gone'], hold:['held','held'],
  keep:['kept','kept'], know:['knew','known'], lead:['led','led'], leave:['left','left'],
  make:['made','made'], mean:['meant','meant'], meet:['met','met'], pay:['paid','paid'],
  put:['put','put'], read:['read','read'], run:['ran','run'], say:['said','said'],
  see:['saw','seen'], send:['sent','sent'], show:['showed','shown'], sit:['sat','sat'],
  sleep:['slept','slept'], speak:['spoke','spoken'], spend:['spent','spent'], split:['split','split'],
  spread:['spread','spread'], stand:['stood','stood'], take:['took','taken'], teach:['taught','taught'],
  tell:['told','told'], think:['thought','thought'], throw:['threw','thrown'], understand:['understood','understood'],
  wake:['woke','woken'], wear:['wore','worn'], write:['wrote','written'], light:['lit','lit'],
  hide:['hid','hidden'], bite:['bit','bitten'], begin:['began','begun'], become:['became','become'],
  bring:['brought','brought'], build:['built','built'], buy:['bought','bought'], choose:['chose','chosen']
};
const DOUBLE = new Set(['run','sit','split','stop','plan','begin','get','put','swim','cut','hit','dig','drop','fit','set','shut','trap','spin','strip','flip','grab','step','nod','chop','chat','shop']);

function addS(v){ if(/(s|x|z|ch|sh|o)$/.test(v)) return v+'es'; if(/[^aeiou]y$/.test(v)) return v.slice(0,-1)+'ies'; return v+'s'; }
function addIng(v){ if(v==='be') return 'being'; if(v.endsWith('ie')) return v.slice(0,-2)+'ying'; if(v.endsWith('e') && !v.endsWith('ee') && !v.endsWith('ye')) return v.slice(0,-1)+'ing'; if(DOUBLE.has(v)) return v+v.slice(-1)+'ing'; return v+'ing'; }
function addEd(v){ if(v.endsWith('e')) return v+'d'; if(/[^aeiou]y$/.test(v)) return v.slice(0,-1)+'ied'; if(DOUBLE.has(v)) return v+v.slice(-1)+'ed'; return v+'ed'; }

function getPP(verb){
  const irr = IRREGULAR[verb.toLowerCase()];
  return irr ? irr[1] : addEd(verb.toLowerCase());
}

function conjugateActive(verb, tenseKey, plural){
  const v = verb.toLowerCase().trim();
  const irr = IRREGULAR[v];
  const past = irr ? irr[0] : addEd(v);
  const pp = irr ? irr[1] : addEd(v);
  const ing = addIng(v);
  switch(tenseKey){
    case 'simplePresent': return plural ? v : addS(v);
    case 'presentContinuous': return (plural ? 'are ' : 'is ') + ing;
    case 'presentPerfect': return (plural ? 'have ' : 'has ') + pp;
    case 'presentPerfectContinuous': return (plural ? 'have ' : 'has ') + 'been ' + ing;
    case 'simplePast': return past;
    case 'pastContinuous': return (plural ? 'were ' : 'was ') + ing;
    case 'pastPerfect': return 'had ' + pp;
    case 'pastPerfectContinuous': return 'had been ' + ing;
    case 'simpleFuture': return 'will ' + v;
    case 'futureContinuous': return 'will be ' + ing;
    case 'futurePerfect': return 'will have ' + pp;
    case 'futurePerfectContinuous': return 'will have been ' + ing;
    default: return v;
  }
}

function conjugatePassive(verb, tenseKey, plural){
  const pp = getPP(verb);
  switch(tenseKey){
    case 'simplePresent': return (plural ? 'are ' : 'is ') + pp;
    case 'presentContinuous': return (plural ? 'are ' : 'is ') + 'being ' + pp;
    case 'presentPerfect': return (plural ? 'have ' : 'has ') + 'been ' + pp;
    case 'simplePast': return (plural ? 'were ' : 'was ') + pp;
    case 'pastContinuous': return (plural ? 'were ' : 'was ') + 'being ' + pp;
    case 'pastPerfect': return 'had been ' + pp;
    case 'simpleFuture': return 'will be ' + pp;
    case 'futurePerfect': return 'will have been ' + pp;
    default: return (plural ? 'are ' : 'is ') + pp;
  }
}

function randomItem(a){ return a[Math.floor(Math.random()*a.length)]; }
function shuffle(a){ return a.slice().sort(()=>Math.random()-0.5); }
function norm(s){ return (s||'').trim().toLowerCase().replace(/\s+/g,' '); }
function esc(s){ return String(s==null?'':s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c])); }
function toSubject(patient){ const p = patient.trim(); return p.charAt(0).toUpperCase() + p.slice(1); }
function findVerbEntry(verb){
  const target = verb.toLowerCase();
  for (const topic in VERB_BANK) {
    const found = VERB_BANK[topic].find(x => x.v.toLowerCase() === target);
    if (found) return found;
  }
  return null;
}
function getVerbPool(topic, difficulty){
  const bank = VERB_BANK[topic] || [];
  if (!difficulty) return bank.slice();
  return bank.filter(x => x.level === difficulty);
}

/* ================== 状态管理 ================== */
const STORE_KEY = 'scienceTenseApp_room_v1';

let session = { role: null, room: null, name: null };
let app = { roomCode: '', topic: 'Physics', difficulty: 1, allowPassive: false, verb: '', boxes: [], generated: false, timeLimit: 10, endTime: 0 };
let currentView = 'landing';
let firingBoxes = new Set();
let timerInterval = null;

function saveState(){ try { localStorage.setItem(STORE_KEY, JSON.stringify(app)); } catch(e){} }
function loadState(){ try { const s = localStorage.getItem(STORE_KEY); return s ? JSON.parse(s) : null; } catch(e){ return null; } }

function switchRole(role) {
  document.getElementById('tabTeacher').classList.toggle('active', role === 'teacher');
  document.getElementById('tabStudent').classList.toggle('active', role === 'student');
  document.getElementById('loginTeacher').classList.toggle('hidden', role !== 'teacher');
  document.getElementById('loginStudent').classList.toggle('hidden', role !== 'student');
}

function joinAsTeacher() {
  const code = document.getElementById('teacherRoomCode').value.trim().toUpperCase();
  if (!code) { alert('Please enter a Room Code.'); return; }
  
  const saved = loadState();
  // 如果是新房间，重置状态
  if (!saved || saved.roomCode !== code) {
    app = { roomCode: code, topic: 'Physics', difficulty: 1, allowPassive: false, verb: '', boxes: [], generated: false, timeLimit: 10, endTime: 0 };
    saveState();
  } else {
    app = saved;
  }
  
  session = { role: 'teacher', room: code, name: 'Teacher' };
  document.getElementById('displayRoomCode').textContent = code;
  document.getElementById('landingView').classList.add('hidden');
  document.getElementById('teacherView').classList.remove('hidden');
  document.getElementById('teacherReviewPanel').classList.remove('hidden');
  
  initTeacherView();
  renderTeacherReview();
}

function joinAsStudent() {
  const code = document.getElementById('studentRoomCode').value.trim().toUpperCase();
  const name = document.getElementById('studentName').value.trim();
  if (!code || !name) { alert('Please enter both Room Code and your Name.'); return; }
  
  const saved = loadState();
  if (!saved || saved.roomCode !== code) {
    alert('Room not found. Make sure your teacher has generated a round with this code.');
    return;
  }
  
  app = saved;
  session = { role: 'student', room: code, name: name };
  
  document.getElementById('displayStudentName').textContent = name;
  document.getElementById('landingView').classList.add('hidden');
  document.getElementById('studentView').classList.remove('hidden');
  
  renderStudent();
  startTimerLoop();
}

function leaveRoom() {
  session = { role: null, room: null, name: null };
  if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
  document.getElementById('timerDisplay').classList.add('hidden');
  document.getElementById('teacherView').classList.add('hidden');
  document.getElementById('teacherReviewPanel').classList.add('hidden');
  document.getElementById('studentView').classList.add('hidden');
  document.getElementById('landingView').classList.remove('hidden');
}

/* === Timer Logic === */
function updateTimerUI() {
  const disp = document.getElementById('timerDisplay');
  const text = document.getElementById('timerText');
  
  if (!app.generated || !app.endTime) {
    disp.classList.add('hidden');
    if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
    return;
  }

  const remaining = Math.max(0, Math.floor((app.endTime - Date.now()) / 1000));
  
  if (remaining <= 0) {
    disp.classList.add('hidden');
    if (timerInterval) { clearInterval(timerInterval); timerInterval = null; }
    return;
  }

  disp.classList.remove('hidden');
  if (remaining <= 60) disp.classList.add('warning');
  else disp.classList.remove('warning');

  const m = Math.floor(remaining / 60).toString().padStart(2, '0');
  const s = (remaining % 60).toString().padStart(2, '0');
  text.textContent = `${m}:${s}`;
}

function startTimerLoop() {
  if (timerInterval) clearInterval(timerInterval);
  updateTimerUI();
  timerInterval = setInterval(updateTimerUI, 1000);
}

/* === Teacher Controls === */
function initTeacherView() {
  const sel = document.getElementById('topicSelect');
  sel.innerHTML = TOPICS.map(t => '<option value="' + t + '">' + t + '</option>').join('');
  sel.value = app.topic || 'Physics';
  document.getElementById('topicResult').textContent = app.topic || 'Physics';
  renderWheelLabels();

  if (typeof app.difficulty !== 'number') app.difficulty = 1;
  if (typeof app.allowPassive !== 'boolean') app.allowPassive = false;
  document.querySelectorAll('.diff-pill').forEach(b => b.classList.toggle('active', parseInt(b.dataset.d,10) === app.difficulty));
  document.getElementById('passiveToggle').checked = app.allowPassive;
  updatePoolInfo();

  if (app.verb) {
    document.getElementById('verbInput').value = app.verb;
    document.getElementById('slot').textContent = app.verb;
  }
}

function renderWheelLabels(){
  const box = document.getElementById('wheelLabels');
  const cx = 120, cy = 120, r = 85;
  box.innerHTML = '';
  TOPICS.forEach((t, i) => {
    const angle = (i * 72 + 36) * Math.PI / 180;
    const x = cx + r * Math.sin(angle);
    const y = cy - r * Math.cos(angle);
    const el = document.createElement('span');
    el.textContent = t;
    el.style.left = x + 'px';
    el.style.top = y + 'px';
    el.style.transform = 'translate(-50%,-50%) rotate(' + (i*72+36) + 'deg)';
    box.appendChild(el);
  });
}
let wheelRotation = 0;
function spinWheel(){
  const idx = Math.floor(Math.random() * TOPICS.length);
  const targetInSector = (idx * 72 + 36);
  const target = wheelRotation + 360 * 6 + ((360 - targetInSector) - (wheelRotation % 360) + 360) % 360;
  wheelRotation = target;
  document.getElementById('wheel').style.transform = 'rotate(' + wheelRotation + 'deg)';
  setTimeout(() => {
    app.topic = TOPICS[idx];
    document.getElementById('topicResult').textContent = app.topic;
    document.getElementById('topicSelect').value = app.topic;
    updatePoolInfo();
    saveState();
  }, 4300);
}
function setTopic(t){
  app.topic = t;
  document.getElementById('topicResult').textContent = t;
  updatePoolInfo();
  saveState();
}
function setDifficulty(d){
  app.difficulty = d;
  document.querySelectorAll('.diff-pill').forEach(b => b.classList.toggle('active', parseInt(b.dataset.d,10) === d));
  updatePoolInfo();
  saveState();
}
function setPassive(on){
  app.allowPassive = !!on;
  saveState();
}
function updatePoolInfo(){
  const pool = getVerbPool(app.topic, app.difficulty || 0);
  const label = app.difficulty ? ('Level ' + app.difficulty) : 'All levels';
  document.getElementById('poolInfo').textContent =
    label + ' · ' + app.topic + ': ' + pool.length + ' verbs available.';
}

let slotTimer = null;
function spinSlot(){
  const bank = getVerbPool(app.topic, app.difficulty || 0);
  const slotEl = document.getElementById('slot');
  if (!bank.length) {
    slotEl.textContent = 'no verbs at this level';
    return;
  }
  slotEl.classList.add('spinning');
  clearTimeout(slotTimer);
  spinTick(bank, slotEl, 0, 28);
}
function spinTick(bank, slotEl, ticks, total){
  ticks++;
  const rnd = bank[Math.floor(Math.random()*bank.length)];
  slotEl.textContent = rnd.v;
  const delay = Math.min(40 + ticks * 9, 280);
  if (ticks < total) {
    slotTimer = setTimeout(() => spinTick(bank, slotEl, ticks, total), delay);
  } else {
    const finalPick = bank[Math.floor(Math.random()*bank.length)];
    slotEl.textContent = finalPick.v;
    slotEl.classList.remove('spinning');
    document.getElementById('verbInput').value = finalPick.v;
    app.verb = finalPick.v;
    saveState();
  }
}

function generateRound(){
  const inputVerb = document.getElementById('verbInput').value.trim().toLowerCase();
  const topic = app.topic;
  let verb, verbEntry;
  
  if (inputVerb) {
    verb = inputVerb;
    const found = findVerbEntry(inputVerb);
    verbEntry = found || { v: inputVerb, agents: FALLBACK_AGENTS, patients: [], level: 0 };
  } else {
    const pool = getVerbPool(topic, app.difficulty || 0);
    const source = pool.length ? pool : VERB_BANK[topic];
    const pick = randomItem(source);
    verb = pick.v;
    verbEntry = pick;
  }

  let count = parseInt(document.getElementById('boxCount').value, 10);
  count = Math.max(1, Math.min(12, isNaN(count) ? 5 : count));
  
  let timeLimit = parseInt(document.getElementById('timeLimitInput').value, 10);
  timeLimit = Math.max(1, Math.min(120, isNaN(timeLimit) ? 10 : timeLimit));

  const chosen = shuffle(TENSES.slice()).slice(0, count);
  const agents = verbEntry.agents && verbEntry.agents.length ? verbEntry.agents : FALLBACK_AGENTS;
  const patients = verbEntry.patients || [];
  const hasPatients = patients.length > 0;
  const allowPassive = !!app.allowPassive;

  app.topic = topic;
  app.verb = verb;
  app.generated = true;
  app.timeLimit = timeLimit;
  app.endTime = Date.now() + timeLimit * 60000; 
  
  app.boxes = chosen.map((t, idx) => {
    let voice = 'active';
    if (allowPassive && hasPatients && PASSIVE_OK.has(t.key) && Math.random() < 0.45) voice = 'passive';

    let subject, object = null, agent = null;
    if (voice === 'passive') {
      subject = toSubject(patients[idx % patients.length]);
      agent = agents[idx % agents.length];
    } else {
      subject = agents[idx % agents.length];
      object = hasPatients ? patients[idx % patients.length] : null;
    }

    const correctVerbForm = voice === 'passive'
      ? conjugatePassive(verb, t.key, false)
      : conjugateActive(verb, t.key, false);

    const correctCue = randomItem(t.cues);
    const otherCues = [];
    TENSES.forEach(o => { if (o.key !== t.key) otherCues.push(...o.cues); });
    const otherPool = shuffle(otherCues.filter(c => c !== correctCue));
    const distractors = [];
    while (distractors.length < 3 && otherPool.length) {
      const c = otherPool.pop();
      if (!distractors.includes(c)) distractors.push(c);
    }
    const options = shuffle([correctCue, ...distractors]);

    return {
      tense: { key: t.key, name: t.name },
      voice, subject, object, agent,
      correctVerbForm, correctCue, options,
      opened: false,
      student: {
        owner: null, // 新增：占用者
        verbInput: '', verbOk: false, stage1Error: false, verbHistory: [],
        cueSelected: '', cueOk: false, stage2Error: false, cueHistory: [],
        sentence: '', sentenceSubmitted: false, teacherVerdict: null, sentenceHistory: [],
        justCompleted: false
      }
    };
  });

  saveState();
  renderTeacherReview();
  
  // 老师生成完后自动进入等待页面（但目前是一个页面，所以刷新一下状态即可）
  alert('Round generated! Students can now join with Room Code: ' + app.roomCode);
  startTimerLoop();
}

/* === Teacher Review === */
function renderTeacherReview(){
  if (session.role !== 'teacher') return;
  const panel = document.getElementById('teacherReviewPanel');
  const box = document.getElementById('teacherReview');
  const statusContainer = document.getElementById('boxStatusContainer');
  
  if (!app.generated) { 
    panel.classList.add('hidden'); 
    return; 
  }
  panel.classList.remove('hidden');

  // 顶部状态面板
  let statusHtml = '';
  app.boxes.forEach((b, i) => {
    if (b.student.owner) {
      statusHtml += `<div class="status-pill claimed">Box ${i+1}: <b>${esc(b.student.owner)}</b></div>`;
    } else {
      statusHtml += `<div class="status-pill">Box ${i+1}: Available</div>`;
    }
  });
  statusContainer.innerHTML = statusHtml;

  const submitted = app.boxes.map((b, i) => ({ b, i })).filter(x =>
    x.b.opened && (x.b.student.verbHistory.length || x.b.student.cueHistory.length || x.b.student.sentenceSubmitted || x.b.student.teacherVerdict !== null || x.b.student.sentenceHistory.length || x.b.student.verbOk || x.b.student.cueOk)
  );
  
  if (!submitted.length) {
    box.innerHTML = '<p class="hint">No student activity yet. They will appear here once they open boxes.</p>';
    return;
  }

  let html = '';
  submitted.forEach(({ b, i }) => {
    const s = b.student;
    const voiceLabel = b.voice === 'passive'
      ? '<span class="voice-badge voice-passive">PASSIVE</span>'
      : '<span class="voice-badge voice-active">ACTIVE</span>';
    
    // 实时状态栏
    let p1 = s.verbOk ? 'done' : 'wait';
    let p2 = s.cueOk ? 'done' : (s.verbOk ? 'wait' : '');
    let p3 = s.teacherVerdict === true ? 'done' : (s.teacherVerdict === false ? 'err' : (s.sentenceSubmitted ? 'wait' : ''));
    let progressHtml = `
      <div class="progress-bar">
        <span class="step ${p1}">1. Verb ${s.verbOk ? '✅' : '...'}</span>
        <span class="step ${p2}">2. Cue ${s.cueOk ? '✅' : '...'}</span>
        <span class="step ${p3}">3. Sentence ${s.teacherVerdict === true ? '✅' : (s.teacherVerdict === false ? '❌' : '...')}</span>
      </div>
    `;

    html += '<div class="review-card">';
    html += `<h4>Box ${i+1} · ${b.tense.name} ${voiceLabel} <span style="font-size:12px;color:#888;">Claimed by: ${s.owner || 'Unknown'}</span></h4>`;
    html += progressHtml;
    html += '<div class="line">Subject: <b>' + esc(b.subject) + '</b>'
      + (b.agent ? ' · Agent: <b>' + esc(b.agent) + '</b>' : '')
      + (b.object ? ' · Object: <b>' + esc(b.object) + '</b>' : '') + '</div>';
    html += '<div class="line">Correct verb form: <b>' + esc(b.correctVerbForm) + '</b> · Correct cue: <b>' + esc(b.correctCue) + '</b></div>';

    html += '<div class="history-block"><b>Stage 1</b><br>';
    if (s.verbHistory.length) s.verbHistory.forEach(h => { html += '<span class="wrong-item">' + esc(h.input) + '</span>'; });
    else html += '<span class="hint">none wrong</span>';
    if (s.verbOk) html += ' <span class="ok-item">✅ ' + esc(s.verbInput) + '</span>';
    html += '</div>';

    html += '<div class="history-block"><b>Stage 2</b><br>';
    if (s.cueHistory.length) s.cueHistory.forEach(h => { html += '<span class="wrong-item">' + esc(h.cue) + '</span>'; });
    else html += '<span class="hint">none wrong</span>';
    if (s.cueOk) html += ' <span class="ok-item">✅ ' + esc(s.cueSelected) + '</span>';
    html += '</div>';

    html += '<div class="history-block"><b>Stage 3</b><br>';
    if (s.sentenceHistory.length) s.sentenceHistory.forEach(h => { html += '<span class="wrong-item">' + esc(h.text) + '</span><br>'; });
    if (s.sentence) {
      const cls = s.teacherVerdict === true ? 'ok-item' : (s.teacherVerdict === false ? 'wrong-item' : '');
      html += '<span class="' + cls + '">' + esc(s.sentence) + '</span>';
    } else {
      html += '<span class="hint">no sentence yet</span>';
    }
    html += '</div>';

    if (s.teacherVerdict === true) {
      html += '<div class="msg ok">✅ Marked correct.</div>';
    } else if (s.teacherVerdict === false) {
      html += '<div class="msg no">❌ Marked incorrect — student can resubmit.</div>';
    } else if (s.sentenceSubmitted) {
      html += '<div style="margin-top:12px;">'
        + '<button class="good" onclick="markSentence(' + i + ', true)">✅ Correct</button> '
        + '<button class="bad" onclick="markSentence(' + i + ', false)" style="margin-left:8px;">❌ Incorrect</button>'
        + '</div>';
    }
    html += '</div>';
  });
  box.innerHTML = html;
}

function markSentence(i, ok){
  const box = app.boxes[i];
  box.student.teacherVerdict = ok;
  box.student.sentenceSubmitted = ok ? true : false;
  if (ok) {
    box.student.justCompleted = true;
    firingBoxes.delete(i);
  }
  saveState();
  renderTeacherReview();
  if (session.role === 'student') renderStudent();
}

/* === Student View === */
function renderStudent(){
  if (session.role !== 'student') return;
  const info = document.getElementById('studentInfo');
  const grid = document.getElementById('boxes');
  
  if (!app.generated) {
    info.textContent = 'Waiting for teacher to generate a round...';
    grid.innerHTML = '';
    return;
  }
  info.innerHTML = 'Topic: <b>' + esc(app.topic) + '</b> · Verb: <b>' + esc(app.verb) + '</b>';

  grid.innerHTML = '';
  app.boxes.forEach((box, i) => {
    const div = document.createElement('div');
    const celebrating = box.student.justCompleted;
    const isLocked = box.student.owner && box.student.owner !== session.name;
    
    div.className = 'box' + (box.opened ? ' opened' : '') + (celebrating ? ' celebrating' : '') + (isLocked ? ' locked' : '');
    div.id = 'box-' + i;
    
    if (isLocked) {
      div.innerHTML = `<div class="blind"><span class="gift">🔒</span><b>Box ${i+1}</b><br><br>
        <span style="font-size:14px;color:#888;">Locked by ${esc(box.student.owner)}</span></div>`;
    } else if (!box.opened) {
      div.innerHTML = `<div class="blind"><span class="gift">🎁</span><b>Box ${i+1}</b><br><br>
        <button class="ghost" onclick="openBox(${i})">Open Box</button></div>`;
    } else {
      div.innerHTML = renderStudentBox(box, i);
      if (box.student.teacherVerdict === true && !celebrating) {
        div.innerHTML += '<div class="celebrate-badge">🎉 Complete</div>';
      }
    }
    grid.appendChild(div);
  });

  app.boxes.forEach((box, i) => {
    if (box.student.justCompleted && !firingBoxes.has(i)) {
      firingBoxes.add(i);
      setTimeout(() => launchFullCardFirework(i), 60);
    }
  });
}

function renderStudentBox(box, i){
  const s = box.student;
  const voiceBadge = box.voice === 'passive'
    ? '<span class="voice-badge voice-passive">PASSIVE</span>'
    : '<span class="voice-badge voice-active">ACTIVE</span>';
  let html = '<h3>Box ' + (i+1) + ': <span class="en">' + box.tense.name + '</span>' + voiceBadge + '</h3>';

  html += '<div class="stage">';
  html += '<div class="stage-label">Stage 1 · Verb Form</div>';
  html += '<p>Subject: <span class="subject-tag">' + esc(box.subject) + '</span></p>';
  if (box.voice === 'passive') {
    html += '<p>Write the correct <b>passive</b> form of <b>' + esc(app.verb) + '</b> in <b>' + box.tense.name + '</b> for this subject.</p>';
  } else {
    html += '<p>Write the correct <b>active</b> form of <b>' + esc(app.verb) + '</b> in <b>' + box.tense.name + '</b> for this subject.</p>';
  }
  html += '<input type="text" id="verb-' + i + '" value="' + esc(s.verbInput) + '" placeholder="e.g. evaporates" ' + (s.verbOk ? 'disabled' : '') + '>';
  if (s.verbOk) {
    html += '<div class="msg ok">✅ Correct! Stage 1 complete.</div>';
  } else {
    html += '<div style="margin-top:10px;"><button onclick="submitStage1(' + i + ')">Submit</button></div>';
    if (s.stage1Error) html += '<div class="msg no">❌ Not correct. Try again.</div>';
  }
  html += '</div>';

  if (s.verbOk) {
    html += '<div class="stage">';
    html += '<div class="stage-label">Stage 2 · Time Cue</div>';
    html += '<p>Choose the time cue that fits <b>' + box.tense.name + '</b>.</p>';
    html += '<div class="cue-options">';
    box.options.forEach(opt => {
      const sel = s.cueSelected === opt;
      const cls = 'cue-option' + (sel ? ' selected' : '') + (s.cueOk ? ' locked' : '');
      html += '<span class="' + cls + '" onclick="pickCue(' + i + ', \'' + esc(opt).replace(/'/g, "\\'") + '\')">' + esc(opt) + '</span>';
    });
    html += '</div>';
    if (s.cueOk) {
      html += '<div class="msg ok">✅ Correct! Stage 2 complete.</div>';
    } else {
      html += '<div style="margin-top:6px;"><button onclick="submitStage2(' + i + ')">Submit</button></div>';
      if (s.stage2Error) html += '<div class="msg no">❌ Not correct. Try again.</div>';
    }
    html += '</div>';
  }

  if (s.cueOk) {
    html += '<div class="stage">';
    html += '<div class="stage-label">Stage 3 · Full Sentence</div>';
    html += '<p>Write a complete sentence using the subject, the verb form, and the time cue.</p>';
    html += '<input type="text" id="sentence-' + i + '" value="' + esc(s.sentence) + '" placeholder="Write your sentence here" ' + (s.sentenceSubmitted ? 'disabled' : '') + '>';
    if (s.teacherVerdict === true) {
      html += '<div class="msg ok">✅ Teacher approved! This box is complete.</div>';
    } else if (s.teacherVerdict === false) {
      html += '<div class="msg no">❌ Teacher says: revise and resubmit.</div>';
      html += '<div style="margin-top:10px;"><button onclick="submitStage3(' + i + ')">Submit Again</button></div>';
    } else if (s.sentenceSubmitted) {
      html += '<div class="msg wait">⏳ Waiting for teacher review...</div>';
    } else {
      html += '<div style="margin-top:10px;"><button onclick="submitStage3(' + i + ')">Submit</button></div>';
    }
    html += '</div>';
  }
  return html;
}

/* === Fireworks === */
function launchFullCardFirework(i){
  const boxEl = document.getElementById('box-' + i);
  if (!boxEl) { firingBoxes.delete(i); return; }

  const overlay = document.createElement('div');
  overlay.className = 'firework-overlay';
  boxEl.appendChild(overlay);

  const colors = ['#E8D5C4','#D3A588','#8C9C88','#C06A62','#D4AF37','#FFFFFF'];
  const startTime = Date.now();
  const DURATION = 3000;
  const BURST_INTERVAL = 480;

  function fireBurst(){
    if (Date.now() - startTime >= DURATION) return;

    const cx = 10 + Math.random() * 80;
    const cy = 10 + Math.random() * 80;
    const count = 26;
    const baseColor = colors[Math.floor(Math.random() * colors.length)];

    for (let k = 0; k < count; k++) {
      const p = document.createElement('span');
      p.className = 'particle';
      p.style.left = cx + '%';
      p.style.top = cy + '%';
      const angle = (k / count) * Math.PI * 2 + Math.random() * 0.35;
      const dist = 55 + Math.random() * 110;
      const size = 5 + Math.random() * 6;
      p.style.width = p.style.height = size + 'px';
      p.style.setProperty('--dx', Math.cos(angle) * dist + 'px');
      p.style.setProperty('--dy', Math.sin(angle) * dist + 'px');
      p.style.background = Math.random() < 0.7 ? baseColor : colors[Math.floor(Math.random() * colors.length)];
      p.style.boxShadow = '0 0 6px ' + p.style.background;
      p.style.animationDuration = (0.75 + Math.random() * 0.5) + 's';
      overlay.appendChild(p);
      setTimeout(() => p.remove(), 1400);
    }

    setTimeout(fireBurst, BURST_INTERVAL);
  }

  fireBurst();

  setTimeout(() => {
    overlay.remove();
    firingBoxes.delete(i);
    if (app.boxes[i]) app.boxes[i].student.justCompleted = false;
    saveState();
    renderStudent();
  }, DURATION);
}

function openBox(i){
  const box = app.boxes[i];
  // 抢占逻辑
  if (box.student.owner && box.student.owner !== session.name) {
    alert("This box is locked by " + box.student.owner);
    return;
  }
  if (!box.student.owner) {
    box.student.owner = session.name;
  }
  box.opened = true;
  saveState();
  renderStudent();
  renderTeacherReview();
}

function pickCue(i, cue){
  const box = app.boxes[i];
  if (box.student.cueOk) return;
  box.student.cueSelected = cue;
  saveState();
  renderStudent();
}

function submitStage1(i){
  const box = app.boxes[i];
  const input = document.getElementById('verb-' + i);
  const val = input ? input.value.trim() : '';
  box.student.verbInput = val;
  box.student.verbOk = norm(val) === norm(box.correctVerbForm);
  box.student.stage1Error = !box.student.verbOk;
  if (!box.student.verbOk && val) box.student.verbHistory.push({ input: val, ts: Date.now() });
  saveState();
  renderStudent();
  renderTeacherReview(); // 实时更新老师端
}

function submitStage2(i){
  const box = app.boxes[i];
  if (!box.student.cueSelected) { box.student.stage2Error = true; saveState(); renderStudent(); return; }
  box.student.cueOk = box.student.cueSelected === box.correctCue;
  box.student.stage2Error = !box.student.cueOk;
  if (!box.student.cueOk) box.student.cueHistory.push({ cue: box.student.cueSelected, ts: Date.now() });
  saveState();
  renderStudent();
  renderTeacherReview(); // 实时更新老师端
}

function submitStage3(i){
  const box = app.boxes[i];
  const input = document.getElementById('sentence-' + i);
  const newText = input ? input.value.trim() : '';
  if (!newText) return;
  if (box.student.sentence && box.student.sentence !== newText) {
    box.student.sentenceHistory.push({ text: box.student.sentence, ts: Date.now() });
  }
  box.student.sentence = newText;
  box.student.sentenceSubmitted = true;
  box.student.teacherVerdict = null;
  saveState();
  renderStudent();
  renderTeacherReview(); // 实时更新老师端
}

/* === 跨标签页同步 === */
window.addEventListener('storage', e => {
  if (e.key === STORE_KEY) {
    const fresh = loadState();
    if (fresh) {
      app = fresh;
      if (session.role === 'student') renderStudent();
      if (session.role === 'teacher') renderTeacherReview();
      startTimerLoop();
    }
  }
});

// 初始状态检查
const savedApp = loadState();
if (savedApp && savedApp.roomCode) {
  // 如果刷新页面，可以停留在输入界面，也可以自动进入（为了安全，停在输入界面）
  // 这里我们什么也不做，等待用户输入对应的 key 进入
}
</script>
</body>
</html>
