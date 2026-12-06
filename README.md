
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101b35">
<title>LINK - تواصل بلا حدود</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,Tahoma,sans-serif;background:#f2f4f8;color:#182235}
button,input{font:inherit}
button{cursor:pointer;border:0}
:root{--blue:#246bfd;--dark:#101b35;--light:#eaf0ff}
.auth{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px;background:linear-gradient(140deg,#101b35,#183d79,#246bfd)}
.auth-box{width:100%;max-width:410px;background:white;border-radius:22px;padding:30px;box-shadow:0 15px 50px #0004}
.logo{text-align:center;font-size:43px;font-weight:900;color:var(--blue);letter-spacing:-2px}
.tag{text-align:center;color:#778195;margin:8px 0 25px}
.auth h2{text-align:center;font-size:22px}
.field{width:100%;padding:14px;margin:8px 0;border:1px solid #e0e5ed;border-radius:11px;outline:none;background:#fafbfe}
.field:focus{border-color:var(--blue)}
.primary{background:var(--blue);color:white;padding:14px;border-radius:11px;font-weight:bold}
.full{width:100%;margin-top:10px}
.secondary{background:#edf2ff;color:var(--blue);padding:13px;border-radius:11px;font-weight:bold}
.switch{text-align:center;color:#68758a;font-size:14px;margin-top:20px}
.switch button{background:none;color:var(--blue);font-weight:bold}
.msg{font-size:13px;color:#d33;text-align:center;min-height:20px;margin:8px 0}
.app{display:none}
.header{height:60px;background:white;position:sticky;top:0;z-index:10;display:flex;align-items:center;gap:12px;padding:0 15px;box-shadow:0 1px 5px #0001}
.brand{font-size:28px;font-weight:900;color:var(--blue)}
.search{flex:1;max-width:450px;border:0;background:#f0f2f6;padding:11px 15px;border-radius:25px;outline:none}
.headbtn{width:40px;height:40px;border-radius:50%;background:#edf1f8;font-size:19px}
.container{max-width:1050px;margin:18px auto;padding:0 12px;display:grid;grid-template-columns:210px minmax(0,620px);gap:18px}
.sidebar{position:sticky;top:75px;height:max-content}
.menu{display:flex;align-items:center;gap:13px;padding:14px;border-radius:12px;font-weight:bold;cursor:pointer}
.menu.active,.menu:hover{background:#e6edff;color:var(--blue)}
.content{min-width:0}
.card{background:white;padding:15px;border-radius:14px;margin-bottom:14px;box-shadow:0 1px 4px #0000000b}
.stories{display:flex;gap:10px;overflow:auto}
.story{min-width:92px;height:135px;border-radius:13px;background:linear-gradient(150deg,#246bfd,#9bbcff);color:white;display:flex;justify-content:space-between;flex-direction:column;padding:10px;font-weight:bold}
.story.add{background:#edf2ff;color:#246bfd}
.avatar{width:42px;height:42px;border-radius:50%;background:#dce7ff;display:grid;place-items:center;font-size:22px;flex-shrink:0}
.composer{display:flex;gap:10px;align-items:center}
.composer input{flex:1;min-width:0;border:0;background:#f1f3f7;padding:13px;border-radius:25px}
.tools{display:flex;justify-content:space-around;border-top:1px solid #eee;margin-top:13px;padding-top:10px}
.tools button{background:white;color:#69758b;padding:8px}
.post-head{display:flex;align-items:center;gap:10px}
.post-text{line-height:1.7;white-space:pre-wrap;margin:15px 0}
.post-actions{display:flex;border-top:1px solid #eee;padding-top:8px;gap:5px}
.post-actions button{flex:1;padding:10px;background:white;color:#667085;border-radius:8px}
.post-actions button:hover{background:#f0f3f9}
.reels{display:none}
.reel{height:65vh;min-height:380px;max-height:650px;background:#111;border-radius:16px;color:white;display:flex;align-items:center;justify-content:center;text-align:center;padding:25px;font-size:23px}
.bottom{display:none;position:fixed;bottom:0;left:0;right:0;background:white;justify-content:space-around;padding:10px 2px calc(10px + env(safe-area-inset-bottom));z-index:15;border-top:1px solid #ddd}
.bottom button{background:none;color:#667085;font-size:11px;display:flex;flex-direction:column;gap:4px;align-items:center}
.bottom button b{font-size:22px}
.notice{font-size:13px;color:#68758a;line-height:1.6}
@media(max-width:700px){
.container{display:block;margin:10px auto;padding:0 8px}
.sidebar{display:none}
.bottom{display:flex}
body{padding-bottom:75px}
.header{padding:0 9px}
.search{width:100%;font-size:13px}
}
</style>
</head>
<body>

<!-- تسجيل الدخول -->
<section class="auth" id="auth">
<div class="auth-box">
<div class="logo">LINK</div>
<p class="tag">عالمك الاجتماعي في مكان واحد</p>

<div id="loginForm">
<h2>مرحبًا بعودتك</h2>
<p class="tag">سجل الدخول إلى حسابك</p>
<input class="field" id="loginEmail" type="email" placeholder="البريد الإلكتروني">
<input class="field" id="loginPassword" type="password" placeholder="كلمة المرور">
<div class="msg" id="loginMsg"></div>
<button class="primary full" onclick="login()">تسجيل الدخول</button>
<button class="secondary full" onclick="resetPassword()">نسيت كلمة المرور؟</button>
<div class="switch">ليس لديك حساب؟ <button onclick="showRegister()">إنشاء حساب جديد</button></div>
</div>

<div id="registerForm" style="display:none">
<h2>انضم إلى LINK</h2>
<input class="field" id="regName" placeholder="الاسم الكامل">
<input class="field" id="regEmail" type="email" placeholder="البريد الإلكتروني">
<input class="field" id="regPassword" type="password" placeholder="كلمة المرور - 6 أحرف على الأقل">
<div class="msg" id="regMsg"></div>
<button class="primary full" onclick="register()">إنشاء حساب</button>
<div class="switch">لديك حساب؟ <button onclick="showLogin()">تسجيل الدخول</button></div>
</div>
<p class="notice" style="text-align:center;margin-top:22px">منصة LINK © 2026</p>
</div>
</section>

<!-- التطبيق -->
<section class="app" id="app">
<header class="header">
<div class="brand">LINK</div>
<input class="search" placeholder="ابحث عن أشخاص ومنشورات">
<button class="headbtn" onclick="alert('الإشعارات')">🔔</button>
<button class="headbtn" onclick="logout()">👤</button>
</header>

<div class="container">
<aside class="sidebar">
<div class="menu active" onclick="page('home',this)">🏠 الرئيسية</div>
<div class="menu" onclick="page('friends',this)">👥 الأصدقاء</div>
<div class="menu" onclick="page('messages',this)">💬 الرسائل</div>
<div class="menu" onclick="page('reels',this)">🎬 الفيديوهات</div>
<div class="menu" onclick="page('profile',this)">👤 ملفي الشخصي</div>
<div class="menu" onclick="logout()">🚪 تسجيل الخروج</div>
</aside>

<main class="content">
<section id="home">
<div class="card">
<h3>القصص والحالات</h3>
<div class="stories">
<div class="story add"><span>＋</span><span>أضف قصتك</span></div>
<div class="story"><span>👤</span><span>قصص الأصدقاء</span></div>
<div class="story"><span>🌟</span><span>لحظات جديدة</span></div>
<div class="story"><span>🎨</span><span>اكتشف</span></div>
</div>
</div>

<div class="card">
<div class="composer">
<div class="avatar">👤</div>
<input id="postText" placeholder="بماذا تفكر؟">
</div>
<div class="tools">
<button onclick="document.getElementById('photo').click()">📷 صورة</button>
<button onclick="document.getElementById('video').click()">🎬 فيديو</button>
<button onclick="publish()">➕ نشر</button>
</div>
<input id="photo" type="file" accept="image/*" hidden>
<input id="video" type="file" accept="video/*" hidden>
</div>
<div id="feed"></div>
</section>

<section id="reels" class="reels">
<div class="reel">
<div>🎬<br><br>LINK REELS<br><small>مساحة الفيديوهات القصيرة</small></div>
</div>
</section>

<section id="friends" style="display:none">
<div class="card"><h2>الأصدقاء</h2><p>قريبًا: البحث عن الأصدقاء وإرسال الطلبات.</p></div>
</section>
<section id="messages" style="display:none">
<div class="card"><h2>الرسائل</h2><p>قريبًا: المحادثات الخاصة.</p></div>
</section>
<section id="profile" style="display:none">
<div class="card"><div class="avatar">👤</div><h2 id="userName"></h2><p id="userEmail"></p><p>ملفك الشخصي على LINK</p></div>
</section>
</main>
</div>

<nav class="bottom">
<button onclick="page('home')"><b>🏠</b>الرئيسية</button>
<button onclick="page('friends')"><b>👥</b>الأصدقاء</button>
<button onclick="page('reels')"><b>🎬</b>فيديو</button>
<button onclick="page('messages')"><b>💬</b>الرسائل</button>
<button onclick="page('profile')"><b>👤</b>حسابي</button>
</nav>
</section>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
// ضع بيانات مشروع Supabase هنا بعد إنشائه
const SUPABASE_URL = "ضع_رابط_مشروعك_هنا";
const SUPABASE_KEY = "ضع_مفتاح_PUBLISHABLE_هنا";

let db = null;
if(SUPABASE_URL.startsWith("https://") && !SUPABASE_URL.includes("ضع_")){
  db = window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
}

function showRegister(){
 document.getElementById('loginForm').style.display='none';
 document.getElementById('registerForm').style.display='block';
}
function showLogin(){
 document.getElementById('registerForm').style.display='none';
 document.getElementById('loginForm').style.display='block';
}
function message(id,text){
 document.getElementById(id).textContent=text;
}
async function register(){
 if(!db){message('regMsg','يجب ربط قاعدة بيانات Supabase أولًا');return}
 const name=document.getElementById('regName').value.trim();
 const email=document.getElementById('regEmail').value.trim();
 const password=document.getElementById('regPassword').value;
 if(!name||!email||password.length<6){message('regMsg','أكمل البيانات وتأكد أن كلمة المرور 6 أحرف على الأقل');return}
 const {data,error}=await db.auth.signUp({
  email,password,options:{data:{full_name:name}}
 });
 if(error){message('regMsg',error.message);return}
 message('regMsg','تم إنشاء الحساب. تحقق من بريدك الإلكتروني إذا طُلب منك ذلك.');
}
async function login(){
 if(!db){message('loginMsg','قاعدة البيانات غير مربوطة بعد. سنكمل إعدادها أولًا.');return}
 const email=document.getElementById('loginEmail').value.trim();
 const password=document.getElementById('loginPassword').value;
 const {data,error}=await db.auth.signInWithPassword({email,password});
 if(error){message('loginMsg',error.message);return}
 openApp(data.user);
}
async function resetPassword(){
 if(!db){message('loginMsg','اربط Supabase أولًا');return}
 const email=document.getElementById('loginEmail').value.trim();
 if(!email){message('loginMsg','اكتب بريدك الإلكتروني أولًا');return}
 const {error}=await db.auth.resetPasswordForEmail(email);
 message('loginMsg',error?error.message:'تم إرسال رابط استعادة كلمة المرور إذا كان البريد مسجلًا.');
}
function openApp(user){
 document.getElementById('auth').style.display='none';
 document.getElementById('app').style.display='block';
 document.getElementById('userName').textContent=user.user_metadata?.full_name||'عضو LINK';
 document.getElementById('userEmail').textContent=user.email||'';
}
async function logout(){
 if(db)await db.auth.signOut();
 document.getElementById('app').style.display='none';
 document.getElementById('auth').style.display='flex';
}
function page(id,btn){
 ['home','reels','friends','messages','profile'].forEach(x=>{
  document.getElementById(x).style.display=x===id?'block':'none';
 });
 if(btn){
  document.querySelectorAll('.menu').forEach(x=>x.classList.remove('active'));
  btn.classList.add('active');
 }
}
function publish(){
 const input=document.getElementById('postText');
 if(!input.value.trim()){alert('اكتب شيئًا قبل النشر');return}
 const p=document.createElement('div');
 p.className='card';
 const h=document.createElement('b');
 h.textContent='عضو LINK';
 const t=document.createElement('p');
 t.textContent=input.value;
 p.append(h,t);
 document.getElementById('feed').prepend(p);
 input.value='';
}
async function checkSession(){
 if(!db)return;
 const {data}=await db.auth.getSession();
 if(data.session)openApp(data.session.user);
}
if(db){
 db.auth.onAuthStateChange((event,session)=>{
  if(session)openApp(session.user);
 });
 checkSession();
}
</script>
</body>
</html>
