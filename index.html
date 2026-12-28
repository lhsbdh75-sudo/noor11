<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#ff6b6b">
<title>حضانة نور الحياة</title>
<style>
:root{--p:#ff6b6b;--s:#4ecdc4;--a:#ffe66d;--d:#2f3640;--bg:#f7f9fc;--purple:#6c5ce7}
*{box-sizing:border-box;font-family:Tahoma,Arial,sans-serif}
body{margin:0;background:var(--bg);color:var(--d);text-align:center}
.hidden{display:none!important}
header{background:linear-gradient(135deg,var(--p),#ff9a9e);color:white;padding:15px;display:flex;gap:10px;justify-content:space-between;align-items:center;flex-wrap:wrap}
header h1{margin:0;font-size:1.4rem}
.user-info{background:#ffffff33;padding:8px 12px;border-radius:20px}
.btn{border:0;padding:10px 16px;border-radius:22px;font-weight:bold;font-size:1rem;cursor:pointer;margin:4px}
.primary{background:var(--p);color:white}.secondary{background:var(--s);color:white}.purple{background:var(--purple);color:white}.dark{background:var(--d);color:white}.green{background:#25a55b;color:white}
.card{background:white;max-width:950px;margin:18px auto;padding:18px;border-radius:18px;box-shadow:0 5px 18px #0000000c}
input,select,textarea{display:block;width:100%;max-width:520px;margin:9px auto;padding:12px;border:2px solid #dfe6e9;border-radius:12px;font-size:1rem;background:white}
.nav{display:flex;flex-wrap:wrap;justify-content:center;gap:8px;margin:15px auto}
.tab{background:white;border:2px solid var(--s);border-radius:20px;padding:10px 13px;font-weight:bold}
.tab.active{background:var(--s);color:white}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:12px}
.animal{background:#fff9db;border:2px solid #ffe066;border-radius:15px;padding:15px;cursor:pointer}
.emoji{font-size:2.8rem}
canvas{max-width:100%;border:3px dashed var(--s);border-radius:14px;touch-action:none;background:white}
.hw-question{background:#f1f2f6;padding:12px;border-radius:13px;margin:12px 0;text-align:right}
.hw-question label{font-weight:bold;display:block}
.hw-question input{margin:8px 0;background:white}
.feedback{font-weight:bold;min-height:26px}
.memory{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;max-width:400px;margin:15px auto}
.mem{background:var(--s);color:white;border-radius:12px;height:70px;display:grid;place-items:center;font-size:2rem;cursor:pointer}
.mem.flipped{background:#fff9db;color:var(--d);border:2px solid var(--p)}
.surah{background:#f8f9fa;padding:14px;border-radius:14px;margin:12px 0;border-right:5px solid var(--purple);text-align:right}
.ayah{font-size:1.35rem;line-height:2.2;text-align:justify}
#gameArea{position:relative;height:300px;background:linear-gradient(#74b9ff,#dfe6e9);border:3px solid var(--purple);border-radius:16px;overflow:hidden}
.balloon{position:absolute;font-size:2.4rem;cursor:pointer;user-select:none}
.notice{background:#fff6d8;border:1px solid #f2d27a;border-radius:12px;padding:12px;margin:12px auto;max-width:750px}
@media(max-width:600px){header{justify-content:center}.card{margin:12px;padding:14px}.ayah{font-size:1.15rem}}
</style>
</head>
<body>
<div id="loginScreen" class="card" style="margin-top:35px">
<h1 style="color:var(--p)">🌟 أهلاً بكم في حضانة نور الحياة 🌟</h1>
<p>تسجيل بيانات ولي الأمر والطفل مرة واحدة</p>
<input id="parentName" placeholder="اسم ولي الأمر" autocomplete="name">
<input id="childName" placeholder="اسم الطفل">
<input id="parentPhone" type="tel" inputmode="tel" placeholder="رقم هاتف ولي الأمر">
<select id="childLevel">
<option value="buds">البراعم (2–3 سنوات)</option><option value="kg1">KG1</option><option value="kg2">KG2</option><option value="kg3">KG3</option>
</select>
<button class="btn primary" onclick="saveLogin()">دخول وحفظ البيانات</button>
</div>

<div id="mainApp" class="hidden">
<header>
<h1>🌈 حضانة نور الحياة</h1><div id="userBadge" class="user-info"></div>
<div>
<select id="levelSwitcher" style="display:inline-block;width:auto" onchange="changeLevel(this.value)">
<option value="buds">البراعم</option><option value="kg1">KG1</option><option value="kg2">KG2</option><option value="kg3">KG3</option>
</select>
<button class="btn green" onclick="shareProgressWA()">مشاركة واتساب</button>
<button class="btn dark" onclick="resetAccount()">تغيير الحساب</button>
</div>
</header>
<nav class="nav">
<button class="tab active" onclick="showTab('dictation',this)">✍️ الإملاء</button>
<button class="tab" onclick="showTab('animals',this)">🦁 الحيوانات</button>
<button class="tab" onclick="showTab('draw',this)">🎨 الرسم</button>
<button class="tab" onclick="showTab('memory',this)">🧠 الذاكرة</button>
<button class="tab" onclick="showTab('quran',this)">📖 جزء عمّ</button>
<button class="tab" onclick="showTab('homework',this)">📚 الواجب</button>
<button class="tab" onclick="showTab('amusement',this)">🎡 الملاهي</button>
</nav>

<section id="tab-dictation" class="card">
<h2>✍️ مسابقة الإملاء</h2><p id="dictationLevelLabel"></p>
<h3 id="dictationPrompt" style="color:var(--purple)">اضغط اسمع الكلمة</h3>
<button class="btn secondary" onclick="speakDictation()">🔊 اسمع الكلمة</button>
<input id="dictationInput" placeholder="اكتب الكلمة اللي سمعتها">
<button class="btn primary" onclick="checkDictation()">تأكد من الإجابة</button>
<button class="btn dark" onclick="nextDictation()">كلمة جديدة</button><p id="dictationResult" class="feedback"></p>
</section>

<section id="tab-animals" class="card hidden"><h2>🦁 عالم الحيوانات</h2><p>دوس على الحيوان واسمع اسمه بالعربي والإنجليزي.</p><div class="grid" id="animalsGrid"></div></section>

<section id="tab-draw" class="card hidden">
<h2>🎨 سبورة الحروف والأرقام</h2><p id="drawGuide"></p>
<button class="btn secondary" onclick="setDrawLang('ar')">عربي</button><button class="btn purple" onclick="setDrawLang('en')">English</button><button class="btn primary" onclick="nextChar()">الحرف التالي</button><button class="btn dark" onclick="clearCanvas()">مسح السبورة</button>
<div><canvas id="drawCanvas" width="320" height="320"></canvas></div>
</section>

<section id="tab-memory" class="card hidden"><h2>🧠 لعبة تطابق الذاكرة</h2><button class="btn secondary" onclick="initMemory()">إعادة اللعبة</button><div id="memoryGrid" class="memory"></div></section>

<section id="tab-quran" class="card hidden">
<h2>📖 جزء عمّ كامل</h2>
<div class="notice">تلاوة الشيخ محمود خليل الحصري – رواية حفص عن عاصم. يلزم اتصال بالإنترنت لتحميل النص والتلاوة.</div>
<div style="max-width:600px;margin:auto">
<select id="surahSelect" onchange="loadSurah(this.value)"></select>
<div id="quranStatus" class="feedback">جاري تجهيز سور جزء عمّ...</div>
<audio id="quranAudio" controls style="width:100%;margin:12px auto"></audio>
</div>
<div id="quranContainer"></div>
</section>

<section id="tab-homework" class="card hidden">
<h2>📚 واجب النهارده</h2><p id="hwLevel"></p>
<div class="notice" id="hwInstruction"></div>
<div id="homeworkQuestions"></div>
<button class="btn primary" onclick="submitHomework()">✅ تأكيد الواجب</button>
<p id="hwStatusMsg" class="feedback"></p>
</section>

<section id="tab-amusement" class="card hidden">
<h2>🎡 الملاهي والألعاب</h2>
<div id="amusementLocked" class="notice hidden"><h3>🔒 الملاهي مقفولة</h3><p>يا بطل، خلّص واجب النهارده الأول عشان نفتح اللعب!</p><button class="btn primary" onclick="document.querySelectorAll('.tab')[5].click()">روح للواجب</button></div>
<div id="amusementUnlocked" class="hidden"><p>اجمع البالونات والنجوم! نقاطك في اللعبة: <b id="gameScore">0</b></p><button class="btn purple" onclick="startBalloonGame()">ابدأ اللعب</button><div id="gameArea"></div></div>
</section>
</div>

<script>
const STORE='noor_user_v2';
let userData=JSON.parse(localStorage.getItem(STORE)||localStorage.getItem('noor_user')||'null');
if(userData){
 userData.level=({'2-3':'buds','kg1':'kg1','kg2':'kg2','kg3':'kg3'}[userData.level]||userData.level||'buds');
 userData.points=userData.points||0;
 userData.hwDay=userData.hwDay||1;
 userData.hwDoneDate=userData.hwDoneDate||'';
 localStorage.setItem(STORE,JSON.stringify(userData));
}
let currentWord='',dictIndex=0,memFlipped=[],gameTimer=null,score=0;
const levels={
 buds:{name:'البراعم (2–3 سنوات)',words:['أب','أم','باب','ماما','بابا','قطة'],dict:['أب','أم','قطة'],homework:[{q:'اكتب كلمة: أم',a:['أم']},{q:'اكتب حرف: ب',a:['ب']}]},
 kg1:{name:'KG1',words:['أسد','أرنب','باب','توت','قمر','شمس','سمكة','وردة','كتاب'],dict:['أسد','أرنب','باب','قمر','شمس'],homework:[{q:'اكتب الحروف: أ ب ت',a:['أ ب ت','أبت','أ، ب، ت']},{q:'اكتب الرقم: 5',a:['5','٥']},{q:'اكتب كلمة: قمر',a:['قمر']}]},
 kg2:{name:'KG2',words:['مدرسة','تفاحة','فراشة','حديقة','كتاب','عصفور','مكتبة','سيارة','نافذة','زهرة','موزة'],dict:['مدرسة','تفاحة','فراشة','حديقة','عصفور','مكتبة'],homework:[{q:'اكتب الحروف: أ ب ت ث ج',a:['أ ب ت ث ج','أبتثج']},{q:'اكتب الأرقام من 1 إلى 5',a:['1 2 3 4 5','١ ٢ ٣ ٤ ٥','12345','١٢٣٤٥']},{q:'اكتب كلمة: فراشة',a:['فراشة']},{q:'اكتب كلمة: مدرسة',a:['مدرسة']}]},
 kg3:{name:'KG3',words:['المعلمة','الحضانة','القراءة','الكتابة','النجاح','الطبيعة','المستقبل','التعاون','النظافة','الحديقة','الأسرة','المدرسة'],dict:['المعلمة','الحضانة','القراءة','الكتابة','النجاح','الطبيعة','التعاون'],homework:[{q:'اكتب جملة: أنا أحب مدرستي',a:['أنا أحب مدرستي']},{q:'اكتب الأرقام من 1 إلى 10',a:['1 2 3 4 5 6 7 8 9 10','١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ ١٠','12345678910','١٢٣٤٥٦٧٨٩١٠']},{q:'اكتب كلمة: الطبيعة',a:['الطبيعة']},{q:'اكتب كلمة: التعاون',a:['التعاون']},{q:'اكتب الحروف: أ ب ت ث ج ح خ',a:['أ ب ت ث ج ح خ','أبتثجحخ']}]}
};
function save(){localStorage.setItem(STORE,JSON.stringify(userData))}
function saveLogin(){
 const parentName=document.getElementById('parentName').value.trim(),childName=document.getElementById('childName').value.trim(),parentPhone=document.getElementById('parentPhone').value.trim();
 if(!parentName||!childName||!parentPhone){alert('من فضلك اكتب اسم ولي الأمر واسم الطفل ورقم التليفون.');return}
 userData={parentName,childName,parentPhone,level:document.getElementById('childLevel').value,points:0,hwDay:1,hwDoneDate:'',dictDone:[]};save();initApp();
}
function initApp(){
 if(!userData)return;
 document.getElementById('loginScreen').classList.add('hidden');document.getElementById('mainApp').classList.remove('hidden');
 document.getElementById('levelSwitcher').value=userData.level;updateBadge();setupDictation();renderAnimals();setDrawLang('ar');initMemory();setupQuran();renderHomework();checkAmusementLock();
}
function updateBadge(){document.getElementById('userBadge').innerText=`الطفل: ${userData.childName} | النقاط: ${userData.points||0}`}
function addPoints(n){userData.points=(userData.points||0)+n;save();updateBadge()}
function changeLevel(v){userData.level=v;userData.hwDoneDate='';save();setupDictation();renderHomework();updateBadge();checkAmusementLock()}
function resetAccount(){if(confirm('تغيير الحساب؟ سيتم حذف بيانات هذا الحساب من هذا الجهاز.')){localStorage.removeItem(STORE);location.reload()}}
function showTab(id,btn){document.querySelectorAll('section[id^="tab-"]').forEach(x=>x.classList.add('hidden'));document.getElementById('tab-'+id).classList.remove('hidden');document.querySelectorAll('.tab').forEach(x=>x.classList.remove('active'));btn.classList.add('active');if(id==='amusement')checkAmusementLock();if(id==='quran'&&!document.getElementById('surahSelect').options.length)setupQuran()}
function speak(text,lang='ar-EG'){
 if(!('speechSynthesis'in window)){alert('خاصية النطق مش مدعومة على الجهاز ده.');return}
 speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(text);u.lang=lang;u.rate=.86;
 const voices=speechSynthesis.getVoices();let v=voices.find(x=>x.lang.toLowerCase()==='ar-eg')||voices.find(x=>x.lang.toLowerCase().startsWith('ar'));
 if(v)u.voice=v;speechSynthesis.speak(u);
}
const dictationBanks={buds:['أب','أم','باب','قطة','ماما','بابا'],kg1:['أسد','أرنب','باب','توت','قمر','شمس','سمكة','وردة','كتاب'],kg2:['مدرسة','تفاحة','فراشة','حديقة','كتاب','عصفور','مكتبة','سيارة','نافذة','زهرة'],kg3:['المعلمة','الحضانة','القراءة','الكتابة','النجاح','الطبيعة','المستقبل','التعاون','النظافة','المدرسة']};
function setupDictation(){const l=levels[userData.level];document.getElementById('dictationLevelLabel').innerText='المستوى: '+l.name;dictIndex=0;currentWord=dictationBanks[userData.level][0];document.getElementById('dictationResult').innerText='';document.getElementById('dictationInput').value=''}
function speakDictation(){speak(currentWord)}
function checkDictation(){const val=document.getElementById('dictationInput').value.trim(),r=document.getElementById('dictationResult');if(val===currentWord){r.innerText='برافو عليك يا بطل! إجابة صح 👏 (+10 نقاط)';r.style.color='green';addPoints(10)}else{r.innerText='لسه فيها غلطة يا بطل، جرّب تاني.';r.style.color='red'}}
function nextDictation(){const a=dictationBanks[userData.level];dictIndex=(dictIndex+1)%a.length;currentWord=a[dictIndex];document.getElementById('dictationInput').value='';document.getElementById('dictationResult').innerText='';speakDictation()}
const animals=[['🐰','أرنب','Rabbit'],['🦁','أسد','Lion'],['🐘','فيل','Elephant'],['🐱','قطة','Cat'],['🐶','كلب','Dog'],['🦒','زرافة','Giraffe'],['🦆','بطة','Duck'],['🐒','قرد','Monkey'],['🐟','سمكة','Fish'],['🐄','بقرة','Cow'],['🐎','حصان','Horse'],['🐢','سلحفاة','Turtle']];
function renderAnimals(){const g=document.getElementById('animalsGrid');g.innerHTML='';animals.forEach(a=>{const d=document.createElement('div');d.className='animal';d.innerHTML=`<div class="emoji">${a[0]}</div><b>${a[1]}</b><br><small>${a[2]}</small>`;d.onclick=()=>{speak('دي '+a[1]);setTimeout(()=>speak(a[2],'en-US'),1300)};g.appendChild(d)})}
const arChars='أبتثجحخدذرزسشصضطظعغفقكلمنهوي'.split(''),enChars='ABCDEFGHIJKLMNOPQRSTUVWXYZ'.split('');let drawLang='ar',charIdx=0,drawing=false;
const canvas=document.getElementById('drawCanvas'),ctx=canvas.getContext('2d');
function setDrawLang(l){drawLang=l;charIdx=0;updateDrawGuide()}
function nextChar(){charIdx=(charIdx+1)%(drawLang==='ar'?arChars:enChars).length;updateDrawGuide()}
function updateDrawGuide(){const ch=(drawLang==='ar'?arChars:enChars)[charIdx];document.getElementById('drawGuide').innerText='يلا ارسم الحرف: '+ch;clearCanvas();ctx.font='bold 180px Tahoma';ctx.fillStyle='#e7e7e7';ctx.textAlign='center';ctx.textBaseline='middle';ctx.fillText(ch,160,160)}
function clearCanvas(){ctx.clearRect(0,0,320,320)}
function pos(e){const r=canvas.getBoundingClientRect(),t=e.touches?e.touches[0]:e;return{x:(t.clientX-r.left)*canvas.width/r.width,y:(t.clientY-r.top)*canvas.height/r.height}}
canvas.addEventListener('pointerdown',e=>{drawing=true;canvas.setPointerCapture(e.pointerId);const p=pos(e);ctx.beginPath();ctx.moveTo(p.x,p.y)});
canvas.addEventListener('pointermove',e=>{if(!drawing)return;const p=pos(e);ctx.lineWidth=8;ctx.lineCap='round';ctx.strokeStyle='#ff6b6b';ctx.lineTo(p.x,p.y);ctx.stroke()});
canvas.addEventListener('pointerup',()=>drawing=false);canvas.addEventListener('pointercancel',()=>drawing=false);
function initMemory(){const icons=['🍎','🍌','🐱','🦁','🚗','🐟'];const deck=[...icons,...icons].sort(()=>Math.random()-.5),g=document.getElementById('memoryGrid');g.innerHTML='';memFlipped=[];deck.forEach(icon=>{const c=document.createElement('div');c.className='mem';c.dataset.icon=icon;c.innerText='❔';c.onclick=()=>{if(c.classList.contains('flipped')||memFlipped.length===2)return;c.classList.add('flipped');c.innerText=icon;memFlipped.push(c);if(memFlipped.length===2){if(memFlipped[0].dataset.icon===memFlipped[1].dataset.icon){addPoints(5);memFlipped=[]}else setTimeout(()=>{memFlipped.forEach(x=>{x.classList.remove('flipped');x.innerText='❔'});memFlipped=[]},750)}};g.appendChild(c)})}

// جزء عمّ: تحميل النص القرآني والتلاوة من مصادر خارجية موثوقة
const juzAmma=[['النبأ',78],['النازعات',79],['عبس',80],['التكوير',81],['الانفطار',82],['المطففين',83],['الانشقاق',84],['البروج',85],['الطارق',86],['الأعلى',87],['الغاشية',88],['الفجر',89],['البلد',90],['الشمس',91],['الليل',92],['الضحى',93],['الشرح',94],['التين',95],['العلق',96],['القدر',97],['البينة',98],['الزلزلة',99],['العاديات',100],['القارعة',101],['التكاثر',102],['العصر',103],['الهمزة',104],['الفيل',105],['قريش',106],['الماعون',107],['الكوثر',108],['الكافرون',109],['النصر',110],['المسد',111],['الإخلاص',112],['الفلق',113],['الناس',114]];
function setupQuran(){const s=document.getElementById('surahSelect');if(s.options.length)return;juzAmma.forEach(([name,n])=>{const o=document.createElement('option');o.value=n;o.textContent='سورة '+name;s.appendChild(o)});loadSurah(78)}
async function loadSurah(n){
 const status=document.getElementById('quranStatus'),container=document.getElementById('quranContainer'),audio=document.getElementById('quranAudio');status.innerText='جاري تحميل السورة...';container.innerHTML='';audio.removeAttribute('src');audio.load();
 try{
  const [q,a]=await Promise.all([fetch(`https://api.alquran.cloud/v1/surah/${n}/quran-uthmani`),fetch(`https://api.mp3quran.net/v4/recitations/mahmoud-husary/r1/surahs/${n}`)]);
  if(!q.ok||!a.ok)throw new Error('تعذر التحميل');const qj=await q.json(),aj=await a.json();
  const surah=qj.data, verses=surah.ayahs.map(x=>x.text+' ۝'+x.numberInSurah).join(' ');
  const d=document.createElement('div');d.className='surah';const h=document.createElement('h3');h.textContent='سورة '+surah.name;const p=document.createElement('div');p.className='ayah';p.textContent=verses;d.append(h,p);container.appendChild(d);
  const file=aj.data.files.mp3_64?.url||aj.data.files.original?.url;if(!file)throw new Error('ملف التلاوة غير متاح');audio.src=file;status.innerText='تلاوة الشيخ محمود خليل الحصري – حفص عن عاصم. اضغط تشغيل للاستماع.';audio.load();
 }catch(e){status.innerText='حصلت مشكلة في تحميل السورة. اتأكد من الإنترنت وجرب تاني.'}
}
function normalize(s){return s.trim().replace(/[ـًٌٍَُِّْٰٱ]/g,'').replace(/[،,]/g,' ').replace(/\s+/g,' ')}
function renderHomework(){
 const level=levels[userData.level],box=document.getElementById('homeworkQuestions');document.getElementById('hwLevel').innerText='المستوى الحالي: '+level.name+' | اليوم رقم '+(userData.hwDay||1);
 document.getElementById('hwInstruction').innerText='اكتب الإجابات في الخانات باستخدام كيبورد الموبايل، وبعد ما تراجعها دوس «تأكيد الواجب». لازم كل الإجابات تكون صحيحة.';
 box.innerHTML='';level.homework.forEach((q,i)=>{const d=document.createElement('div');d.className='hw-question';const label=document.createElement('label');label.textContent=(i+1)+'. '+q.q;const input=document.createElement('input');input.type='text';input.id='hw_'+i;input.autocomplete='off';input.placeholder='اكتب إجابتك هنا';input.setAttribute('aria-label','إجابة السؤال '+(i+1));d.append(label,input);box.appendChild(d)});
 const done=userData.hwDoneDate===today();document.getElementById('hwStatusMsg').innerText=done?'🎉 برافو! واجب النهارده متسجل صح والملاهي مفتوحة.':'لسه الواجب مستني إجاباتك.';
}
function today(){const d=new Date();return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`}
function submitHomework(){
 const qs=levels[userData.level].homework;let wrong=[];
 qs.forEach((q,i)=>{const el=document.getElementById('hw_'+i);const value=normalize(el.value);const ok=q.a.some(a=>normalize(a)===value);el.style.borderColor=ok?'#25a55b':'#e74c3c';if(!ok)wrong.push(i+1)});
 const msg=document.getElementById('hwStatusMsg');
 if(wrong.length){msg.style.color='#c0392b';msg.innerText='فيه خطأ في السؤال رقم '+wrong.join(' و')+'، راجع إجابتك وحاول تاني يا بطل.';speak('فيه إجابة غلط، حاول تاني يا بطل');return}
 if(userData.hwDoneDate!==today()){userData.hwDoneDate=today();addPoints(20)}save();msg.style.color='green';msg.innerText='عاش يا بطل ! كل الإجابات صح، الواجب اتأكد والملاهي اتفتحت 🎉';speak('برافو يا بطل، الواجب كله صح');checkAmusementLock();
}
function checkAmusementLock(){const ok=userData&&userData.hwDoneDate===today();document.getElementById('amusementLocked').classList.toggle('hidden',!!ok);document.getElementById('amusementUnlocked').classList.toggle('hidden',!ok)}
function startBalloonGame(){score=0;document.getElementById('gameScore').innerText='0';const area=document.getElementById('gameArea');area.innerHTML='';clearInterval(gameTimer);gameTimer=setInterval(()=>{const b=document.createElement('div');b.className='balloon';b.textContent=['🎈','⭐','🎉','🦄'][Math.floor(Math.random()*4)];b.style.left=Math.random()*Math.max(0,area.clientWidth-45)+'px';b.style.bottom='0';b.onclick=()=>{score++;document.getElementById('gameScore').innerText=score;b.remove();addPoints(1)};area.appendChild(b);let y=0;const rise=setInterval(()=>{y+=4;b.style.bottom=y+'px';if(y>area.clientHeight){clearInterval(rise);b.remove()}},40)},700);setTimeout(()=>clearInterval(gameTimer),30000)}
function shareProgressWA(){const msg=`إنجاز طفل حضانة نور الحياة 🌟%0Aالطفل: ${encodeURIComponent(userData.childName)}%0Aالمستوى: ${encodeURIComponent(levels[userData.level].name)}%0Aالنقاط: ${userData.points||0}`;window.open('https://wa.me/?text='+msg,'_blank')}
if(userData)initApp();
</script>
</body>
</html>
