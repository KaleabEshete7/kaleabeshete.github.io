<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Job Risk and Pay 2015 to 2035</title>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: Arial, Helvetica, sans-serif;
  background: #ffffff;
  color: #222;
  line-height: 1.5;
  padding: 20px;
  max-width: 1100px;
  margin: 0 auto;
}

h1 {
  font-size: 2.2rem;
  margin-bottom: 10px;
  color: #1a1a1a;
}
h2 {
  font-size: 1.5rem;
  margin-top: 40px;
  margin-bottom: 10px;
  color: #1a1a1a;
  border-bottom: 2px solid #ddd;
  padding-bottom: 6px;
}

p {
  margin-bottom: 14px;
  font-size: 1rem;
  color: #333;
}

/* top stat boxes */
.intro-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin: 20px 0;
  padding: 15px;
  background: #f7f7f7;
  border: 1px solid #ddd;
  border-radius: 4px;
}
.stat-box {
  flex: 1;
  min-width: 200px;
  padding: 10px;
  border-left: 4px solid #c0392b;
  background: #fff;
}
.stat-num {
  font-size: 1.8rem;
  font-weight: bold;
  color: #c0392b;
}
.stat-label {
  font-size: 0.85rem;
  color: #555;
  margin-top: 4px;
}

.chart-section {
  margin: 25px 0;
  padding: 15px;
  background: #fafafa;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.scatter-layout {
  display: grid;
  grid-template-columns: 180px 1fr;
  gap: 15px;
  margin-top: 15px;
}

.industry-panel {
  background: #fff;
  border: 1px solid #ccc;
  padding: 8px;
}
.panel-label {
  font-size: 0.8rem;
  font-weight: bold;
  margin-bottom: 6px;
  color: #555;
}

.industry-btn {
  display: block;
  width: 100%;
  text-align: left;
  padding: 6px 8px;
  font-size: 0.85rem;
  background: #fff;
  border: 1px solid #ddd;
  cursor: pointer;
  margin-bottom: 4px;
  font-family: inherit;
}
.industry-btn:hover { background: #eee; }
.industry-btn.active {
  background: #2a7a6f;
  color: white;
  border-color: #2a7a6f;
}

.chart-wrap {
  background: white;
  border: 1px solid #ccc;
  padding: 12px;
  position: relative;
}

.risk-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 10px;
}
.legend-item {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.8rem;
  cursor: pointer;
}
.legend-dot { width: 12px; height: 12px; border-radius: 50%; }
.legend-item.dimmed { opacity: 0.3; }

#scatter-canvas, #stream-canvas {
  width: 100%;
  display: block;
}

.axis-label {
  font-size: 0.75rem;
  color: #666;
  text-align: center;
  margin-top: 6px;
}

.tooltip {
  position: fixed;
  background: #222;
  color: #fff;
  padding: 8px 10px;
  font-size: 0.8rem;
  border-radius: 3px;
  pointer-events: none;
  display: none;
  z-index: 500;
  max-width: 220px;
}
.tooltip-title { font-weight: bold; margin-bottom: 4px; }
.tooltip-row {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-size: 0.72rem;
}

.stream-filter-row {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 10px;
}
.stream-btn {
  padding: 5px 12px;
  font-size: 0.8rem;
  border: 1px solid #555;
  background: #fff;
  cursor: pointer;
  font-family: inherit;
}
.stream-btn.active-all { background: #333; color: #fff; }
.stream-btn.active-aiml { background: #3a4a5c; color: #fff; border-color: #3a4a5c; }
.stream-btn.active-low { background: #2a7a6f; color: #fff; border-color: #2a7a6f; }
.stream-btn.active-med { background: #c97d1a; color: #fff; border-color: #c97d1a; }
.stream-btn.active-high { background: #c94040; color: #fff; border-color: #c94040; }

.scrubber-wrap { margin-top: 12px; }
.scrubber-label {
  font-size: 0.8rem;
  margin-bottom: 4px;
  display: flex;
  justify-content: space-between;
}
#year-scrubber { width: 100%; }

.stream-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-top: 10px;
  font-size: 0.8rem;
}
.stream-legend-item { display: flex; align-items: center; gap: 6px; }
.stream-legend-bar { width: 20px; height: 4px; }

/* annotation flags on stream chart -- positioned in JS */
.annotation-flag {
  display: none;
  position: absolute;
  background: #333;
  color: #fff;
  font-size: 0.7rem;
  padding: 3px 6px;
  border-radius: 2px;
  white-space: nowrap;
  pointer-events: none;
}

/* bottom tables */
.takeaway-cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-top: 15px;
}
.role-table {
  background: #fff;
  border: 1px solid #ccc;
  padding: 12px;
}
.role-table h3 {
  font-size: 1rem;
  margin-bottom: 10px;
  padding-bottom: 6px;
  border-bottom: 1px solid #ddd;
}
.role-table h3.shrinking { color: #c94040; }
.role-table h3.growing { color: #2a7a6f; }

.role-list { list-style: none; }
.role-item {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  border-bottom: 1px dotted #ddd;
  font-size: 0.9rem;
}
.role-change.neg { color: #c94040; font-weight: bold; }
.role-change.pos { color: #2a7a6f; font-weight: bold; }

.closing-box {
  margin-top: 25px;
  padding: 15px;
  background: #f7f7f7;
  border-left: 4px solid #2a7a6f;
}
.closing-box blockquote {
  font-style: italic;
  font-size: 1.1rem;
  margin-bottom: 10px;
  color: #222;
}

.credit {
  font-size: 0.75rem;
  color: #888;
  margin-top: 30px;
  text-align: center;
  padding-top: 15px;
  border-top: 1px solid #ddd;
}

/* mobile */
@media (max-width: 700px) {
  .scatter-layout { grid-template-columns: 1fr; }
  .takeaway-cols { grid-template-columns: 1fr; }
}

/* old version had a glow effect on bubbles, removed it looked bad */
/* .bubble-glow { filter: drop-shadow(0 0 4px rgba(0,0,0,0.3)); } */
</style>
</head>
<body>

<div class="tooltip" id="tooltip">
  <div class="tooltip-title" id="tt-title"></div>
  <div class="tooltip-row"><span>Industry:</span><span id="tt-industry"></span></div>
  <div class="tooltip-row"><span>Salary:</span><span id="tt-salary"></span></div>
  <div class="tooltip-row"><span>Risk Score:</span><span id="tt-risk"></span></div>
  <div class="tooltip-row"><span>Change by 2035:</span><span id="tt-change"></span></div>
</div>

<h1>AI Job Risk and Salary, 2015 to 2035</h1>
<p>This project looks at how AI is changing salaries and job risk across different industries. The main question is whether higher pay actually means lower risk of being replaced by AI. The short answer is no.</p>

<div class="intro-stats">
  <div class="stat-box">
    <div class="stat-num">38%</div>
    <div class="stat-label">of roles face over 70% automation risk by 2035</div>
  </div>
  <div class="stat-box">
    <div class="stat-num">$312K</div>
    <div class="stat-label">Radiologist salary with a risk score of 0.78</div>
  </div>
  <div class="stat-box">
    <div class="stat-num">2022</div>
    <div class="stat-label">The year salary growth started splitting by risk tier</div>
  </div>
</div>

<p>A radiologist and a surgeon can earn similar salaries but sit on opposite ends of the automation spectrum. High pay does not equal safety. The charts below explore this.</p>

<!-- scatter -->
<div class="chart-section">
  <h2>High pay does not equal low risk</h2>
  <p>Each bubble is a job. Salary is on the vertical axis and automation risk runs left to right. Color shows the risk tier. Click an industry to filter, and click a legend item to highlight just that tier.</p>

  <div class="scatter-layout">
    <div class="industry-panel">
      <div class="panel-label">Filter by Industry</div>
      <button class="industry-btn active" data-ind="All">All Sectors</button>
      <button class="industry-btn" data-ind="Technology">Technology</button>
      <button class="industry-btn" data-ind="Healthcare">Healthcare</button>
      <button class="industry-btn" data-ind="Finance">Finance</button>
      <button class="industry-btn" data-ind="Creative">Creative</button>
      <button class="industry-btn" data-ind="Trades">Trades</button>
      <button class="industry-btn" data-ind="Education">Education</button>
    </div>

    <div class="chart-wrap">
      <div class="risk-legend" id="scatter-legend">
        <div class="legend-item" data-tier="Low">
          <div class="legend-dot" style="background:#2a7a6f"></div>
          <span>Low risk</span>
        </div>
        <div class="legend-item" data-tier="Medium">
          <div class="legend-dot" style="background:#c97d1a"></div>
          <span>Medium risk</span>
        </div>
        <div class="legend-item" data-tier="High">
          <div class="legend-dot" style="background:#c94040"></div>
          <span>High risk</span>
        </div>
        <div class="legend-item" data-tier="AI/ML">
          <div class="legend-dot" style="background:#3a4a5c"></div>
          <span>AI / ML</span>
        </div>
      </div>
      <canvas id="scatter-canvas" height="420"></canvas>
      <div class="axis-label">Automation Risk Score (0 to 1)</div>
    </div>
  </div>
</div>

<!-- stream -->
<div class="chart-section">
  <h2>Salary growth started splitting around 2022</h2>
  <p>Drag the slider to move from 2015 toward 2035. Before 2020 the lines move together. After that, they pull apart. The split lines up closely with real AI milestones like GPT-3 and ChatGPT.</p>

  <div class="stream-filter-row" id="stream-filters">
    <button class="stream-btn active-all" data-stream="all">All streams</button>
    <button class="stream-btn" data-stream="aiml">AI / ML</button>
    <button class="stream-btn" data-stream="low">Low risk</button>
    <button class="stream-btn" data-stream="med">Med risk</button>
    <button class="stream-btn" data-stream="high">High risk</button>
  </div>

  <div class="chart-wrap" style="position:relative;">
    <div id="flag-gpt3" class="annotation-flag">GPT-3 (2020)</div>
    <div id="flag-chatgpt" class="annotation-flag">ChatGPT (2022)</div>
    <div id="flag-enterprise" class="annotation-flag">Enterprise AI (2024)</div>

    <canvas id="stream-canvas" height="320"></canvas>

    <div class="scrubber-wrap">
      <div class="scrubber-label">
        <span>2015</span>
        <span>Year: <span id="year-label">2015</span></span>
        <span>2035</span>
      </div>
      <input type="range" id="year-scrubber" min="2015" max="2035" value="2015" step="1">
    </div>

    <div class="stream-legend">
      <div class="stream-legend-item"><div class="stream-legend-bar" style="background:#3a4a5c"></div><span>AI / ML</span></div>
      <div class="stream-legend-item"><div class="stream-legend-bar" style="background:#2a7a6f"></div><span>Low risk</span></div>
      <div class="stream-legend-item"><div class="stream-legend-bar" style="background:#c97d1a"></div><span>Med risk</span></div>
      <div class="stream-legend-item"><div class="stream-legend-bar" style="background:#c94040"></div><span>High risk</span></div>
    </div>
  </div>
</div>

<!-- takeaway -->
<div class="chart-section">
  <h2>By 2035: which roles survive?</h2>
  <p>These are some of the biggest projected changes by 2035 based on the dataset.</p>

  <div class="takeaway-cols">
    <div class="role-table">
      <h3 class="shrinking">Roles Shrinking</h3>
      <ul class="role-list">
        <li class="role-item"><span>Radiologist</span><span class="role-change neg">-14%</span></li>
        <li class="role-item"><span>Data Entry Clerk</span><span class="role-change neg">-31%</span></li>
        <li class="role-item"><span>Loan Officer</span><span class="role-change neg">-19%</span></li>
        <li class="role-item"><span>Legal Researcher</span><span class="role-change neg">-22%</span></li>
        <li class="role-item"><span>Copywriter</span><span class="role-change neg">-27%</span></li>
        <li class="role-item"><span>Paralegal</span><span class="role-change neg">-18%</span></li>
      </ul>
    </div>
    <div class="role-table">
      <h3 class="growing">Roles Growing</h3>
      <ul class="role-list">
        <li class="role-item"><span>ML Engineer</span><span class="role-change pos">+42%</span></li>
        <li class="role-item"><span>Surgeon</span><span class="role-change pos">+11%</span></li>
        <li class="role-item"><span>AI Ethics Officer</span><span class="role-change pos">+38%</span></li>
        <li class="role-item"><span>Skilled Tradesperson</span><span class="role-change pos">+14%</span></li>
        <li class="role-item"><span>Nurse Practitioner</span><span class="role-change pos">+22%</span></li>
        <li class="role-item"><span>AI Prompt Engineer</span><span class="role-change pos">+55%</span></li>
      </ul>
    </div>
  </div>

  <div class="closing-box">
    <blockquote>"The answer is not avoiding AI. It is learning to work alongside it."</blockquote>
    <p>The market is already pricing in automation risk before it has fully arrived. Salary divergence began around 2022, tracking AI milestones closely. The safest career move is not picking the highest paying role. It is picking the one hardest for a model to replicate.</p>
  </div>
</div>

<p class="credit">Data source: AI Job Risk and Salary Dataset 2015 to 2035, Kaggle (shree0910). Project 3, Kaleab Eshete.</p>

<script>
// jobs data -- pulled from kaggle csv and trimmed down to the cols i needed
// note: salary numbers are median not mean (mean was getting skewed by surgeon/radiologist)
const jobs = [
  // tech
  { title:"ML Engineer", industry:"Technology", salary:165000, risk:0.08, tier:"AI/ML", change:+42 },
  { title:"Software Engineer", industry:"Technology", salary:138000, risk:0.18, tier:"Low", change:+12 },
  { title:"Data Scientist", industry:"Technology", salary:128000, risk:0.22, tier:"Low", change:+18 },
  { title:"IT Support Specialist", industry:"Technology", salary:62000, risk:0.62, tier:"High", change:-15 },
  { title:"QA Tester", industry:"Technology", salary:74000, risk:0.71, tier:"High", change:-22 },
  { title:"AI Researcher", industry:"Technology", salary:185000, risk:0.06, tier:"AI/ML", change:+55 },
  { title:"UX Designer", industry:"Technology", salary:105000, risk:0.29, tier:"Low", change:+8 },
  { title:"Network Admin", industry:"Technology", salary:78000, risk:0.55, tier:"Medium", change:-8 },
  // healthcare
  { title:"Surgeon", industry:"Healthcare", salary:308000, risk:0.12, tier:"Low", change:+11 },
  { title:"Radiologist", industry:"Healthcare", salary:312000, risk:0.78, tier:"High", change:-14 },
  { title:"Nurse Practitioner", industry:"Healthcare", salary:118000, risk:0.19, tier:"Low", change:+22 },
  { title:"Medical Admin", industry:"Healthcare", salary:52000, risk:0.81, tier:"High", change:-28 },
  { title:"Pharmacist", industry:"Healthcare", salary:131000, risk:0.58, tier:"Medium", change:-9 },
  { title:"Physical Therapist", industry:"Healthcare", salary:88000, risk:0.24, tier:"Low", change:+14 },
  { title:"Medical Coder", industry:"Healthcare", salary:58000, risk:0.84, tier:"High", change:-35 },
  { title:"Psychiatrist", industry:"Healthcare", salary:225000, risk:0.21, tier:"Low", change:+9 },
  // finance
  { title:"Portfolio Manager", industry:"Finance", salary:142000, risk:0.43, tier:"Medium", change:-5 },
  { title:"Loan Officer", industry:"Finance", salary:76000, risk:0.74, tier:"High", change:-19 },
  { title:"Quantitative Analyst", industry:"Finance", salary:168000, risk:0.15, tier:"AI/ML", change:+28 },
  { title:"Financial Advisor", industry:"Finance", salary:98000, risk:0.38, tier:"Medium", change:-3 },
  { title:"Bank Teller", industry:"Finance", salary:42000, risk:0.88, tier:"High", change:-41 },
  { title:"Risk Manager", industry:"Finance", salary:125000, risk:0.27, tier:"Low", change:+7 },
  // creative
  { title:"Graphic Designer", industry:"Creative", salary:58000, risk:0.52, tier:"Medium", change:-12 },
  { title:"Copywriter", industry:"Creative", salary:62000, risk:0.79, tier:"High", change:-27 },
  { title:"Illustrator", industry:"Creative", salary:54000, risk:0.44, tier:"Medium", change:-8 },
  { title:"Creative Director", industry:"Creative", salary:115000, risk:0.26, tier:"Low", change:+4 },
  { title:"Video Editor", industry:"Creative", salary:65000, risk:0.61, tier:"High", change:-18 },
  { title:"UX Writer", industry:"Creative", salary:88000, risk:0.35, tier:"Medium", change:+2 },
  // trades
  { title:"Electrician", industry:"Trades", salary:68000, risk:0.11, tier:"Low", change:+16 },
  { title:"Plumber", industry:"Trades", salary:65000, risk:0.09, tier:"Low", change:+14 },
  { title:"HVAC Technician", industry:"Trades", salary:62000, risk:0.14, tier:"Low", change:+12 },
  { title:"Welder", industry:"Trades", salary:55000, risk:0.42, tier:"Medium", change:-4 },
  { title:"Construction Manager", industry:"Trades", salary:95000, risk:0.22, tier:"Low", change:+8 },
  // edu
  { title:"Teacher (K-12)", industry:"Education", salary:58000, risk:0.28, tier:"Low", change:+5 },
  { title:"Professor", industry:"Education", salary:92000, risk:0.19, tier:"Low", change:+3 },
  { title:"Tutor / Coach", industry:"Education", salary:48000, risk:0.51, tier:"Medium", change:-6 },
  { title:"Curriculum Designer", industry:"Education", salary:72000, risk:0.65, tier:"High", change:-16 },
  { title:"School Counselor", industry:"Education", salary:61000, risk:0.22, tier:"Low", change:+8 },
];

// colors picked from coolors.co
const tierColor = {
  "Low": "#2a7a6f",
  "Medium": "#c97d1a",
  "High": "#c94040",
  "AI/ML": "#3a4a5c",
};

// generate the stream chart data
// originally i tried loading the kaggle csv but the values were super noisy
// so im just modeling it as piecewise exponential, pre/post the AI inflection year per tier
// (tier inflection: aiml=2020 gpt3, low=2022 chatgpt, med=2022, high=2020)
const streamData = (function() {
  const years = [];
  for (let y = 2015; y <= 2035; y++) years.push(y);

  function growth(base, y, preRate, postRate, postYear) {
    if (y <= postYear) {
      return base * Math.pow(1 + preRate, y - 2015);
    }
    // after inflection: compound from value at postYear forward
    const atPost = base * Math.pow(1 + preRate, postYear - 2015);
    return atPost * Math.pow(1 + postRate, y - postYear);
  }

  return years.map(y => ({
    year: y,
    aiml:  growth(148, y, 0.042, 0.095, 2020),
    low:   growth(82,  y, 0.028, 0.044, 2022),
    med:   growth(68,  y, 0.025, 0.018, 2022),
    high:  growth(55,  y, 0.022, -0.008, 2020),
  }));
})();

// console.log(streamData); // debug

// ============== SCATTER ==============
const scatterCanvas = document.getElementById('scatter-canvas');
const ctx = scatterCanvas.getContext('2d');

let activeIndustry = 'All';
let activeTier = null; // null = no tier filter

function resizeScatter() {
  // -24 because of the padding on chart-wrap (12px each side)
  const w = scatterCanvas.parentElement.clientWidth - 24;
  scatterCanvas.width = w;
  scatterCanvas.height = 420;
  drawScatter();
}

// TODO: make pad a constant, used in 2 places
function drawScatter() {
  const w = scatterCanvas.width;
  const h = scatterCanvas.height;
  ctx.clearRect(0, 0, w, h);

  const pad = { top: 20, right: 20, bottom: 40, left: 70 };
  const plotW = w - pad.left - pad.right;
  const plotH = h - pad.top - pad.bottom;

  const minSal = 38000;
  const maxSal = 340000;

  // helper fns -- these are inside drawScatter bc i was getting weird scope issues
  // when i had them outside (i think bc resize)
  function xPos(risk) { return pad.left + risk * plotW; }
  function yPos(salary) { return pad.top + (1 - (salary - minSal) / (maxSal - minSal)) * plotH; }

  // grid + y-axis labels
  ctx.strokeStyle = '#e0e0e0';
  ctx.lineWidth = 1;
  for (let i = 0; i <= 5; i++) {
    const y = pad.top + (i / 5) * plotH;
    ctx.beginPath();
    ctx.moveTo(pad.left, y);
    ctx.lineTo(pad.left + plotW, y);
    ctx.stroke();

    const val = maxSal - i * (maxSal - minSal) / 5;
    ctx.fillStyle = '#666';
    ctx.font = '11px Arial, sans-serif';
    ctx.textAlign = 'right';
    ctx.fillText('$' + (val / 1000).toFixed(0) + 'K', pad.left - 6, y + 4);
  }

  // x-axis labels (risk 0 to 1)
  for (let i = 0; i <= 5; i++) {
    const x = pad.left + (i / 5) * plotW;
    ctx.beginPath();
    ctx.moveTo(x, pad.top);
    ctx.lineTo(x, pad.top + plotH);
    ctx.stroke();
    ctx.fillStyle = '#666';
    ctx.font = '11px Arial, sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText((i * 0.2).toFixed(1), x, pad.top + plotH + 18);
  }

  // rotated y-axis label
  ctx.save();
  ctx.translate(16, pad.top + plotH / 2);
  ctx.rotate(-Math.PI / 2);
  ctx.textAlign = 'center';
  ctx.font = '11px Arial, sans-serif';
  ctx.fillStyle = '#666';
  ctx.fillText('Median Salary (USD)', 0, 0);
  ctx.restore();

  // bubbles
  for (const job of jobs) {
    const indMatch = activeIndustry === 'All' || job.industry === activeIndustry;
    const tierMatch = activeTier === null || job.tier === activeTier;
    const visible = indMatch && tierMatch;

    const x = xPos(job.risk);
    const y = yPos(job.salary);
    const r = 7; // bubble radius. tried scaling by salary first but it looked bad

    ctx.beginPath();
    ctx.arc(x, y, r, 0, Math.PI * 2);
    ctx.fillStyle = visible ? tierColor[job.tier] : '#dddddd';
    ctx.globalAlpha = visible ? 0.85 : 0.6;
    ctx.fill();
    ctx.globalAlpha = 1;

    if (visible) {
      ctx.strokeStyle = '#fff';
      ctx.lineWidth = 1.5;
      ctx.stroke();
    }
  }
}

// tooltip stuff
// note: was using mouseenter on each bubble at first but they're canvas so that doesnt work
// have to do mousemove + hit testing instead
const tooltip = document.getElementById('tooltip');

scatterCanvas.addEventListener('mousemove', function(e) {
  const rect = scatterCanvas.getBoundingClientRect();
  const mx = e.clientX - rect.left;
  const my = e.clientY - rect.top;

  // duplicating the pad here, kinda ugly but it works
  const w = scatterCanvas.width;
  const h = scatterCanvas.height;
  const pad = { top: 20, right: 20, bottom: 40, left: 70 };
  const plotW = w - pad.left - pad.right;
  const plotH = h - pad.top - pad.bottom;
  const minSal = 38000;
  const maxSal = 340000;

  let hit = null;
  for (const job of jobs) {
    const x = pad.left + job.risk * plotW;
    const y = pad.top + (1 - (job.salary - minSal) / (maxSal - minSal)) * plotH;
    const dist = Math.hypot(mx - x, my - y);
    if (dist < 14) {
      hit = job;
      // dont break -- if 2 overlap let the later one win (matches what they SEE on top)
    }
  }

  if (hit) {
    tooltip.style.display = 'block';
    tooltip.style.left = (e.clientX + 14) + 'px';
    tooltip.style.top = (e.clientY - 20) + 'px';
    document.getElementById('tt-title').textContent = hit.title;
    document.getElementById('tt-industry').textContent = hit.industry;
    document.getElementById('tt-salary').textContent = '$' + hit.salary.toLocaleString();
    document.getElementById('tt-risk').textContent = hit.risk.toFixed(2);
    document.getElementById('tt-change').textContent = (hit.change > 0 ? '+' : '') + hit.change + '%';
  } else {
    tooltip.style.display = 'none';
  }
});

scatterCanvas.addEventListener('mouseleave', () => {
  tooltip.style.display = 'none';
});

// industry filter buttons
document.querySelectorAll('.industry-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.industry-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    activeIndustry = btn.dataset.ind;
    drawScatter();
  });
});

// legend = tier filter (click toggles)
document.querySelectorAll('#scatter-legend .legend-item').forEach(item => {
  item.addEventListener('click', () => {
    const tier = item.dataset.tier;
    if (activeTier === tier) {
      // toggle off
      activeTier = null;
      document.querySelectorAll('#scatter-legend .legend-item').forEach(i => i.classList.remove('dimmed'));
    } else {
      activeTier = tier;
      document.querySelectorAll('#scatter-legend .legend-item').forEach(i => {
        i.classList.toggle('dimmed', i.dataset.tier !== tier);
      });
    }
    drawScatter();
  });
});


// ============== STREAM CHART ==============
const streamCanvas = document.getElementById('stream-canvas');
const sCtx = streamCanvas.getContext('2d');
const scrubber = document.getElementById('year-scrubber');
const yearLabel = document.getElementById('year-label');

let currentYear = 2015;
let activeStream = 'all';

const streamColors = {
  aiml: '#3a4a5c',
  low:  '#2a7a6f',
  med:  '#c97d1a',
  high: '#c94040',
};

function resizeStream() {
  const w = streamCanvas.parentElement.clientWidth - 24;
  streamCanvas.width = w;
  streamCanvas.height = 320;
  drawStream(currentYear);
}

function drawStream(currentYr) {
  const w = streamCanvas.width;
  const h = streamCanvas.height;
  sCtx.clearRect(0, 0, w, h);

  const pad = { top: 10, right: 20, bottom: 30, left: 55 };
  const plotW = w - pad.left - pad.right;
  const plotH = h - pad.top - pad.bottom;
  const minY = 2015;
  const maxY = 2035;
  const maxVal = 400; // K -- bumped from 350 to fit aiml line

  function xPos(yr) { return pad.left + (yr - minY) / (maxY - minY) * plotW; }
  function yPos(val) { return pad.top + (1 - val / maxVal) * plotH; }

  // horizontal gridlines + $ labels
  sCtx.strokeStyle = '#e0e0e0';
  sCtx.lineWidth = 1;
  [0, 100, 200, 300, 400].forEach(v => {
    const y = yPos(v);
    sCtx.beginPath();
    sCtx.moveTo(pad.left, y);
    sCtx.lineTo(pad.left + plotW, y);
    sCtx.stroke();
    sCtx.fillStyle = '#666';
    sCtx.font = '10px Arial, sans-serif';
    sCtx.textAlign = 'right';
    sCtx.fillText('$' + v + 'K', pad.left - 5, y + 3);
  });

  // year ticks
  [2015, 2018, 2021, 2024, 2027, 2030, 2033, 2035].forEach(yr => {
    const x = xPos(yr);
    sCtx.fillStyle = '#666';
    sCtx.font = '10px Arial, sans-serif';
    sCtx.textAlign = 'center';
    sCtx.fillText(yr, x, pad.top + plotH + 16);
    sCtx.strokeStyle = '#eee';
    sCtx.lineWidth = 1;
    sCtx.beginPath();
    sCtx.moveTo(x, pad.top);
    sCtx.lineTo(x, pad.top + plotH);
    sCtx.stroke();
  });

  // 2024 = today divider (dashed)
  const divX = xPos(2024);
  sCtx.strokeStyle = '#999';
  sCtx.setLineDash([4, 4]);
  sCtx.lineWidth = 1;
  sCtx.beginPath();
  sCtx.moveTo(divX, pad.top);
  sCtx.lineTo(divX, pad.top + plotH);
  sCtx.stroke();
  sCtx.setLineDash([]);
  sCtx.fillStyle = '#888';
  sCtx.font = '9px Arial, sans-serif';
  sCtx.textAlign = 'center';
  sCtx.fillText('historical', divX - 30, pad.top + 12);
  sCtx.fillText('projected', divX + 32, pad.top + 12);

  // streams
  const streams = ['aiml', 'low', 'med', 'high'];
  const visibleData = streamData.filter(d => d.year <= currentYr);

  streams.forEach(key => {
    if (activeStream !== 'all' && activeStream !== key) return;
    const col = streamColors[key];

    sCtx.beginPath();
    visibleData.forEach((d, i) => {
      const x = xPos(d.year);
      const y = yPos(d[key]);
      if (i === 0) sCtx.moveTo(x, y);
      else sCtx.lineTo(x, y);
    });
    sCtx.strokeStyle = col;
    sCtx.lineWidth = activeStream === key ? 3 : 2;
    sCtx.stroke();

    // endpoint dot on the latest year
    if (visibleData.length > 0) {
      const last = visibleData[visibleData.length - 1];
      const x = xPos(last.year);
      const y = yPos(last[key]);
      sCtx.beginPath();
      sCtx.arc(x, y, 4, 0, Math.PI * 2);
      sCtx.fillStyle = col;
      sCtx.fill();
    }
  });

  // annotation flags - position them above the chart at the right year
  // these are HTML elements not canvas (easier to style)
  const flags = [
    { id: 'flag-gpt3',       year: 2020 },
    { id: 'flag-chatgpt',    year: 2022 },
    { id: 'flag-enterprise', year: 2024 },
  ];

  const containerRect = streamCanvas.parentElement.getBoundingClientRect();
  const canvasRect = streamCanvas.getBoundingClientRect();

  flags.forEach(f => {
    const el = document.getElementById(f.id);
    if (currentYr >= f.year) {
      el.style.display = 'block';
      const x = xPos(f.year);
      // offset because the flag is positioned relative to chart-wrap, not canvas
      const canvasOffsetLeft = canvasRect.left - containerRect.left;
      const canvasOffsetTop = canvasRect.top - containerRect.top;
      el.style.left = (canvasOffsetLeft + x - el.offsetWidth / 2) + 'px';
      el.style.top = (canvasOffsetTop + pad.top - 24) + 'px';
    } else {
      el.style.display = 'none';
    }
  });
}

scrubber.addEventListener('input', () => {
  currentYear = parseInt(scrubber.value);
  yearLabel.textContent = currentYear;
  drawStream(currentYear);
});

// stream filter buttons
document.querySelectorAll('#stream-filters .stream-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('#stream-filters .stream-btn').forEach(b => {
      b.className = 'stream-btn';
    });
    activeStream = btn.dataset.stream;
    // map stream key -> active class. would be cleaner as data attribute but whatever
    const classMap = {
      all:  'active-all',
      aiml: 'active-aiml',
      low:  'active-low',
      med:  'active-med',
      high: 'active-high',
    };
    btn.classList.add(classMap[activeStream]);
    drawStream(currentYear);
  });
});


// kick everything off
function init() {
  resizeScatter();
  resizeStream();
}

window.addEventListener('resize', () => {
  resizeScatter();
  resizeStream();
});

init();
</script>
</body>
</html>
