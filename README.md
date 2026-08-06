<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DIT Diploma Prep — Register &amp; Test Center</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Roboto+Slab:wght@400;600;800&family=Space+Mono:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
  :root{
    --paper: #EDE7D6;
    --paper-dark: #E3DCC7;
    --rule: #3B5BA5;
    --rule-faint: rgba(59,91,165,0.28);
    --ink: #1F2320;
    --ink-soft: #4a4d44;
    --stamp: #B5342C;
    --stamp-dark: #8f2620;
    --ok: #2f6b3a;
    --margin-line: #C9635A;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      repeating-linear-gradient(var(--paper) 0 39px, var(--rule-faint) 39px 40px);
    background-color:var(--paper);
    color:var(--ink);
    font-family:'Space Mono', monospace;
    min-height:100vh;
    position:relative;
    padding:0 0 60px 0;
  }
  body::before{
    content:"";
    position:fixed;
    top:0; bottom:0; left:64px;
    width:2px;
    background:var(--margin-line);
    opacity:0.55;
    z-index:0;
  }
  @media (max-width:640px){ body::before{ left:28px; } }

  h1,h2,h3{ font-family:'Roboto Slab', serif; margin:0; }

  .wrap{ max-width:900px; margin:0 auto; padding: 28px 28px 0 84px; position:relative; z-index:1; }
  @media (max-width:640px){ .wrap{ padding: 20px 16px 0 44px; } }

  header.card{
    background:var(--paper-dark);
    border:2px solid var(--ink);
    box-shadow:6px 6px 0 var(--rule);
    padding:22px 24px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:20px;
    flex-wrap:wrap;
  }
  .title-block .eyebrow{
    font-size:12px; letter-spacing:.14em; text-transform:uppercase; color:var(--rule); font-weight:700;
  }
  .title-block h1{ font-size:30px; font-weight:800; margin-top:4px; line-height:1.1; }
  .title-block .sub{ font-size:13px; color:var(--ink-soft); margin-top:6px; }

  .seal{
    width:92px; height:92px; border-radius:50%;
    border:3px solid var(--stamp);
    color:var(--stamp);
    display:flex; align-items:center; justify-content:center;
    text-align:center;
    font-family:'Roboto Slab',serif; font-weight:800;
    font-size:10.5px; letter-spacing:.05em;
    transform: rotate(-9deg);
    flex:0 0 auto;
    animation: stamp-in .5s cubic-bezier(.2,1.4,.4,1) both;
    position:relative;
  }
  .seal::after{
    content:"";
    position:absolute; inset:6px;
    border:1px dashed var(--stamp);
    border-radius:50%;
  }
  @keyframes stamp-in{
    0%{ transform: rotate(-9deg) scale(2.4); opacity:0; }
    100%{ transform: rotate(-9deg) scale(1); opacity:1; }
  }

  nav.roll{
    margin-top:22px;
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(180px,1fr));
    gap:14px;
  }
  .subject-card{
    background:var(--paper-dark);
    border:1.5px solid var(--ink);
    padding:16px 16px 14px;
    cursor:pointer;
    transition:transform .12s ease, box-shadow .12s ease;
    position:relative;
  }
  .subject-card:hover{ transform:translate(-2px,-2px); box-shadow:4px 4px 0 var(--rule); }
  .subject-card .no{
    font-family:'Roboto Slab',serif; font-weight:800; font-size:12px; color:var(--rule);
  }
  .subject-card h3{ font-size:17px; margin-top:6px; }
  .subject-card .meta{ font-size:11.5px; color:var(--ink-soft); margin-top:8px; }
  .subject-card .progress{
    margin-top:10px; height:6px; background:var(--paper); border:1px solid var(--ink);
  }
  .subject-card .progress > i{ display:block; height:100%; background:var(--ok); width:0%; }

  section.panel{
    margin-top:22px;
    background:var(--paper-dark);
    border:2px solid var(--ink);
    box-shadow:6px 6px 0 var(--rule);
    padding:22px 24px 26px;
    display:none;
  }
  section.panel.active{ display:block; }

  .panel-head{ display:flex; align-items:baseline; justify-content:space-between; gap:12px; flex-wrap:wrap; border-bottom:2px solid var(--ink); padding-bottom:10px; margin-bottom:18px; }
  .panel-head h2{ font-size:22px; }
  .panel-head .qcount{ font-size:12.5px; color:var(--ink-soft); }
  .back-btn, .btn{
    font-family:'Space Mono',monospace; font-weight:700; font-size:12.5px;
    background:var(--paper); border:1.5px solid var(--ink); color:var(--ink);
    padding:8px 14px; cursor:pointer; letter-spacing:.03em;
  }
  .back-btn:hover, .btn:hover{ background:var(--ink); color:var(--paper); }
  .btn.primary{ background:var(--rule); color:var(--paper); border-color:var(--rule); }
  .btn.primary:hover{ background:#2c4680; }
  .btn.stamp-btn{ background:var(--stamp); border-color:var(--stamp); color:var(--paper); }
  .btn.stamp-btn:hover{ background:var(--stamp-dark); }

  .mode-row{ display:flex; gap:10px; margin-bottom:18px; flex-wrap:wrap; }

  .qblock{ margin-bottom:22px; padding-bottom:18px; border-bottom:1px dashed var(--rule-faint); }
  .qblock:last-child{ border-bottom:none; }
  .qnum{ font-family:'Roboto Slab',serif; font-weight:800; color:var(--rule); margin-right:6px; }
  .qtext{ font-size:15px; line-height:1.5; }
  .options{ margin-top:12px; display:grid; gap:8px; }
  .opt{
    display:flex; align-items:center; gap:10px;
    padding:9px 12px; border:1.5px solid var(--ink); background:var(--paper);
    cursor:pointer; font-size:13.5px;
  }
  .opt:hover{ background:#e7ddc0; }
  .opt .bubble{
    width:16px; height:16px; border-radius:50%; border:1.5px solid var(--ink); flex:0 0 auto; position:relative;
  }
  .opt.selected .bubble::after{
    content:""; position:absolute; inset:3px; background:var(--ink); border-radius:50%;
  }
  .opt.correct{ border-color:var(--ok); background:#e2ecdd; }
  .opt.correct .bubble{ border-color:var(--ok); }
  .opt.correct .bubble::after{ content:""; position:absolute; inset:3px; background:var(--ok); border-radius:50%; }
  .opt.wrong{ border-color:var(--stamp); background:#f3ddda; }
  .opt.wrong .bubble::after{ content:""; position:absolute; inset:3px; background:var(--stamp); border-radius:50%; }
  .opt.locked{ cursor:default; }
  .explain{
    margin-top:8px; font-size:12.5px; color:var(--ink-soft); display:none; padding-left:2px;
  }
  .explain.show{ display:block; }

  .timer{
    font-family:'Roboto Slab',serif; font-weight:800; font-size:15px;
    border:1.5px solid var(--ink); padding:6px 12px; background:var(--paper);
  }
  .timer.low{ color:var(--stamp); border-color:var(--stamp); }

  footer.brand{
    max-width:900px; margin:26px auto 0; padding:0 28px 0 84px; font-size:11px; color:var(--ink-soft); letter-spacing:.04em;
  }
  @media (max-width:640px){ footer.brand{ padding:0 16px 0 44px; } }

  .certificate{
    text-align:center; padding:20px 10px 6px;
  }
  .certificate .big-score{
    font-family:'Roboto Slab',serif; font-weight:800; font-size:56px; color:var(--rule); line-height:1;
  }
  .certificate .grade{
    display:inline-block; margin-top:10px; font-size:13px; padding:4px 12px;
    border:1.5px solid var(--ink);
  }
  .certificate .certseal{
    width:120px; height:120px; margin:22px auto 6px;
  }
  .review-toggle{ margin-top:20px; text-align:center; }

  ::selection{ background:var(--rule); color:var(--paper); }
  a{ color:var(--rule); }
  button:focus-visible, .opt:focus-visible, .subject-card:focus-visible{
    outline:3px solid var(--stamp); outline-offset:2px;
  }
  @media (prefers-reduced-motion: reduce){
    .seal{ animation:none; }
    .subject-card, .btn, .back-btn{ transition:none; }
  }
</style>
</head>
<body>
<div class="wrap">

  <header class="card">
    <div class="title-block">
      <div class="eyebrow">National Vocational &amp; Technical &middot; Self-Study Register</div>
      <h1>DIT Diploma Prep</h1>
      <div class="sub">Diploma in Information Technology — subject-wise MCQ practice &amp; timed tests</div>
    </div>
    <div class="seal" aria-hidden="true">DIT&nbsp;PREP<br>CENTER<br>★ 2026 ★</div>
  </header>

  <nav class="roll" id="subjectNav"></nav>

  <section class="panel" id="quizPanel">
    <div class="panel-head">
      <div>
        <button class="back-btn" id="backBtn">&larr; Back to subjects</button>
        <h2 id="quizTitle" style="margin-top:10px;"></h2>
      </div>
      <div style="display:flex; align-items:center; gap:12px;">
        <span class="qcount" id="qcount"></span>
        <span class="timer" id="timer" style="display:none;"></span>
      </div>
    </div>

    <div class="mode-row" id="modeRow">
      <button class="btn primary" id="practiceBtn">Practice mode — instant feedback</button>
      <button class="btn stamp-btn" id="testBtn">Test mode — timed, scored</button>
    </div>

    <div id="quizBody"></div>

    <div id="submitRow" style="display:none; margin-top:10px;">
      <button class="btn primary" id="submitBtn">Submit answer sheet</button>
    </div>

    <div id="resultBlock" style="display:none;"></div>
  </section>

  <footer class="brand">Roll No. issued locally in your browser only — nothing is uploaded or saved. Refreshing the page resets progress.</footer>
</div>

<script>
// ---------- Question bank ----------
const BANK = {
  fundamentals: {
    title: "Computer Fundamentals",
    minutes: 10,
    questions: [
      {q:"What does CPU stand for?", o:["Central Processing Unit","Computer Personal Unit","Central Program Utility","Control Processing Unit"], a:0, e:"CPU = Central Processing Unit, the main chip that executes instructions."},
      {q:"Which memory is volatile (loses data when power is off)?", o:["ROM","Hard Disk","RAM","SSD"], a:2, e:"RAM (Random Access Memory) is volatile; ROM and storage drives retain data without power."},
      {q:"1 Byte equals how many bits?", o:["4","8","16","2"], a:1, e:"1 Byte = 8 bits, the standard grouping used to represent one character."},
      {q:"Which of these is an input device?", o:["Monitor","Printer","Keyboard","Speaker"], a:2, e:"A keyboard sends data into the computer, making it an input device."},
      {q:"The 'brain' of the computer is also called the:", o:["Motherboard","CPU","BIOS","Cache"], a:1, e:"The CPU processes instructions and is commonly called the computer's brain."},
      {q:"Which unit is larger?", o:["Kilobyte","Megabyte","Gigabyte","Terabyte"], a:3, e:"Order (smallest to largest): KB < MB < GB < TB."},
      {q:"An operating system's main job is to:", o:["Design web pages","Manage hardware and software resources","Print documents","Compile programs only"], a:1, e:"The OS manages hardware, memory, files, and running programs."},
      {q:"Which is an example of system software?", o:["MS Word","Windows OS","Photoshop","Chrome"], a:1, e:"Windows is an operating system — system software that runs the machine itself."}
    ]
  },
  networking: {
    title: "Networking Basics",
    minutes: 10,
    questions: [
      {q:"What does LAN stand for?", o:["Local Area Network","Large Area Network","Long Access Node","Linked Area Node"], a:0, e:"LAN = Local Area Network, connecting devices within a limited area like an office."},
      {q:"Which device connects multiple networks and directs data between them?", o:["Switch","Router","Hub","Modem"], a:1, e:"A router forwards data packets between different networks."},
      {q:"What is the standard port number for HTTP?", o:["21","25","80","443"], a:2, e:"HTTP traffic conventionally uses port 80; HTTPS uses 443."},
      {q:"IP address version widely used with 32-bit addressing is:", o:["IPv6","IPv4","IPv2","IPv8"], a:1, e:"IPv4 uses 32-bit addresses; IPv6 (128-bit) is the newer standard."},
      {q:"Which topology connects all devices to one central hub?", o:["Ring","Bus","Star","Mesh"], a:2, e:"In a star topology, every device connects to a central hub or switch."},
      {q:"DNS is mainly responsible for:", o:["Encrypting data","Translating domain names to IP addresses","Assigning MAC addresses","Compressing files"], a:1, e:"DNS (Domain Name System) resolves human-readable domain names into IP addresses."},
      {q:"Which cable type is most resistant to electromagnetic interference?", o:["Coaxial","Twisted pair","Fiber optic","Ethernet cat5"], a:2, e:"Fiber optic cables use light signals, so they're immune to electromagnetic interference."},
      {q:"A firewall is primarily used to:", o:["Speed up internet","Filter and control network traffic for security","Store backups","Assign IP addresses"], a:1, e:"Firewalls monitor and control incoming/outgoing traffic based on security rules."}
    ]
  },
  programming: {
    title: "Programming Basics (C/C++)",
    minutes: 12,
    questions: [
      {q:"Which symbol is used to end a statement in C?", o:["Colon (:)", "Semicolon (;)", "Period (.)", "Comma (,)"], a:1, e:"C statements must end with a semicolon."},
      {q:"Which of these is a valid variable name in C?", o:["2value","my-value","_value","my value"], a:2, e:"Variable names can start with an underscore or letter, but not a digit, space, or hyphen."},
      {q:"What does 'int' declare in C?", o:["A text value","A decimal value","An integer value","A boolean value"], a:2, e:"'int' is the data type for whole numbers (integers)."},
      {q:"Which loop is guaranteed to run at least once?", o:["for", "while", "do-while", "if-else"], a:2, e:"A do-while loop checks its condition after running the loop body once."},
      {q:"What is the correct symbol for 'equal to' comparison in C?", o:["=", "==", "===", "!="], a:1, e:"'==' compares two values; a single '=' is assignment, not comparison."},
      {q:"Which header file is needed for printf() in C?", o:["<math.h>","<stdlib.h>","<stdio.h>","<string.h>"], a:2, e:"printf() and scanf() are declared in the standard input/output header, stdio.h."},
      {q:"A function that calls itself is called:", o:["Iteration","Recursion","Looping","Nesting"], a:1, e:"Recursion is when a function calls itself to solve a smaller instance of a problem."},
      {q:"What does an array store?", o:["A single value only","A collection of values of the same type","Only text","Only functions"], a:1, e:"Arrays hold a fixed-size, ordered collection of elements of the same data type."}
    ]
  },
  office: {
    title: "MS Office & Applications",
    minutes: 8,
    questions: [
      {q:"In MS Excel, which symbol starts a formula?", o:["#", "=", "@", "$"], a:1, e:"Every formula in Excel begins with an equals sign (=)."},
      {q:"Which shortcut key saves a document in most Office apps?", o:["Ctrl+P","Ctrl+S","Ctrl+N","Ctrl+Z"], a:1, e:"Ctrl+S is the standard shortcut to save a file."},
      {q:"In MS Word, what does 'Ctrl+B' do?", o:["Bold selected text","Break the page","Bullet the list","Browse files"], a:0, e:"Ctrl+B toggles bold formatting on selected text."},
      {q:"Which file extension is used by default for a Word document (modern versions)?", o:[".xls",".pptx",".docx",".txt"], a:2, e:"Modern Word documents are saved with the .docx extension."},
      {q:"In Excel, SUM(A1:A5) calculates:", o:["The average of A1 to A5","The total of values in A1 to A5","The count of cells A1 to A5","The largest value in A1 to A5"], a:1, e:"SUM adds up all the numeric values within the given range."},
      {q:"Which application is best suited for creating slide presentations?", o:["MS Excel","MS Word","MS PowerPoint","MS Paint"], a:2, e:"PowerPoint is designed specifically for building slide presentations."},
      {q:"What does 'Ctrl+Z' do in most applications?", o:["Redo","Undo","Zoom in","Save as"], a:1, e:"Ctrl+Z reverses (undoes) the last action performed."}
    ]
  },
  hardware: {
    title: "Computer Hardware",
    minutes: 8,
    questions: [
      {q:"Which component stores data permanently even when powered off?", o:["RAM","Cache memory","Hard Disk Drive","Register"], a:2, e:"A Hard Disk Drive (or SSD) retains data without continuous power."},
      {q:"The motherboard's main job is to:", o:["Cool the CPU","Connect and allow communication between all hardware components","Store the operating system","Provide internet access"], a:1, e:"The motherboard is the main circuit board linking the CPU, memory, and other components."},
      {q:"Which of these is an output device?", o:["Mouse","Scanner","Monitor","Microphone"], a:2, e:"A monitor displays output from the computer, making it an output device."},
      {q:"What does 'PSU' stand for in a computer system?", o:["Primary System Unit","Power Supply Unit","Processor Speed Unit","Program Storage Unit"], a:1, e:"PSU = Power Supply Unit, which converts and delivers electrical power to components."},
      {q:"Which port is commonly used to connect external storage devices today?", o:["VGA","USB","PS/2","Parallel port"], a:1, e:"USB (Universal Serial Bus) is the common modern port for external drives and peripherals."},
      {q:"A GPU is primarily responsible for:", o:["Managing network traffic","Rendering graphics and images","Storing files long-term","Supplying power"], a:1, e:"The GPU (Graphics Processing Unit) handles rendering images, video, and graphics."}
    ]
  }
};

const subjectOrder = ["fundamentals","networking","programming","office","hardware"];
const progress = {}; // subjectKey -> {done, total}
subjectOrder.forEach(k => progress[k] = {done:0, total:BANK[k].questions.length});

// ---------- Render subject cards ----------
const nav = document.getElementById('subjectNav');
subjectOrder.forEach((key, i) => {
  const s = BANK[key];
  const card = document.createElement('div');
  card.className = 'subject-card';
  card.tabIndex = 0;
  card.setAttribute('role','button');
  card.dataset.key = key;
  card.innerHTML = `
    <div class="no">SUBJECT ${String(i+1).padStart(2,'0')}</div>
    <h3>${s.title}</h3>
    <div class="meta">${s.questions.length} questions &middot; ~${s.minutes} min test</div>
    <div class="progress"><i style="width:0%"></i></div>
  `;
  card.addEventListener('click', () => openSubject(key));
  card.addEventListener('keypress', e => { if(e.key==='Enter') openSubject(key); });
  nav.appendChild(card);
});

// ---------- State ----------
let currentKey = null;
let currentMode = null; // 'practice' | 'test'
let answers = {}; // idx -> selected option
let timerInterval = null;
let secondsLeft = 0;

const quizPanel = document.getElementById('quizPanel');
const quizTitle = document.getElementById('quizTitle');
const qcountEl = document.getElementById('qcount');
const modeRow = document.getElementById('modeRow');
const quizBody = document.getElementById('quizBody');
const submitRow = document.getElementById('submitRow');
const resultBlock = document.getElementById('resultBlock');
const timerEl = document.getElementById('timer');

document.getElementById('backBtn').addEventListener('click', () => {
  clearInterval(timerInterval);
  quizPanel.classList.remove('active');
  window.scrollTo({top:0, behavior:'smooth'});
});

document.getElementById('practiceBtn').addEventListener('click', () => startQuiz('practice'));
document.getElementById('testBtn').addEventListener('click', () => startQuiz('test'));
document.getElementById('submitBtn').addEventListener('click', submitTest);

function openSubject(key){
  currentKey = key;
  currentMode = null;
  answers = {};
  const s = BANK[key];
  quizTitle.textContent = s.title;
  qcountEl.textContent = s.questions.length + ' questions';
  modeRow.style.display = 'flex';
  quizBody.innerHTML = '';
  submitRow.style.display = 'none';
  resultBlock.style.display = 'none';
  timerEl.style.display = 'none';
  quizPanel.classList.add('active');
  window.scrollTo({top: quizPanel.offsetTop - 20, behavior:'smooth'});
}

function startQuiz(mode){
  currentMode = mode;
  answers = {};
  modeRow.style.display = 'none';
  resultBlock.style.display = 'none';
  const s = BANK[currentKey];
  renderQuestions(s, mode);
  if(mode === 'test'){
    submitRow.style.display = 'block';
    secondsLeft = s.minutes * 60;
    timerEl.style.display = 'inline-block';
    updateTimerText();
    timerInterval = setInterval(() => {
      secondsLeft--;
      updateTimerText();
      if(secondsLeft <= 30) timerEl.classList.add('low');
      if(secondsLeft <= 0){ clearInterval(timerInterval); submitTest(); }
    }, 1000);
  } else {
    submitRow.style.display = 'none';
    timerEl.style.display = 'none';
  }
}

function updateTimerText(){
  const m = Math.floor(secondsLeft/60), sec = secondsLeft%60;
  timerEl.textContent = `${m}:${sec.toString().padStart(2,'0')} remaining`;
}

function renderQuestions(s, mode){
  quizBody.innerHTML = '';
  s.questions.forEach((item, qi) => {
    const block = document.createElement('div');
    block.className = 'qblock';
    block.innerHTML = `
      <div class="qtext"><span class="qnum">Q${qi+1}.</span>${item.q}</div>
      <div class="options" data-qi="${qi}"></div>
      <div class="explain" data-explain="${qi}"></div>
    `;
    const optsWrap = block.querySelector('.options');
    item.o.forEach((optText, oi) => {
      const opt = document.createElement('div');
      opt.className = 'opt';
      opt.tabIndex = 0;
      opt.setAttribute('role','button');
      opt.dataset.qi = qi;
      opt.dataset.oi = oi;
      opt.innerHTML = `<span class="bubble"></span><span>${optText}</span>`;
      opt.addEventListener('click', () => selectOption(qi, oi, item, mode, block));
      optsWrap.appendChild(opt);
    });
    quizBody.appendChild(block);
  });
}

function selectOption(qi, oi, item, mode, block){
  if(mode === 'practice' && block.dataset.locked === 'true') return;
  const optsWrap = block.querySelector(`.options[data-qi="${qi}"]`);
  [...optsWrap.children].forEach(o => o.classList.remove('selected'));
  optsWrap.children[oi].classList.add('selected');
  answers[qi] = oi;

  if(mode === 'practice'){
    block.dataset.locked = 'true';
    [...optsWrap.children].forEach((o, idx) => {
      o.classList.add('locked');
      if(idx === item.a) o.classList.add('correct');
      else if(idx === oi) o.classList.add('wrong');
    });
    const ex = block.querySelector(`.explain[data-explain="${qi}"]`);
    ex.textContent = (oi === item.a ? '✓ Correct — ' : '✗ Not quite — ') + item.e;
    ex.classList.add('show');
    progress[currentKey].done = Object.keys(answers).length;
    updateProgressBar(currentKey);
  }
}

function updateProgressBar(key){
  const s = BANK[key];
  const card = [...nav.children].find(c => c.dataset.key === key);
  const pct = Math.round((progress[key].done / progress[key].total) * 100);
  card.querySelector('.progress > i').style.width = pct + '%';
}

function submitTest(){
  clearInterval(timerInterval);
  timerEl.style.display = 'none';
  submitRow.style.display = 'none';
  const s = BANK[currentKey];
  let correct = 0;
  s.questions.forEach((item, qi) => {
    const optsWrap = quizBody.querySelector(`.options[data-qi="${qi}"]`);
    const isCorrect = answers[qi] === item.a;
    if(isCorrect) correct++;
    [...optsWrap.children].forEach((o, idx) => {
      o.classList.add('locked');
      if(idx === item.a) o.classList.add('correct');
      else if(idx === answers[qi] && !isCorrect) o.classList.add('wrong');
    });
    const ex = quizBody.querySelector(`.explain[data-explain="${qi}"]`);
    ex.textContent = (isCorrect ? '✓ Correct — ' : (answers[qi] === undefined ? '— Not answered — ' : '✗ Incorrect — ')) + item.e;
    ex.classList.add('show');
  });

  progress[currentKey].done = s.questions.length;
  updateProgressBar(currentKey);

  const total = s.questions.length;
  const pct = Math.round((correct/total)*100);
  let grade = 'Needs Revision';
  if(pct >= 85) grade = 'Distinction';
  else if(pct >= 70) grade = 'Pass — Good';
  else if(pct >= 50) grade = 'Pass';

  resultBlock.style.display = 'block';
  resultBlock.innerHTML = `
    <div class="certificate">
      <div class="eyebrow" style="font-size:11px;letter-spacing:.14em;text-transform:uppercase;color:var(--rule);font-weight:700;">Result Card</div>
      <div class="big-score">${correct}/${total}</div>
      <div class="grade">${grade} &middot; ${pct}%</div>
      <div class="certseal seal" style="animation:none;">DIT&nbsp;PREP<br>VERIFIED<br>★ ${s.title.split(' ')[0]} ★</div>
      <div style="font-size:12px;color:var(--ink-soft);">Scroll up to review each answer and explanation.</div>
    </div>
  `;
  window.scrollTo({top: resultBlock.offsetTop - 40, behavior:'smooth'});
}
</script>
</body>
</html>
