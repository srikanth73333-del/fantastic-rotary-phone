<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#0b1020">
<title>ZERO HUMAN — Creator Engine</title>
<style>
:root{--bg:#080d1c;--panel:#101a32;--panel2:#142243;--blue:#386bff;--violet:#8057e8;--white:#f4f6fc;--muted:#aab6d2;--line:#26385f}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0%,#1c2350 0,transparent 34%),var(--bg);color:var(--white);font:15px system-ui,-apple-system,Segoe UI,sans-serif}
.wrap{max-width:850px;margin:auto;padding:22px 16px 50px}.top{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-bottom:26px}
.brand{font-weight:900;letter-spacing:1.5px;font-size:19px}.brand span{background:linear-gradient(90deg,#39a5ff,#a45cff);color:transparent;background-clip:text}
.pill{border:1px solid var(--line);border-radius:99px;padding:7px 11px;color:var(--muted);font-size:12px}
.hero{padding:25px 20px;border:1px solid #2c4c9b;border-radius:22px;background:linear-gradient(135deg,#12244a,#10152d 65%,#24164a);box-shadow:0 16px 55px #0005}
h1{font-size:clamp(28px,7vw,42px);line-height:1.04;margin:0 0 10px}.gradient{background:linear-gradient(90deg,#39a5ff,#a45cff);color:transparent;background-clip:text}
p{color:var(--muted);line-height:1.5;margin:7px 0}.tagline{font-size:12px;letter-spacing:2px;font-weight:800;color:#b8c7ff}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;margin:16px 0}.feature{background:#111d38;border:1px solid var(--line);border-radius:14px;padding:13px}.feature b{display:block;margin:5px 0}.feature small{color:var(--muted)}
.card{margin-top:16px;background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:18px}
h2{font-size:19px;margin:0 0 14px}label{display:block;font-size:13px;color:#cbd5ee;margin:12px 0 6px}
input,select,textarea{width:100%;background:#091226;border:1px solid #30436d;border-radius:10px;padding:12px;color:var(--white);font:inherit;outline:none}
textarea{min-height:82px;resize:vertical}
button{border:0;border-radius:11px;padding:12px 15px;background:linear-gradient(100deg,var(--blue),var(--violet));color:white;font-weight:800;font-size:14px;cursor:pointer}
button.secondary{background:#1b2a4c;border:1px solid var(--line)}.actions{display:flex;flex-wrap:wrap;gap:9px;margin-top:14px}
.result{white-space:pre-wrap;line-height:1.55;color:#e8edff;background:#091226;border:1px solid #293d69;padding:14px;border-radius:12px;min-height:90px;margin-top:12px}
.note{font-size:12px;color:var(--muted);margin-top:12px}.lang{display:flex;gap:7px}.lang button{padding:8px 11px}
footer{text-align:center;color:#7180a4;font-size:12px;margin-top:25px}
@media(min-width:650px){.grid{grid-template-columns:repeat(4,1fr)}.formgrid{display:grid;grid-template-columns:1fr 1fr;gap:0 14px}}
</style>
</head>
<body>
<div class="wrap">
  <div class="top"><div class="brand">◉ ZERO <span>HUMAN</span></div><div class="pill">CREATOR ENGINE · DEMO 01</div></div>
  <section class="hero">
    <div class="tagline">CREATE MORE. WORK LESS.</div>
    <h1>Your ideas.<br><span class="gradient">Content, faster.</span></h1>
    <p>A simple creator workspace for YouTube and Instagram. Turn one topic into ideas, a short script, a caption and a visual prompt.</p>
    <div class="lang"><button class="secondary" id="enBtn" onclick="setLang('en')">English</button><button class="secondary" id="hiBtn" onclick="setLang('hi')">हिन्दी</button></div>
  </section>
  <div class="grid">
    <div class="feature">💡 <b>Idea generator</b><small>Fresh angles for your niche</small></div>
    <div class="feature">✍️ <b>Script writer</b><small>Hook, body and ending</small></div>
    <div class="feature">🎬 <b>Visual prompt</b><small>Scene and AI prompt starter</small></div>
    <div class="feature">#️⃣ <b>Caption maker</b><small>Caption and hashtags</small></div>
  </div>
  <section class="card">
    <h2>Build your content pack</h2>
    <div class="formgrid">
      <div><label for="platform">Platform</label><select id="platform"><option>YouTube Shorts</option><option>Instagram Reels</option><option>YouTube video</option></select></div>
      <div><label for="niche">Your niche</label><select id="niche"><option>Technology and AI</option><option>Education</option><option>Fitness</option><option>Beauty and fashion</option><option>Food</option><option>Travel</option><option>Motivation</option><option>Business</option><option>Other</option></select></div>
    </div>
    <label for="topic">Your topic or rough idea</label><textarea id="topic" placeholder="Example: 3 free AI tools that save creators time"></textarea>
    <label for="audience">Who is this for?</label><input id="audience" placeholder="Example: beginner content creators">
    <div class="actions"><button onclick="generate()">Generate content pack ✦</button><button class="secondary" onclick="clearAll()">Clear</button></div>
    <div id="output" class="result" aria-live="polite">Your generated content pack will appear here.</div>
    <div class="actions"><button class="secondary" onclick="copyResult()">Copy result</button></div>
    <div class="note">Prototype note: this first demo uses built-in templates and does not connect to an AI model or send your information anywhere.</div>
  </section>
  <footer>ZERO HUMAN · EARLY PROTOTYPE · ENGLISH + HINDI</footer>
</div>
<script>
let language='en';
function setLang(l){language=l;document.getElementById('enBtn').style.outline=l==='en'?'2px solid #70a7ff':'none';document.getElementById('hiBtn').style.outline=l==='hi'?'2px solid #70a7ff':'none';}
function generate(){
 const topic=document.getElementById('topic').value.trim();
 const platform=document.getElementById('platform').value;
 const niche=document.getElementById('niche').value;
 const audience=document.getElementById('audience').value.trim()||'curious beginners';
 if(!topic){document.getElementById('output').textContent=language==='hi'?'पहले अपना विषय या आइडिया लिखें।':'Please enter a topic or rough idea first.';return;}
 let out;
 if(language==='hi'){
 out=`ZERO HUMAN — आपका कंटेंट पैक\n\nप्लेटफ़ॉर्म: ${platform}\nनिच: ${niche}\nदर्शक: ${audience}\n\n1) वीडियो आइडिया\n• ${topic} — शुरुआती लोगों के लिए आसान गाइड\n• ${topic} — 3 बातें जो आपको जाननी चाहिए\n• ${topic} — आम गलती और उसका आसान समाधान\n\n2) वीडियो स्क्रिप्ट\nहुक: क्या आप ${topic} के बारे में जानते हैं?\n\nमुख्य भाग: आज हम ${topic} को आसान तरीके से समझेंगे। पहला, इसकी सबसे ज़रूरी बात जानें। दूसरा, इसे छोटे-छोटे चरणों में आज़माएँ। तीसरा, परिणाम देखकर अपना तरीका बेहतर बनाएँ।\n\nअंत: ऐसी और आसान जानकारी के लिए फॉलो करें।\n\n3) विज़ुअल प्लान\n• शुरुआत: विषय दिखाने वाला आकर्षक क्लोज़-अप।\n• बीच: 3 साफ़ टेक्स्ट पॉइंट और संबंधित दृश्य।\n• अंत: छोटा सारांश और फॉलो करने का संदेश।\n\n4) AI विज़ुअल प्रॉम्प्ट\n${topic} को समझाने वाला साफ़, आधुनिक, आकर्षक vertical 9:16 दृश्य; स्पष्ट मुख्य विषय, सरल बैकग्राउंड, professional social-video lighting, कोई गलत टेक्स्ट नहीं।\n\n5) कैप्शन\n${topic} को आसान तरीके से समझें! इसे बाद के लिए सेव करें और किसी दोस्त के साथ शेयर करें।\n\n#ContentCreator #HindiCreator #${niche.replace(/[^a-z]/gi,'')} #Shorts`;
 }else{
 out=`ZERO HUMAN — YOUR CONTENT PACK\n\nPlatform: ${platform}\nNiche: ${niche}\nAudience: ${audience}\n\n1) VIDEO IDEAS\n• ${topic}: a beginner-friendly quick guide\n• ${topic}: 3 things every beginner should know\n• ${topic}: one common mistake and how to avoid it\n\n2) SHORT VIDEO SCRIPT\nHOOK: Want to understand ${topic} without the confusion?\n\nBODY: Here are three simple points. First, understand the most important idea. Second, try it one step at a time. Third, review what works and improve from there. Keep it simple and focus on one useful takeaway.\n\nENDING: Follow for more practical tips, and save this video for later.\n\n3) VISUAL PLAN\n• Opening: a close-up or bold visual that represents the topic.\n• Middle: three clean on-screen points with matching visuals.\n• Ending: a quick recap and follow prompt.\n\n4) AI VISUAL PROMPT\nCreate a clean, modern vertical 9:16 social-video visual about ${topic}. Strong central subject, engaging composition, crisp lighting, uncluttered background, professional creator aesthetic. Avoid garbled text and watermarks.\n\n5) CAPTION\nMake ${topic} easier to understand. Save this for later and share it with a creator who needs it.\n\n#ContentCreator #${niche.replace(/[^a-z]/gi,'')} #CreatorTips #Shorts`;
 }
 document.getElementById('output').textContent=out;
}
function clearAll(){document.getElementById('topic').value='';document.getElementById('audience').value='';document.getElementById('output').textContent='Your generated content pack will appear here.';}
async function copyResult(){const t=document.getElementById('output').textContent;try{await navigator.clipboard.writeText(t);alert('Copied!');}catch(e){alert('Select the result text and copy it manually.');}}
setLang('en');
</script>
</body>
</html>
