<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>جوال VICE CITY</title>  
<style>  
  :root {  
    --bg-wall: linear-gradient(180deg, #09090d 0%, #050507 100%);  
    --accent: #e5e7eb;  
    --gold: #f5b942;  
    --glass: rgba(16, 16, 22, 0.94);  
    --border: rgba(255, 255, 255, 0.14);  
    --text: #f5f5f7;  
    --muted: #9a9aa6;  
  }  
  * { box-sizing: border-box; font-family: "Tahoma", "Segoe UI", sans-serif; }  
  body { margin: 0; min-height: 100vh; background: #030305; display: flex; align-items: center; justify-content: center; padding: 16px; color: var(--text); }  
  .phone { width: 390px; max-width: 100%; height: 780px; max-height: 94vh; border-radius: 40px; border: 8px solid #16161c; box-shadow: 0 0 0 2px #2b2b36, 0 24px 70px rgba(0,0,0,0.95); overflow: hidden; position: relative; background: var(--bg-wall); background-size: cover; background-position: center; display: flex; flex-direction: column; }  
  .status-bar { display: flex; justify-content: space-between; align-items: center; padding: 10px 18px 6px; font-size: 12px; background: #050507; border-bottom: 1px solid var(--border); z-index: 5; }  
  .badge-vc { color: var(--gold); font-weight: bold; letter-spacing: 0.5px; }  
  .welcome-overlay { position: absolute; inset: 0; background: #050507; z-index: 50; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 28px; transition: opacity 0.45s ease; }  
  .welcome-overlay.hidden { opacity: 0; pointer-events: none; }  
  .retro-title { font-size: 30px; font-weight: 900; color: #ffffff; letter-spacing: 2px; margin: 0 0 12px; }  
  .welcome-msg { font-size: 18px; color: var(--gold); border: 1px solid var(--border); background: #0d0d12; padding: 12px 18px; border-radius: 14px; margin-bottom: 24px; }  
  .lock-screen { position: absolute; inset: 0; background: rgba(5, 5, 7, 0.97); backdrop-filter: blur(14px); z-index: 40; display: none; flex-direction: column; align-items: center; justify-content: center; padding: 24px; gap: 14px; }  
  .lock-screen.active { display: flex; }  
  .screen { flex: 1; overflow-y: auto; padding: 14px; display: none; flex-direction: column; gap: 12px; }  
  .screen.active { display: flex; }  
  .home-header { background: #0d0d12; border: 1px solid var(--border); border-radius: 18px; padding: 14px; display: flex; justify-content: space-between; align-items: center; }  
  .apps-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 6px; }  
  .app-icon { background: var(--glass); border: 1px solid var(--border); border-radius: 18px; padding: 14px 8px; display: flex; flex-direction: column; align-items: center; gap: 7px; cursor: pointer; transition: transform 0.15s, border-color 0.15s, background 0.15s; }  
  .app-icon:hover, .app-icon:focus-visible { transform: translateY(-2px); border-color: #ffffff; background: #1a1a23; outline: none; }  
  .app-icon span.ico { font-size: 26px; }  
  .app-icon span.lbl { font-size: 12px; font-weight: bold; text-align: center; }  
  .app-top { display: flex; align-items: center; justify-content: space-between; background: var(--glass); padding: 10px 14px; border-radius: 14px; border: 1px solid var(--border); }  
  .card { background: var(--glass); border: 1px solid var(--border); border-radius: 14px; padding: 12px; }  
  input, textarea, select { width: 100%; background: #060609; border: 1px solid var(--border); color: #fff; border-radius: 10px; padding: 9px 11px; font-size: 13px; outline: none; }  
  input:focus, textarea:focus, select:focus { border-color: #ffffff; }  
  button { background: #1f1f28; color: #fff; border: 1px solid rgba(255, 255, 255, 0.22); border-radius: 10px; padding: 9px 14px; font-weight: bold; cursor: pointer; font-size: 13px; }  
  button:hover, button:focus-visible { background: #2c2c38; outline: none; }  
  button.secondary { background: #121217; color: var(--muted); }  
  button.gold { background: var(--gold); color: #09090b; border-color: var(--gold); }  
  .row { display: flex; gap: 8px; }  
  .muted { color: var(--muted); font-size: 12px; }  
  .balance-box { font-size: 26px; font-weight: 900; color: var(--gold); margin: 6px 0; }  
  .msg-bubble { padding: 9px 12px; border-radius: 12px; background: #121218; border: 1px solid var(--border); margin-bottom: 8px; font-size: 13px; }  
  .msg-bubble.me { background: #1e1e28; border-color: rgba(255, 255, 255, 0.35); }  
  .video-card { background: linear-gradient(180deg, #16161d, #07070a); border: 1px solid var(--border); border-radius: 16px; padding: 18px; min-height: 180px; display: flex; flex-direction: column; justify-content: space-between; }  
  .dock { padding: 10px 18px 14px; background: #050507; border-top: 1px solid var(--border); display: flex; justify-content: space-around; z-index: 10; }  
  .dock button { background: #121217; border-radius: 999px; padding: 8px 16px; }  
  .toast { position: absolute; bottom: 76px; left: 50%; transform: translateX(-50%); background: #0c0c10; color: var(--gold); border: 1px solid var(--gold); padding: 8px 14px; border-radius: 999px; font-size: 12px; z-index: 60; display: none; white-space: nowrap; }  
</style>  
</head>  
<body>  
<div class="phone" id="phone">  
  <div class="status-bar"><span id="clock">02:12</span><span class="badge-vc">VICE CITY</span><span id="myNumberTop">VC-7741</span></div>  
  <div class="welcome-overlay" id="welcomeOverlay">  
    <div class="retro-title">VICE CITY</div>  
    <div class="welcome-msg">مرحباً بك في مدينة VICE CITY</div>  
    <p class="muted" style="margin-bottom:18px;">الرمز الافتراضي: <b>اسرار</b></p>  
    <button class="gold" onclick="enterPhone()">دخول إلى الجوال</button>  
  </div>  
  <div class="lock-screen" id="lockScreen">  
    <div style="font-size:32px;">🔒</div>  
    <h3 style="margin:0;">أدخل الرمز السري</h3>  
    <input type="password" id="passInput" placeholder="اكتب الرمز السري (اسرار)" onkeydown="if(event.key==='Enter')unlock()">  
    <button class="gold" style="width:100%;" onclick="unlock()">فتح القفل</button>  
    <div class="muted" id="lockHint">الرمز الافتراضي: اسرار</div>  
  </div>  
  <div class="screen active" id="screen-home">  
    <div class="home-header">  
      <div><div style="font-weight:bold;">رقمي: <span id="myNumberLabel" style="color:var(--gold);">VC-7741</span></div><div class="muted">بنك فايس سيتي: <span id="homeBalance">$15,000</span></div></div>  
      <button class="secondary" onclick="lockPhone()">قفل</button>  
    </div>  
    <div class="apps-grid">  
      <div class="app-icon" tabindex="0" onclick="openApp('phone')"><span class="ico">📞</span><span class="lbl">مكالمات</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('messages')"><span class="ico">💬</span><span class="lbl">رسائل رسبكت</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('x')"><span class="ico">𝕏</span><span class="lbl">إكس</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('tiktok')"><span class="ico">🎵</span><span class="lbl">تيك توك</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('darkchat')"><span class="ico">🕶️</span><span class="lbl">دارك شات</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('bank')"><span class="ico">🏦</span><span class="lbl">بنك Vice City</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('haraj')"><span class="ico">🏷️</span><span class="lbl">الحراج</span></div>  
      <div class="app-icon" tabindex="0" onclick="openApp('settings')"><span class="ico">⚙️</span><span class="lbl">الرمز والخلفيات</span></div>  
    </div>  
  </div>  
  <div class="screen" id="screen-phone">  
    <div class="app-top"><strong>📞 المكالمات</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div class="card"><div class="muted">رقمك: <b id="callMyNum">VC-7741</b></div><input id="callTarget" placeholder="أدخل رقم للاتصال (مثال: VC-9090)" style="margin:8px 0;"><button style="width:100%;" onclick="makeCall()">اتصال الآن</button></div>  
    <div class="card" id="callStatus">جاهز للاتصال...</div>  
  </div>  
  <div class="screen" id="screen-messages">  
    <div class="app-top"><strong>💬 رسائل رسبكت</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div class="card">  
      <div class="row" style="margin-bottom:8px;"><input id="msgToNum" placeholder="رقم المستلم (مثال: VC-8820)"><input id="msgTransferAmt" type="number" placeholder="تحويل $" style="max-width:110px;"></div>  
      <div class="row"><input id="msgText" placeholder="اكتب رسالة رسبكت..."><button onclick="sendMsg()">إرسال</button></div>  
    </div>  
    <div id="msgList"></div>  
  </div>  
  <div class="screen" id="screen-x">  
    <div class="app-top"><strong>𝕏 إكس Vice City</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div class="card"><textarea id="xInput" rows="2" placeholder="وش صاير في فايس سيتي؟"></textarea><button style="margin-top:8px;width:100%;" onclick="postX()">نشر تغريدة</button></div>  
    <div id="xFeed"></div>  
  </div>  
  <div class="screen" id="screen-tiktok">  
    <div class="app-top"><strong>🎵 تيك توك VC</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div class="card row"><input id="ttTitle" placeholder="عنوان مقطع جديد..."><button onclick="addTikTok()">رفع</button></div>  
    <div id="ttFeed"></div>  
  </div>  
  <div class="screen" id="screen-darkchat">  
    <div class="app-top"><strong>🕶️ دارك شات</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div id="darkList"></div>  
    <div class="card row"><input id="darkInput" placeholder="رسالة مشفرة مجهولة..."><button onclick="sendDark()">إرسال</button></div>  
  </div>  
  <div class="screen" id="screen-bank">  
    <div class="app-top"><strong>🏦 بنك Vice City</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div class="card">  
      <div class="muted">الرصيد الحالي</div><div class="balance-box" id="bankBalance">$15,000</div>  
      <div class="row"><input id="bankAmt" type="number" placeholder="المبلغ $"><button class="gold" onclick="bankOp('deposit')">إيداع</button><button class="secondary" onclick="bankOp('withdraw')">سحب</button></div>  
    </div>  
    <div class="card" id="bankLog"></div>  
  </div>  
  <div class="screen" id="screen-haraj">  
    <div class="app-top"><strong>🏷️ حراج Vice City</strong><button class="secondary" onclick="openApp('home')">رجوع</button></div>  
    <div class="card">  
      <div class="row" style="margin-bottom:8px;"><input id="itemName" placeholder="  
