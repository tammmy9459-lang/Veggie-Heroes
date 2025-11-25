
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Vegetable Power! — Make Veggies Fun</title>
  <style>
    :root{
      --bg1:#fff8e7;
      --bg2:#e8fff7;
      --accent:#3bb54a;
      --accent-2:#ff7b6b;
      --card:#ffffffcc;
      --shadow: 0 6px 18px rgba(30,30,60,0.12);
      font-family: "Nunito", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background: radial-gradient(circle at 10% 10%, #fffbe6 0%, #e8fff7 45%, #f5fff2 100%);
      color:#1f2937;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      padding:24px;
      display:flex;
      align-items:center;
      justify-content:center;
    }

    .wrap{
      width:100%;
      max-width:1100px;
      background:linear-gradient(180deg, rgba(255,255,255,0.95), rgba(255,255,255,0.92));
      border-radius:18px;
      box-shadow: var(--shadow);
      padding:20px;
      display:grid;
      grid-template-columns: 1fr 420px;
      gap:18px;
      align-items:start;
    }

    header{
      grid-column:1 / -1;
      display:flex;
      align-items:center;
      gap:16px;
    }
    .logo{
      width:86px;
      height:86px;
      border-radius:16px;
      background:linear-gradient(135deg,#9df0b8,var(--accent));
      display:flex;
      align-items:center;
      justify-content:center;
      box-shadow:0 6px 12px rgba(59,181,74,0.18);
      color:#fff;
      font-weight:800;
      font-size:20px;
      letter-spacing:0.6px;
    }
    h1{font-size:28px;margin:0}
    p.lead{margin:0;color:#334155;opacity:0.9}

    /* left column */
    .main{
      padding:12px;
    }
    .hero{
      display:flex;
      gap:18px;
      align-items:center;
      margin-bottom:12px;
    }
    .hero .art{
      width:160px;height:140px;
      background:linear-gradient(180deg,#fff,#f6fff5);
      border-radius:14px;
      box-shadow:var(--shadow);
      display:flex;
      align-items:center;
      justify-content:center;
      position:relative;
      overflow:visible;
    }
    .tag{
      position:absolute;
      top:-10px;
      left:-10px;
      background:linear-gradient(90deg,#ffd66b,#ff7b6b);
      color:#fff;padding:6px 10px;border-radius:10px;font-weight:700;font-size:13px;
      transform:rotate(-8deg);box-shadow:0 6px 12px rgba(255,123,107,0.12)
    }
    .cta{
      display:flex;
      flex-direction:column;
      gap:10px;
    }
    .big-btn{
      background:linear-gradient(90deg,var(--accent),#2fb08f);
      color:white;border:none;padding:12px 16px;border-radius:12px;font-weight:800;font-size:16px;
      cursor:pointer;box-shadow:0 6px 14px rgba(59,181,74,0.16);
    }
    .small-btn{
      padding:8px 12px;border-radius:10px;border:2px dashed rgba(34,197,94,0.12);
      background:transparent;cursor:pointer;font-weight:700;color:var(--accent);
    }

    /* veggies play area */
    .play{
      background:var(--card);
      border-radius:12px;padding:14px;box-shadow:var(--shadow);margin-bottom:12px;
    }
    .play h2{margin:0 0 8px 0;font-size:18px;}
    .veggies{
      display:flex;gap:10px;flex-wrap:wrap;
    }
    .veggie{
      width:90px;height:90px;border-radius:12px;background:white;
      display:flex;align-items:center;justify-content:center;flex-direction:column;
      cursor:pointer;user-select:none;padding:8px;box-shadow:0 6px 10px rgba(10,10,30,0.06);
      transition:transform .18s ease, box-shadow .18s ease;
    }
    .veggie:active{transform:translateY(6px) scale(.98)}
    .veggie .name{font-weight:800;font-size:13px;margin-top:6px;color:#334155}
    .plate{
      margin-top:12px;height:110px;border-radius:12px;background:linear-gradient(180deg,#fff,#f7fff5);
      display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden;border:2px solid rgba(0,0,0,0.04)
    }
    .plate .items{display:flex;gap:8px;align-items:center;transition:all .4s ease;padding:12px}
    .badge{
      padding:8px 12px;border-radius:999px;background:linear-gradient(90deg,#ffd66b,#ff7b6b);color:white;font-weight:900;box-shadow:0 8px 20px rgba(255,123,107,0.16)
    }

    /* right column */
    aside{
      padding:12px;
    }
    .card{
      background:var(--card);border-radius:12px;padding:12px;margin-bottom:12px;box-shadow:var(--shadow);
    }
    .facts p{font-size:15px;margin:8px 0;}
    .fact-btn{background:#fff;border:2px solid rgba(59,181,74,0.08);padding:8px 10px;border-radius:10px;cursor:pointer;font-weight:800;color:var(--accent);}

    .reward{
      text-align:center;padding:12px;border-radius:12px;background:linear-gradient(180deg,#fff7f3,#fff);border:2px dashed rgba(255,123,107,0.08)
    }
    .sticker{
      display:inline-block;margin:6px;padding:8px 10px;border-radius:10px;background:linear-gradient(180deg,#fef3c7,#fff);font-weight:900;color:#8a3f2a
    }
    .pledge textarea{width:100%;height:70px;border-radius:8px;padding:8px;border:1px solid rgba(15,23,42,0.06);resize:none}
    .pledge button{margin-top:8px;background:linear-gradient(90deg,#ffb366,#ff7b6b);color:white;border:none;padding:8px 12px;border-radius:10px;cursor:pointer;font-weight:800}

    footer{grid-column:1/-1;text-align:center;color:#475569;font-size:13px;padding-top:6px}

    @media (max-width:980px){
      .wrap{grid-template-columns:1fr; padding:14px}
      aside{order:3}
    }

    /* fun animations */
    .float{
      animation:float 4s ease-in-out infinite;
    }
    @keyframes float{
      0%{transform:translateY(0)}
      50%{transform:translateY(-8px)}
      100%{transform:translateY(0)}
    }

    /* confetti canvas overlay */
    #confetti{
      position:fixed;left:0;top:0;width:100%;height:100%;pointer-events:none;z-index:1200;
    }
  </style>
</head>
<body>
  <canvas id="confetti" aria-hidden="true"></canvas>
  <div class="wrap" role="main" aria-labelledby="main-title">
    <header>
      <div class="logo" aria-hidden="true">VEG</div>
      <div>
        <h1 id="main-title">Vegetable Power!</h1>
        <p class="lead">Turn mealtime into an adventure — collect veggies, earn badges, and become a Veggie Hero!</p>
      </div>
    </header>

    <main class="main">
      <section class="hero" aria-labelledby="hero-title">
        <div class="art" role="img" aria-label="Happy vegetables">
          <div class="tag">Try the Veggie Challenge</div>
          <!-- cute vegetable SVGs -->
          <svg width="140" height="120" viewBox="0 0 200 160" class="float" aria-hidden="true">
            <!-- carrot -->
            <g transform="translate(10,50)">
              <path d="M40 0 C15 0 5 30 20 54 C35 78 60 74 80 50 C100 26 85 4 40 0Z" fill="#ff8d3c" />
              <path d="M28 -8 C24 -28 46 -28 46 -8" fill="#57c06f"/>
            </g>
            <!-- broccoli -->
            <g transform="translate(110,12)">
              <circle cx="22" cy="22" r="22" fill="#6fcf97"/>
              <circle cx="46" cy="18" r="16" fill="#4bd27f"/>
              <rect x="15" y="36" width="18" height="36" rx="6" fill="#d7f7df"/>
              <rect x="14" y="36" width="18" height="32" rx="4" fill="#8fe3a2"/>
            </g>
          </svg>
        </div>

        <div class="cta">
          <div style="display:flex;gap:8px">
            <button class="big-btn" id="startBtn">Start Veggie Challenge</button>
            <button class="small-btn" id="learnBtn">Quick Facts</button>
          </div>
          <div style="display:flex;gap:8px;align-items:center">
            <div class="badge" id="scoreBadge">Score: 0</div>
            <div style="font-size:13px;color:#475569">Goal: <strong id="goalCount">5</strong></div>
          </div>
        </div>
      </section>

      <section class="play" aria-labelledby="play-title">
        <h2 id="play-title">Pick a Veggie (Click or Tap)</h2>
        <div class="veggies" id="veggiesList" role="list">
          <!-- Veggie items injected by JS -->
        </div>

        <div class="plate" aria-label="Your plate">
          <div class="items" id="plateItems" aria-live="polite"></div>
        </div>
      </section>

      <section class="card" id="miniQuiz" aria-labelledby="quiz-title" style="display:none">
        <h2 id="quiz-title">Veggie Quiz: Are you a Veggie Hero?</h2>
        <div id="quizArea">
          <p id="question">Which color veggie is great for your eyes?</p>
          <div style="display:flex;gap:8px;flex-wrap:wrap">
            <button class="small-btn" data-answer="orange">Orange</button>
            <button class="small-btn" data-answer="green">Green</button>
            <button class="small-btn" data-answer="red">Red</button>
            <button class="small-btn" data-answer="purple">Purple</button>
          </div>
          <p id="quizFeedback" style="font-weight:800;margin-top:8px"></p>
        </div>
      </section>
    </main>

    <aside>
      <div class="card facts" aria-labelledby="facts-title">
        <h3 id="facts-title">Fun Veggie Facts</h3>
        <p id="factText">Click "New Fact" to learn something cool!</p>
        <div style="display:flex;gap:8px">
          <button class="fact-btn" id="newFact">New Fact</button>
          <button class="fact-btn" id="recipeBtn">Kid-Friendly Recipe</button>
        </div>
      </div>

      <div class="card reward" aria-labelledby="reward-title">
        <h3 id="reward-title">Rewards & Stickers</h3>
        <div id="stickers">
          <span class="sticker">Tomato Champ</span>
          <span class="sticker">Carrot Cracker</span>
        </div>
        <p style="font-size:13px;color:#475569;margin-top:8px">Collect badges to unlock printable stickers and new levels.</p>
      </div>

      <div class="card pledge" aria-labelledby="pledge-title">
        <h3 id="pledge-title">Veggie Power Pledge</h3>
        <p style="margin:6px 0 8px 0">Type your name and promise to try a new veggie this week!</p>
        <input id="kidName" placeholder="Your name" style="width:100%;padding:8px;border-radius:8px;border:1px solid rgba(15,23,42,0.06)" />
        <textarea id="pledgeText" placeholder="I promise to try..."></textarea>
        <button id="signPledge">Sign Pledge</button>
        <div id="signedMsg" style="margin-top:8px;font-weight:800;color:#2b6cb0"></div>
      </div>
    </aside>

    <footer>
      Made with love for little veggies — share your adventures and tag #VegetablePower
    </footer>
  </div>

  <script>
    // Data and elements
    const veggies = [
      { key:'carrot', name:'Carrot', emoji:'🥕', color:'#ff8d3c' },
      { key:'broccoli', name:'Broccoli', emoji:'🥦', color:'#6fcf97' },
      { key:'tomato', name:'Tomato', emoji:'🍅', color:'#ff6b6b' },
      { key:'pepper', name:'Bell Pepper', emoji:'🫑', color:'#f7d154' },
      { key:'spinach', name:'Spinach', emoji:'🌿', color:'#2fb08f' },
      { key:'corn', name:'Corn', emoji:'🌽', color:'#ffd66b' }
    ];
    const facts = [
      "Carrots have vitamin A that helps you see in the dark.",
      "Broccoli gives your body superhero-strength vitamins C and K.",
      "Tomatoes are actually fruits and full of healthy plant power.",
      "Spinach helps your muscles stay strong and energetic.",
      "Corn grows on stalks and is a whole grain source of energy.",
      "Bell peppers have more vitamin C than oranges!"
    ];
    const recipes = [
      "Veggie Rainbow Wrap: Spread hummus on a tortilla, add shredded carrots, sliced peppers, spinach, and roll up.",
      "Tiny Veggie Skewers: Thread cherry tomatoes, cucumber, and cheese cubes for a colorful snack.",
      "Sneaky Veggie Sauce: Blend cooked carrots and spinach into tomato sauce for pasta — kids won't notice!"
    ];

    const plateItems = document.getElementById('plateItems');
    const veggiesList = document.getElementById('veggiesList');
    const scoreBadge = document.getElementById('scoreBadge');
    const goalCount = document.getElementById('goalCount');
    const startBtn = document.getElementById('startBtn');
    const newFactBtn = document.getElementById('newFact');
    const factText = document.getElementById('factText');
    const recipeBtn = document.getElementById('recipeBtn');
    const learnBtn = document.getElementById('learnBtn');
    const miniQuiz = document.getElementById('miniQuiz');
    const signedMsg = document.getElementById('signedMsg');
    const signPledge = document.getElementById('signPledge');
    const kidName = document.getElementById('kidName');
    const pledgeText = document.getElementById('pledgeText');
    const confettiCanvas = document.getElementById('confetti');

    let score = 0;
    let goal = 5;

    // Create veggie buttons
    function renderVeggies() {
      veggiesList.innerHTML = '';
      veggies.forEach(v=>{
        const btn = document.createElement('div');
        btn.className = 'veggie';
        btn.setAttribute('role','button');
        btn.setAttribute('tabindex',0);
        btn.setAttribute('aria-pressed','false');
        btn.innerHTML = `
          <div style="font-size:40px">${v.emoji}</div>
          <div class="name">${v.name}</div>
        `;
        btn.addEventListener('click',()=>collectVeg(v));
        btn.addEventListener('keydown', (e)=> { if(e.key==='Enter' || e.key===' ') collectVeg(v); });
        veggiesList.appendChild(btn);
      });
    }

    // Collect a veggie: animate to plate and update score
    function collectVeg(v){
      // create a small icon in plate
      const span = document.createElement('div');
      span.style.fontSize='28px';
      span.style.padding='6px';
      span.style.borderRadius='8px';
      span.style.background = 'linear-gradient(180deg,#fff,#f3fff5)';
      span.style.boxShadow='0 6px 10px rgba(10,10,30,0.06)';
      span.textContent = v.emoji;
      span.title = v.name;
      plateItems.appendChild(span);
      score++;
      updateScore();
      playPickSound();
      // small bounce
      span.animate([{transform:'translateY(-10px)'},{transform:'translateY(0)'}],{duration:300, easing:'cubic-bezier(.2,.9,.2,1)'});
      // unlock mini-quiz at half goal
      if(score === Math.ceil(goal/2)) showQuiz();
      if(score >= goal) achieveGoal();
    }

    function updateScore(){
      scoreBadge.textContent = `Score: ${score}`;
      goalCount.textContent = goal;
    }

    // random fact
    function newFact(){
      const f = facts[Math.floor(Math.random()*facts.length)];
      factText.textContent = f;
      bounceFact();
    }

    function bounceFact(){
      factText.animate([{transform:'translateY(0)'},{transform:'translateY(-6px)'}],{duration:250,iterations:2,direction:'alternate'});
    }

    // recipe
    function showRecipe(){
      const r = recipes[Math.floor(Math.random()*recipes.length)];
      factText.textContent = "Try this: " + r;
    }

    // start challenge resets plate
    function startChallenge(){
      score = 0;
      plateItems.innerHTML = '';
      updateScore();
      hideConfetti();
      miniQuiz.style.display = 'none';
      factText.textContent = "Ready! Click veggies to add them to your plate.";
    }

    // show mini quiz
    function showQuiz(){
      miniQuiz.style.display = 'block';
    }

    // quiz logic
    document.querySelectorAll('#quizArea .small-btn').forEach(b=>{
      b.addEventListener('click', ()=>{
        const ans = b.dataset.answer;
        const feedback = document.getElementById('quizFeedback');
        if(ans === 'orange'){
          feedback.textContent = 'Correct! Orange veggies like carrots help your eyes.';
          feedback.style.color = '#16a34a';
        } else {
          feedback.textContent = 'Nice try! Orange veggies are best for eyes — try another!';
          feedback.style.color = '#d97706';
        }
      });
    });

    // Pledge signing
    signPledge.addEventListener('click', ()=>{
      const name = kidName.value.trim();
      const pledge = pledgeText.value.trim();
      if(!name || !pledge){
        signedMsg.textContent = 'Please enter your name and a promise!';
        signedMsg.style.color = '#d97706';
        return;
      }
      signedMsg.textContent = `Awesome, ${name}! You signed: "${pledge}". Share your pledge proudly!`;
      signedMsg.style.color = '#2b6cb0';
    });

    // Sounds (simple)
    function playPickSound(){
      try{
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const o = ctx.createOscillator();
        const g = ctx.createGain();
        o.type = 'sine';
        o.frequency.setValueAtTime(740,ctx.currentTime);
        g.gain.setValueAtTime(0.02,ctx.currentTime);
        o.connect(g);
        g.connect(ctx.destination);
        o.start();
        o.stop(ctx.currentTime + 0.06);
      }catch(e){}
    }

    function playWinSound(){
      try{
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const o1 = ctx.createOscillator();
        const o2 = ctx.createOscillator();
        const g = ctx.createGain();
        o1.type='sine'; o2.type='sine';
        o1.frequency.value = 880; o2.frequency.value = 660;
        g.gain.value = 0.03;
        o1.connect(g); o2.connect(g); g.connect(ctx.destination);
        o1.start(); o2.start();
        o1.stop(ctx.currentTime + 0.26); o2.stop(ctx.currentTime + 0.26);
      }catch(e){}
    }

    // confetti simple particle system
    let confettiCtx, confettiParticles = [], confettiRunning = false;
    function initConfetti(){
      confettiCanvas.width = innerWidth;
      confettiCanvas.height = innerHeight;
      confettiCtx = confettiCanvas.getContext('2d');
    }

    function spawnConfetti(){
      confettiParticles = [];
      const colors = ['#ff7b6b','#ffd66b','#6fcf97','#7bd3ff','#ffb3e6'];
      for(let i=0;i<120;i++){
        confettiParticles.push({
          x: Math.random()*confettiCanvas.width,
          y: Math.random()*-confettiCanvas.height,
          vx: (Math.random()-0.5)*2,
          vy: 2+Math.random()*3,
          r: 4+Math.random()*8,
          color: colors[Math.floor(Math.random()*colors.length)],
          rot: Math.random()*360,
          rotSpeed: (Math.random()-0.5)*8
        });
      }
      if(!confettiRunning) runConfetti();
    }

    function runConfetti(){
      confettiRunning = true;
      function step(){
        confettiCtx.clearRect(0,0,confettiCanvas.width,confettiCanvas.height);
        for(let p of confettiParticles){
          p.x += p.vx;
          p.y += p.vy;
          p.rot += p.rotSpeed;
          confettiCtx.save();
          confettiCtx.translate(p.x, p.y);
          confettiCtx.rotate(p.rot * Math.PI/180);
          confettiCtx.fillStyle = p.color;
          confettiCtx.fillRect(-p.r/2, -p.r/2, p.r, p.r*0.6);
          confettiCtx.restore();
        }
        confettiParticles = confettiParticles.filter(p => p.y < confettiCanvas.height + 50);
        if(confettiParticles.length>0){
          requestAnimationFrame(step);
        } else {
          confettiRunning = false;
          confettiCtx.clearRect(0,0,confettiCanvas.width,confettiCanvas.height);
        }
      }
      requestAnimationFrame(step);
    }

    function showConfetti(){
      initConfetti();
      spawnConfetti();
    }
    function hideConfetti(){
      confettiParticles = [];
      if(confettiCtx) confettiCtx.clearRect(0,0,confettiCanvas.width,confettiCanvas.height);
    }

    // Achieve goal
    function achieveGoal(){
      // Celebrate
      playWinSound();
      showConfetti();
      // show message and give a virtual badge
      const stickerArea = document.getElementById('stickers');
      const badge = document.createElement('span');
      badge.className = 'sticker';
      badge.textContent = 'Veggie Hero';
      stickerArea.appendChild(badge);

      alert('Hooray! You reached the goal and unlocked a "Veggie Hero" badge! 🎉');
      // increase goal for next round
      goal = Math.min(12, goal + 2);
      // reset for next level automatically after small delay
      setTimeout(()=> startChallenge(), 1200);
    }

    // Setup events
    startBtn.addEventListener('click', startChallenge);
    newFactBtn.addEventListener('click', newFact);
    recipeBtn.addEventListener('click', showRecipe);
    learnBtn.addEventListener('click', () => {
      newFact();
      document.querySelector('.card.facts').scrollIntoView({behavior:'smooth', block:'center'});
    });

    // initial render
    renderVeggies();
    updateScore();
    factText.textContent = "Welcome Veggie Hero! Click Start to begin the challenge.";

    // handle resize for confetti canvas
    window.addEventListener('resize', ()=> {
      if(confettiCanvas) initConfetti();
    });

    // Accessibility: keyboard shortcuts
    window.addEventListener('keydown', (e)=>{
      if(e.key === 'g'){ // g for give a new fact
        newFact();
      }
      if(e.key === 's'){ // s = start
        startChallenge();
      }
    });

    // small onboarding animation
    document.addEventListener('DOMContentLoaded', ()=>{
      document.querySelectorAll('.veggie').forEach((el,i)=>{
        el.style.transform = 'translateY(12px)';
        setTimeout(()=> el.style.transition = 'transform .5s cubic-bezier(.2,.9,.2,1)', 30);
        setTimeout(()=> el.style.transform = 'translateY(0)', 120 + i*40);
      });
    });
  </script>
</body>
</html>
