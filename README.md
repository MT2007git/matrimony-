# matrimony-<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vivah — Sacred Unions, Modern Connections</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #fdf6ee;
    --deep: #1a0a00;
    --saffron: #d4522a;
    --gold: #c9921a;
    --rose: #e8b4a0;
    --muted: #8a6a5a;
    --card: #fff9f3;
    --border: #e8d8c8;
    --success: #2d7a4f;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--cream);
    font-family: 'DM Sans', sans-serif;
    color: var(--deep);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ── BACKGROUND ORNAMENT ── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background:
      radial-gradient(ellipse 60% 40% at 80% 10%, rgba(212,82,42,.07) 0%, transparent 70%),
      radial-gradient(ellipse 50% 50% at 10% 80%, rgba(201,146,26,.06) 0%, transparent 70%);
    pointer-events: none; z-index: 0;
  }

  /* ── HEADER ── */
  header {
    display: flex; align-items: center; justify-content: space-between;
    padding: 1.4rem 4rem;
    border-bottom: 1px solid var(--border);
    background: rgba(253,246,238,.92);
    backdrop-filter: blur(8px);
    position: sticky; top: 0; z-index: 100;
  }

  .logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.9rem; font-weight: 600; color: var(--saffron);
    letter-spacing: .04em;
  }
  .logo span { color: var(--gold); }

  .nav-tagline {
    font-size: .78rem; letter-spacing: .14em; text-transform: uppercase;
    color: var(--muted);
  }

  /* ── HERO ── */
  .hero {
    text-align: center; padding: 5rem 2rem 3.5rem;
    position: relative; z-index: 1;
  }

  .hero-badge {
    display: inline-block;
    background: linear-gradient(135deg, #fde8c8, #fad4b0);
    color: var(--saffron); font-size: .72rem; letter-spacing: .18em;
    text-transform: uppercase; padding: .35rem 1rem; border-radius: 2rem;
    margin-bottom: 1.4rem; font-weight: 500;
  }

  .hero h1 {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(2.4rem, 5vw, 4rem);
    font-weight: 300; line-height: 1.2;
    color: var(--deep);
    margin-bottom: 1rem;
  }

  .hero h1 em { color: var(--saffron); font-style: italic; }

  .hero p {
    color: var(--muted); font-size: 1.05rem; max-width: 480px; margin: 0 auto 2.5rem;
    line-height: 1.7;
  }

  /* ── PROGRESS STEPS ── */
  .steps {
    display: flex; justify-content: center; gap: 0; margin-bottom: 3rem;
    position: relative; z-index: 1;
  }

  .step {
    display: flex; flex-direction: column; align-items: center; gap: .4rem;
    position: relative;
  }

  .step:not(:last-child)::after {
    content: '';
    position: absolute; top: 1.1rem; left: calc(50% + 1.2rem);
    width: calc(100% - 2.4rem); height: 1px;
    background: var(--border);
    min-width: 60px;
  }

  .step-num {
    width: 2.2rem; height: 2.2rem; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: .8rem; font-weight: 500;
    border: 1.5px solid var(--border);
    background: var(--cream); color: var(--muted);
    transition: all .3s;
  }

  .step.active .step-num {
    background: var(--saffron); color: #fff; border-color: var(--saffron);
    box-shadow: 0 0 0 4px rgba(212,82,42,.15);
  }

  .step.done .step-num {
    background: var(--success); color: #fff; border-color: var(--success);
  }

  .step-label {
    font-size: .68rem; letter-spacing: .08em; text-transform: uppercase;
    color: var(--muted); white-space: nowrap;
  }

  .step.active .step-label { color: var(--saffron); font-weight: 500; }

  /* ── MAIN CARD ── */
  .card-wrap {
    max-width: 780px; margin: 0 auto 4rem; padding: 0 1.5rem;
    position: relative; z-index: 1;
  }

  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 1.5rem;
    padding: 3rem 3.5rem;
    box-shadow: 0 8px 40px rgba(26,10,0,.07);
    position: relative;
    overflow: hidden;
  }

  .card::before {
    content: '❃';
    font-size: 8rem; opacity: .04; position: absolute;
    top: -1.5rem; right: -1rem; pointer-events: none;
    font-family: serif; color: var(--saffron);
  }

  .section-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.6rem; font-weight: 400;
    color: var(--deep); margin-bottom: .4rem;
  }
  .section-sub {
    font-size: .83rem; color: var(--muted); margin-bottom: 2rem;
  }

  .divider {
    height: 1px; background: var(--border); margin: 2rem 0;
  }

  /* ── FORM GRID ── */
  .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2rem; }
  .grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1.2rem; }
  .full { grid-column: 1/-1; }

  .field { display: flex; flex-direction: column; gap: .45rem; }

  label {
    font-size: .75rem; letter-spacing: .1em; text-transform: uppercase;
    color: var(--muted); font-weight: 500;
  }

  input, select, textarea {
    border: 1.5px solid var(--border);
    border-radius: .6rem;
    padding: .75rem 1rem;
    font-family: 'DM Sans', sans-serif;
    font-size: .93rem;
    background: #fff;
    color: var(--deep);
    transition: border-color .2s, box-shadow .2s;
    appearance: none; -webkit-appearance: none;
    width: 100%;
  }

  input:focus, select:focus, textarea:focus {
    outline: none;
    border-color: var(--saffron);
    box-shadow: 0 0 0 3px rgba(212,82,42,.1);
  }

  select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%238a6a5a' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat; background-position: right 1rem center;
    padding-right: 2.5rem;
  }

  textarea { resize: vertical; min-height: 90px; }

  /* ── RADIO CHIPS ── */
  .chips { display: flex; flex-wrap: wrap; gap: .5rem; }

  .chip input { display: none; }

  .chip label {
    display: inline-flex; align-items: center; gap: .35rem;
    padding: .45rem 1rem; border-radius: 2rem;
    border: 1.5px solid var(--border);
    font-size: .83rem; cursor: pointer; letter-spacing: 0; text-transform: none;
    color: var(--deep); background: #fff;
    transition: all .2s; font-weight: 400;
  }

  .chip input:checked + label {
    background: var(--saffron); color: #fff; border-color: var(--saffron);
  }

  /* ── RANGE SLIDER ── */
  .range-wrap { display: flex; align-items: center; gap: 1rem; }

  input[type=range] {
    flex: 1; padding: 0; border: none; box-shadow: none;
    accent-color: var(--saffron); height: 4px;
    background: linear-gradient(to right, var(--saffron) var(--val, 50%), var(--border) var(--val, 50%));
    border-radius: 2px;
  }

  input[type=range]:focus { box-shadow: none; border: none; }

  .range-val {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.15rem; color: var(--saffron);
    min-width: 2.5rem; text-align: center;
  }

  /* ── PHOTO UPLOAD ── */
  .photo-upload {
    border: 2px dashed var(--border); border-radius: .8rem;
    padding: 2rem; text-align: center; cursor: pointer;
    transition: border-color .2s, background .2s;
  }
  .photo-upload:hover { border-color: var(--saffron); background: rgba(212,82,42,.03); }

  .photo-icon { font-size: 2rem; margin-bottom: .5rem; }
  .photo-text { font-size: .85rem; color: var(--muted); }
  .photo-text strong { color: var(--saffron); }

  #photo-preview {
    display: none; width: 80px; height: 80px; border-radius: 50%;
    object-fit: cover; margin: 0 auto .6rem;
    border: 3px solid var(--saffron);
  }

  /* ── HOROSCOPE TOGGLE ── */
  .toggle-row {
    display: flex; align-items: center; justify-content: space-between;
    background: #fff; border: 1.5px solid var(--border);
    border-radius: .6rem; padding: .8rem 1rem;
  }
  .toggle-label { font-size: .9rem; color: var(--deep); }
  .toggle-sub { font-size: .75rem; color: var(--muted); }

  .toggle {
    position: relative; width: 44px; height: 24px;
    flex-shrink: 0;
  }
  .toggle input { opacity: 0; width: 0; height: 0; }
  .slider-t {
    position: absolute; inset: 0; background: var(--border); border-radius: 999px;
    cursor: pointer; transition: background .2s;
  }
  .slider-t::before {
    content: ''; position: absolute;
    width: 18px; height: 18px; top: 3px; left: 3px;
    background: #fff; border-radius: 50%; transition: transform .2s;
    box-shadow: 0 1px 4px rgba(0,0,0,.2);
  }
  .toggle input:checked ~ .slider-t { background: var(--saffron); }
  .toggle input:checked ~ .slider-t::before { transform: translateX(20px); }

  /* ── BUTTONS ── */
  .btn-row { display: flex; justify-content: space-between; align-items: center; margin-top: 2rem; }

  .btn {
    padding: .85rem 2.2rem; border-radius: .7rem; font-size: .9rem; font-weight: 500;
    cursor: pointer; border: none; font-family: 'DM Sans', sans-serif;
    transition: all .2s;
  }

  .btn-primary {
    background: var(--saffron); color: #fff;
    box-shadow: 0 4px 16px rgba(212,82,42,.3);
  }
  .btn-primary:hover { background: #b8411f; transform: translateY(-1px); }

  .btn-ghost {
    background: transparent; color: var(--muted);
    border: 1.5px solid var(--border);
  }
  .btn-ghost:hover { border-color: var(--muted); color: var(--deep); }

  .btn-success {
    background: var(--success); color: #fff;
    box-shadow: 0 4px 16px rgba(45,122,79,.3);
  }

  /* ── NOTIFICATION TOAST ── */
  #toast-stack {
    position: fixed; bottom: 2rem; right: 2rem;
    display: flex; flex-direction: column; gap: .6rem;
    z-index: 9999;
  }

  .toast {
    background: var(--deep); color: #fff;
    padding: .9rem 1.4rem; border-radius: .8rem;
    font-size: .85rem; display: flex; align-items: center; gap: .7rem;
    box-shadow: 0 8px 30px rgba(0,0,0,.25);
    animation: slideIn .3s ease forwards;
    max-width: 320px;
  }

  .toast.success { background: #1e5c38; }
  .toast.info { background: #1a4a6e; }
  .toast.match { background: linear-gradient(135deg, #7a2c10, #c9921a); }

  .toast-icon { font-size: 1.1rem; flex-shrink: 0; }
  .toast-msg { line-height: 1.4; }

  @keyframes slideIn {
    from { transform: translateX(120%); opacity: 0; }
    to { transform: translateX(0); opacity: 1; }
  }
  @keyframes slideOut {
    from { transform: translateX(0); opacity: 1; }
    to { transform: translateX(120%); opacity: 0; }
  }

  /* ── MATCH NOTIFICATION PANEL ── */
  .match-panel {
    background: linear-gradient(135deg, #fff9f3, #fdf0e6);
    border: 1.5px solid var(--gold);
    border-radius: 1.2rem; padding: 2rem;
    margin-bottom: 1.5rem; display: none;
  }

  .match-panel-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.4rem; color: var(--gold); margin-bottom: 1rem;
    display: flex; align-items: center; gap: .5rem;
  }

  .match-card {
    background: #fff; border: 1px solid var(--border);
    border-radius: .8rem; padding: 1rem 1.2rem;
    display: flex; align-items: center; gap: 1rem;
    margin-bottom: .7rem; transition: box-shadow .2s; cursor: pointer;
  }
  .match-card:hover { box-shadow: 0 4px 16px rgba(0,0,0,.08); }

  .match-avatar {
    width: 48px; height: 48px; border-radius: 50%;
    background: linear-gradient(135deg, var(--rose), var(--saffron));
    display: flex; align-items: center; justify-content: center;
    font-size: 1.3rem; flex-shrink: 0;
  }

  .match-info { flex: 1; }
  .match-name { font-weight: 500; font-size: .92rem; }
  .match-detail { font-size: .78rem; color: var(--muted); margin-top: .15rem; }

  .match-pct {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem; color: var(--gold); font-weight: 600;
  }

  /* ── LIVE COUNTER ── */
  .live-bar {
    background: linear-gradient(135deg, #1a0a00, #3d1a08);
    color: #fde8c8; text-align: center;
    padding: .6rem; font-size: .8rem; letter-spacing: .08em;
  }
  .live-bar strong { color: var(--gold); }

  /* ── PROGRESS BAR ── */
  .progress-bar-wrap {
    height: 4px; background: var(--border);
    border-radius: 2px; margin-bottom: 2rem; overflow: hidden;
  }
  .progress-bar {
    height: 100%; background: linear-gradient(90deg, var(--saffron), var(--gold));
    border-radius: 2px; transition: width .5s ease;
  }

  /* ── SUCCESS SCREEN ── */
  .success-screen {
    text-align: center; padding: 3rem; display: none;
  }

  .success-icon {
    font-size: 4rem; margin-bottom: 1rem;
    animation: pop .5s ease;
  }

  @keyframes pop {
    0% { transform: scale(0); }
    80% { transform: scale(1.1); }
    100% { transform: scale(1); }
  }

  .success-screen h2 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2.2rem; font-weight: 400; margin-bottom: .7rem;
  }

  .success-screen p { color: var(--muted); line-height: 1.7; margin-bottom: 2rem; }

  .id-badge {
    display: inline-block;
    background: linear-gradient(135deg, #fde8c8, #fad4b0);
    color: var(--saffron); font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem; padding: .5rem 2rem; border-radius: .6rem;
    letter-spacing: .1em; margin-bottom: 1.5rem;
  }

  /* ── NOTIFICATION BELL ── */
  .bell-wrap {
    position: relative; cursor: pointer;
  }
  .bell-dot {
    position: absolute; top: -3px; right: -3px;
    width: 10px; height: 10px; background: var(--saffron);
    border-radius: 50%; border: 2px solid var(--cream);
    animation: pulse 1.5s infinite;
  }
  @keyframes pulse {
    0%,100% { transform: scale(1); }
    50% { transform: scale(1.3); }
  }

  /* ── FORM STEPS ── */
  .form-step { display: none; }
  .form-step.active { display: block; animation: fadeSlide .3s ease; }
  @keyframes fadeSlide {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 640px) {
    header { padding: 1rem 1.5rem; }
    .card { padding: 2rem 1.5rem; }
    .grid-2, .grid-3 { grid-template-columns: 1fr; }
    .full { grid-column: 1; }
    .steps { gap: .2rem; }
    .step-label { display: none; }
  }
</style>
</head>
<body>

<!-- Live ticker -->
<div class="live-bar">
  🔴 LIVE &nbsp;|&nbsp; <strong id="live-count">1,247</strong> profiles registered today &nbsp;•&nbsp;
  <strong id="match-count">89</strong> matches made in the last hour
</div>

<!-- Header -->
<header>
  <div class="logo">Vivah<span>✿</span></div>
  <div class="nav-tagline">Sacred Unions, Modern Connections</div>
  <div class="bell-wrap" onclick="showMatchNotification()" title="View matches">
    🔔
    <div class="bell-dot" id="bell-dot"></div>
  </div>
</header>

<!-- Hero -->
<div class="hero">
  <div class="hero-badge">✦ Trusted by 50,000+ families ✦</div>
  <h1>Find Your <em>Soulmate</em><br>The Right Way</h1>
  <p>Share your biodata and partner expectations. We'll notify you the moment your perfect match arrives.</p>
</div>

<!-- Steps -->
<div class="steps">
  <div class="step active" id="s1"><div class="step-num">1</div><div class="step-label">Personal</div></div>
  <div class="step" id="s2"><div class="step-num">2</div><div class="step-label">Family</div></div>
  <div class="step" id="s3"><div class="step-num">3</div><div class="step-label">Lifestyle</div></div>
  <div class="step" id="s4"><div class="step-num">4</div><div class="step-label">Expectations</div></div>
  <div class="step" id="s5"><div class="step-num">5</div><div class="step-label">Notify</div></div>
</div>

<!-- Match notification panel -->
<div class="card-wrap">
  <div class="match-panel" id="matchPanel">
    <div class="match-panel-title">⭐ Potential Matches for You</div>
    <div class="match-card">
      <div class="match-avatar">👩</div>
      <div class="match-info">
        <div class="match-name">Priya S. — Chennai</div>
        <div class="match-detail">26 yrs • Software Engineer • Iyer • 5'4"</div>
      </div>
      <div class="match-pct">94%</div>
    </div>
    <div class="match-card">
      <div class="match-avatar">👩</div>
      <div class="match-info">
        <div class="match-name">Kavitha R. — Coimbatore</div>
        <div class="match-detail">25 yrs • Doctor • Pillai • 5'5"</div>
      </div>
      <div class="match-pct">87%</div>
    </div>
    <div class="match-card">
      <div class="match-avatar">👩</div>
      <div class="match-info">
        <div class="match-name">Divya M. — Madurai</div>
        <div class="match-detail">27 yrs • CA • Mudaliar • 5'3"</div>
      </div>
      <div class="match-pct">81%</div>
    </div>
  </div>

  <!-- Main form card -->
  <div class="card">
    <div class="progress-bar-wrap">
      <div class="progress-bar" id="progressBar" style="width:20%"></div>
    </div>

    <!-- STEP 1: Personal -->
    <div class="form-step active" id="step1">
      <div class="section-title">Personal Biodata</div>
      <div class="section-sub">Your basic information for your profile</div>

      <!-- Photo Upload -->
      <div class="field" style="margin-bottom:1.5rem">
        <label>Profile Photo</label>
        <div class="photo-upload" onclick="document.getElementById('photoInput').click()">
          <img id="photo-preview" src="" alt="preview">
          <div class="photo-icon" id="photo-icon">📷</div>
          <div class="photo-text"><strong>Click to upload</strong> or drag & drop<br>JPG, PNG up to 5MB</div>
        </div>
        <input type="file" id="photoInput" accept="image/*" style="display:none" onchange="previewPhoto(this)">
      </div>

      <div class="grid-2">
        <div class="field">
          <label>First Name *</label>
          <input type="text" id="fname" placeholder="e.g. Arjun" required>
        </div>
        <div class="field">
          <label>Last Name *</label>
          <input type="text" id="lname" placeholder="e.g. Krishnamurthy">
        </div>
        <div class="field">
          <label>Date of Birth *</label>
          <input type="date" id="dob">
        </div>
        <div class="field">
          <label>Time of Birth</label>
          <input type="time" id="tob">
        </div>
        <div class="field">
          <label>Place of Birth</label>
          <input type="text" id="pob" placeholder="e.g. Trichy">
        </div>
        <div class="field">
          <label>Height *</label>
          <select id="height">
            <option value="">Select height</option>
            <option>4'10"</option><option>4'11"</option>
            <option>5'0"</option><option>5'1"</option><option>5'2"</option>
            <option>5'3"</option><option>5'4"</option><option>5'5"</option>
            <option>5'6"</option><option>5'7"</option><option>5'8"</option>
            <option>5'9"</option><option>5'10"</option><option>5'11"</option>
            <option>6'0"</option><option>6'1"</option><option>6'2"+</option>
          </select>
        </div>
      </div>

      <div class="divider"></div>

      <div class="grid-2">
        <div class="field">
          <label>Gender *</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="gender" id="gm" value="Male"><label for="gm">♂ Male</label></div>
            <div class="chip"><input type="radio" name="gender" id="gf" value="Female"><label for="gf">♀ Female</label></div>
          </div>
        </div>
        <div class="field">
          <label>Marital Status *</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="mstatus" id="ms1" value="Never Married"><label for="ms1">Never Married</label></div>
            <div class="chip"><input type="radio" name="mstatus" id="ms2" value="Divorced"><label for="ms2">Divorced</label></div>
            <div class="chip"><input type="radio" name="mstatus" id="ms3" value="Widowed"><label for="ms3">Widowed</label></div>
          </div>
        </div>
      </div>

      <div class="divider"></div>

      <div class="grid-2">
        <div class="field">
          <label>Religion *</label>
          <select id="religion">
            <option value="">Select religion</option>
            <option>Hindu</option><option>Muslim</option><option>Christian</option>
            <option>Sikh</option><option>Jain</option><option>Buddhist</option><option>Other</option>
          </select>
        </div>
        <div class="field">
          <label>Caste / Community</label>
          <input type="text" id="caste" placeholder="e.g. Iyer, Pillai, Nadar">
        </div>
        <div class="field">
          <label>Sub-Caste / Gotra</label>
          <input type="text" id="gotra" placeholder="Optional">
        </div>
        <div class="field">
          <label>Star (Nakshatra)</label>
          <select id="star">
            <option value="">Select star</option>
            <option>Ashwini</option><option>Bharani</option><option>Krittika</option>
            <option>Rohini</option><option>Mrigashira</option><option>Ardra</option>
            <option>Punarvasu</option><option>Pushya</option><option>Ashlesha</option>
            <option>Magha</option><option>Purva Phalguni</option><option>Uttara Phalguni</option>
            <option>Hasta</option><option>Chitra</option><option>Swati</option>
            <option>Vishakha</option><option>Anuradha</option><option>Jyeshtha</option>
            <option>Mula</option><option>Purva Ashadha</option><option>Uttara Ashadha</option>
            <option>Shravana</option><option>Dhanishtha</option><option>Shatabhisha</option>
            <option>Purva Bhadrapada</option><option>Uttara Bhadrapada</option><option>Revati</option>
          </select>
        </div>
      </div>

      <div class="divider"></div>

      <div class="grid-2">
        <div class="field">
          <label>Mother Tongue</label>
          <select id="lang">
            <option value="">Select language</option>
            <option>Tamil</option><option>Telugu</option><option>Kannada</option>
            <option>Malayalam</option><option>Hindi</option><option>Marathi</option>
            <option>Bengali</option><option>Gujarati</option><option>Punjabi</option><option>Other</option>
          </select>
        </div>
        <div class="field">
          <label>Current City</label>
          <input type="text" id="city" placeholder="e.g. Tiruchirappalli">
        </div>
        <div class="field full">
          <label>About Yourself</label>
          <textarea id="about" placeholder="Write a short, warm introduction about yourself..."></textarea>
        </div>
      </div>

      <div class="btn-row">
        <div></div>
        <button class="btn btn-primary" onclick="nextStep(1)">Continue →</button>
      </div>
    </div>

    <!-- STEP 2: Family -->
    <div class="form-step" id="step2">
      <div class="section-title">Family Background</div>
      <div class="section-sub">Tell us about your family</div>

      <div class="grid-2">
        <div class="field">
          <label>Father's Name</label>
          <input type="text" id="fathername" placeholder="Father's full name">
        </div>
        <div class="field">
          <label>Father's Occupation</label>
          <select id="fatheroccup">
            <option value="">Select</option>
            <option>Business</option><option>Government Service</option>
            <option>Private Service</option><option>Retired</option><option>Deceased</option>
          </select>
        </div>
        <div class="field">
          <label>Mother's Name</label>
          <input type="text" id="mothername" placeholder="Mother's full name">
        </div>
        <div class="field">
          <label>Mother's Occupation</label>
          <select id="motheroccup">
            <option value="">Select</option>
            <option>Homemaker</option><option>Business</option>
            <option>Government Service</option><option>Private Service</option><option>Deceased</option>
          </select>
        </div>
        <div class="field">
          <label>No. of Brothers</label>
          <select id="brothers">
            <option value="0">0</option><option value="1">1</option>
            <option value="2">2</option><option value="3">3+</option>
          </select>
        </div>
        <div class="field">
          <label>No. of Sisters</label>
          <select id="sisters">
            <option value="0">0</option><option value="1">1</option>
            <option value="2">2</option><option value="3">3+</option>
          </select>
        </div>
        <div class="field">
          <label>Family Type</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="ftype" id="ft1" value="Nuclear"><label for="ft1">Nuclear</label></div>
            <div class="chip"><input type="radio" name="ftype" id="ft2" value="Joint"><label for="ft2">Joint</label></div>
          </div>
        </div>
        <div class="field">
          <label>Family Status</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="fstatus" id="fs1" value="Middle Class"><label for="fs1">Middle Class</label></div>
            <div class="chip"><input type="radio" name="fstatus" id="fs2" value="Upper Middle"><label for="fs2">Upper Middle</label></div>
            <div class="chip"><input type="radio" name="fstatus" id="fs3" value="Affluent"><label for="fs3">Affluent</label></div>
          </div>
        </div>
        <div class="field full">
          <label>Native Place / Hometown</label>
          <input type="text" id="native" placeholder="e.g. Thanjavur, Tamil Nadu">
        </div>
      </div>

      <div class="divider"></div>

      <div class="field">
        <div class="toggle-row">
          <div>
            <div class="toggle-label">Horoscope Match Required?</div>
            <div class="toggle-sub">Do you require horoscope (jathagam) compatibility?</div>
          </div>
          <label class="toggle">
            <input type="checkbox" id="horoToggle">
            <span class="slider-t"></span>
          </label>
        </div>
      </div>

      <div class="btn-row">
        <button class="btn btn-ghost" onclick="prevStep(2)">← Back</button>
        <button class="btn btn-primary" onclick="nextStep(2)">Continue →</button>
      </div>
    </div>

    <!-- STEP 3: Education & Lifestyle -->
    <div class="form-step" id="step3">
      <div class="section-title">Education & Lifestyle</div>
      <div class="section-sub">Your professional and personal details</div>

      <div class="grid-2">
        <div class="field">
          <label>Highest Education *</label>
          <select id="edu">
            <option value="">Select</option>
            <option>High School</option><option>Diploma</option>
            <option>B.E / B.Tech</option><option>B.Sc</option><option>B.Com</option><option>B.A</option>
            <option>M.E / M.Tech</option><option>M.Sc</option><option>MBA</option><option>MCA</option>
            <option>M.A / M.Com</option><option>MBBS / MD</option><option>CA / CMA</option>
            <option>LLB / LLM</option><option>Ph.D</option>
          </select>
        </div>
        <div class="field">
          <label>Field of Study</label>
          <input type="text" id="field" placeholder="e.g. Computer Science">
        </div>
        <div class="field">
          <label>Employed In</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="emptype" id="e1" value="Private"><label for="e1">Private</label></div>
            <div class="chip"><input type="radio" name="emptype" id="e2" value="Government"><label for="e2">Government</label></div>
            <div class="chip"><input type="radio" name="emptype" id="e3" value="Business"><label for="e3">Business</label></div>
            <div class="chip"><input type="radio" name="emptype" id="e4" value="Not Working"><label for="e4">Not Working</label></div>
          </div>
        </div>
        <div class="field">
          <label>Occupation</label>
          <input type="text" id="occupation" placeholder="e.g. Software Engineer">
        </div>
        <div class="field">
          <label>Company / Organisation</label>
          <input type="text" id="company" placeholder="e.g. TCS, BHEL">
        </div>
        <div class="field">
          <label>Annual Income (₹)</label>
          <select id="income">
            <option value="">Prefer not to say</option>
            <option>Below ₹2 LPA</option><option>₹2 – 5 LPA</option>
            <option>₹5 – 10 LPA</option><option>₹10 – 20 LPA</option>
            <option>₹20 – 50 LPA</option><option>Above ₹50 LPA</option>
          </select>
        </div>
      </div>

      <div class="divider"></div>
      <div class="section-title" style="font-size:1.2rem;margin-bottom:.3rem">Lifestyle</div>

      <div class="grid-2" style="margin-top:1rem">
        <div class="field">
          <label>Diet</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="diet" id="d1" value="Vegetarian"><label for="d1">🥗 Vegetarian</label></div>
            <div class="chip"><input type="radio" name="diet" id="d2" value="Non-Veg"><label for="d2">🍗 Non-Veg</label></div>
            <div class="chip"><input type="radio" name="diet" id="d3" value="Eggetarian"><label for="d3">🥚 Eggetarian</label></div>
          </div>
        </div>
        <div class="field">
          <label>Smoking</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="smoke" id="sm1" value="No"><label for="sm1">No</label></div>
            <div class="chip"><input type="radio" name="smoke" id="sm2" value="Occasionally"><label for="sm2">Occasionally</label></div>
            <div class="chip"><input type="radio" name="smoke" id="sm3" value="Yes"><label for="sm3">Yes</label></div>
          </div>
        </div>
        <div class="field">
          <label>Drinking</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="drink" id="dr1" value="No"><label for="dr1">No</label></div>
            <div class="chip"><input type="radio" name="drink" id="dr2" value="Occasionally"><label for="dr2">Occasionally</label></div>
            <div class="chip"><input type="radio" name="drink" id="dr3" value="Yes"><label for="dr3">Yes</label></div>
          </div>
        </div>
        <div class="field">
          <label>Physical Status</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="physical" id="ph1" value="Normal"><label for="ph1">Normal</label></div>
            <div class="chip"><input type="radio" name="physical" id="ph2" value="Differently Abled"><label for="ph2">Differently Abled</label></div>
          </div>
        </div>
        <div class="field full">
          <label>Hobbies & Interests</label>
          <input type="text" id="hobbies" placeholder="e.g. Classical music, Reading, Cooking, Yoga">
        </div>
      </div>

      <div class="btn-row">
        <button class="btn btn-ghost" onclick="prevStep(3)">← Back</button>
        <button class="btn btn-primary" onclick="nextStep(3)">Continue →</button>
      </div>
    </div>

    <!-- STEP 4: Partner Expectations -->
    <div class="form-step" id="step4">
      <div class="section-title">Partner Expectations</div>
      <div class="section-sub">Tell us what you're looking for in your life partner</div>

      <div class="grid-2">
        <div class="field">
          <label>Partner Age Range</label>
          <div style="display:flex;gap:.8rem;align-items:center">
            <input type="number" id="ageMin" placeholder="Min" min="18" max="60" style="width:80px">
            <span style="color:var(--muted)">to</span>
            <input type="number" id="ageMax" placeholder="Max" min="18" max="60" style="width:80px">
            <span style="font-size:.82rem;color:var(--muted)">years</span>
          </div>
        </div>
        <div class="field">
          <label>Partner Height Range</label>
          <div style="display:flex;gap:.8rem;align-items:center">
            <select id="htMin" style="flex:1">
              <option value="">Min</option>
              <option>4'10"</option><option>5'0"</option><option>5'2"</option>
              <option>5'4"</option><option>5'6"</option><option>5'8"</option><option>6'0"</option>
            </select>
            <span style="color:var(--muted)">–</span>
            <select id="htMax" style="flex:1">
              <option value="">Max</option>
              <option>5'0"</option><option>5'2"</option><option>5'4"</option>
              <option>5'6"</option><option>5'8"</option><option>6'0"</option><option>6'2"+</option>
            </select>
          </div>
        </div>
        <div class="field">
          <label>Education Preference</label>
          <select id="pEdu">
            <option value="">No preference</option>
            <option>Any Graduate</option><option>Post Graduate</option>
            <option>Professional Degree</option><option>Doctor</option><option>Engineer</option>
          </select>
        </div>
        <div class="field">
          <label>Employment Preference</label>
          <div class="chips">
            <div class="chip"><input type="checkbox" id="pe1"><label for="pe1">Private</label></div>
            <div class="chip"><input type="checkbox" id="pe2"><label for="pe2">Government</label></div>
            <div class="chip"><input type="checkbox" id="pe3"><label for="pe3">Business</label></div>
            <div class="chip"><input type="checkbox" id="pe4"><label for="pe4">Any</label></div>
          </div>
        </div>
        <div class="field">
          <label>Caste Preference</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="pcaste" id="pc1" value="Same Caste"><label for="pc1">Same Caste</label></div>
            <div class="chip"><input type="radio" name="pcaste" id="pc2" value="Same Religion"><label for="pc2">Same Religion</label></div>
            <div class="chip"><input type="radio" name="pcaste" id="pc3" value="Open to All"><label for="pc3">Open to All</label></div>
          </div>
        </div>
        <div class="field">
          <label>Marital Status Preference</label>
          <div class="chips">
            <div class="chip"><input type="checkbox" id="ms1p"><label for="ms1p">Never Married</label></div>
            <div class="chip"><input type="checkbox" id="ms2p"><label for="ms2p">Divorced</label></div>
            <div class="chip"><input type="checkbox" id="ms3p"><label for="ms3p">Widowed</label></div>
          </div>
        </div>
        <div class="field">
          <label>Diet Preference</label>
          <div class="chips">
            <div class="chip"><input type="radio" name="pdiet" id="pd1" value="Vegetarian Only"><label for="pd1">Veg Only</label></div>
            <div class="chip"><input type="radio" name="pdiet" id="pd2" value="No Preference"><label for="pd2">No Preference</label></div>
          </div>
        </div>
        <div class="field">
          <label>Location Preference</label>
          <input type="text" id="ploc" placeholder="e.g. Tamil Nadu, Any South India">
        </div>
        <div class="field full">
          <label>Annual Income Expectation</label>
          <div class="range-wrap">
            <span style="font-size:.8rem;color:var(--muted)">₹ 0</span>
            <input type="range" id="incomeRange" min="0" max="100" value="20"
              oninput="updateRange(this,'incomeVal')" style="--val:20%">
            <span class="range-val" id="incomeVal">₹5 LPA</span>
          </div>
        </div>
        <div class="field full">
          <label>Describe Your Ideal Partner</label>
          <textarea id="idealPartner" placeholder="Describe the qualities, values, and characteristics you're looking for..."></textarea>
        </div>
      </div>

      <div class="btn-row">
        <button class="btn btn-ghost" onclick="prevStep(4)">← Back</button>
        <button class="btn btn-primary" onclick="nextStep(4)">Continue →</button>
      </div>
    </div>

    <!-- STEP 5: Contact & Notifications -->
    <div class="form-step" id="step5">
      <div class="section-title">Contact & Notifications</div>
      <div class="section-sub">How should we alert you when your match arrives?</div>

      <div class="grid-2">
        <div class="field">
          <label>Mobile Number *</label>
          <input type="tel" id="mobile" placeholder="+91 98765 43210">
        </div>
        <div class="field">
          <label>Email Address *</label>
          <input type="email" id="email" placeholder="you@example.com">
        </div>
        <div class="field">
          <label>WhatsApp Number</label>
          <input type="tel" id="whatsapp" placeholder="Same as mobile or different">
        </div>
        <div class="field">
          <label>Best Time to Contact</label>
          <select id="contactTime">
            <option>Morning (9 AM – 12 PM)</option>
            <option>Afternoon (12 PM – 4 PM)</option>
            <option>Evening (4 PM – 8 PM)</option>
            <option>Anytime</option>
          </select>
        </div>
      </div>

      <div class="divider"></div>

      <div class="section-title" style="font-size:1.2rem;margin-bottom:1rem">Notification Preferences</div>

      <div style="display:flex;flex-direction:column;gap:.8rem;margin-bottom:1.5rem">
        <div class="toggle-row">
          <div>
            <div class="toggle-label">📱 SMS Alerts</div>
            <div class="toggle-sub">Instant SMS when a new match is found</div>
          </div>
          <label class="toggle"><input type="checkbox" id="smsToggle" checked><span class="slider-t"></span></label>
        </div>
        <div class="toggle-row">
          <div>
            <div class="toggle-label">📧 Email Notifications</div>
            <div class="toggle-sub">Daily digest of new profiles matching your criteria</div>
          </div>
          <label class="toggle"><input type="checkbox" id="emailToggle" checked><span class="slider-t"></span></label>
        </div>
        <div class="toggle-row">
          <div>
            <div class="toggle-label">💬 WhatsApp Updates</div>
            <div class="toggle-sub">Real-time WhatsApp messages for top matches</div>
          </div>
          <label class="toggle"><input type="checkbox" id="waToggle" checked><span class="slider-t"></span></label>
        </div>
        <div class="toggle-row">
          <div>
            <div class="toggle-label">🔔 Push Notifications</div>
            <div class="toggle-sub">Browser push alerts for instant match updates</div>
          </div>
          <label class="toggle"><input type="checkbox" id="pushToggle"><span class="slider-t"></span></label>
        </div>
      </div>

      <div class="field">
        <label>Profile Visibility</label>
        <div class="chips">
          <div class="chip"><input type="radio" name="visibility" id="v1" value="All Members"><label for="v1">🌐 All Members</label></div>
          <div class="chip"><input type="radio" name="visibility" id="v2" value="Verified Only" checked><label for="v2">✅ Verified Only</label></div>
          <div class="chip"><input type="radio" name="visibility" id="v3" value="Hidden"><label for="v3">🔒 Hidden</label></div>
        </div>
      </div>

      <div style="background:linear-gradient(135deg,#fef9f0,#fdf0dd);border:1px solid var(--gold);border-radius:.8rem;padding:1rem 1.2rem;margin-top:1.5rem;font-size:.85rem;color:var(--muted);line-height:1.6">
        ✦ By submitting, you agree to our Privacy Policy. Your contact details are never shared without your consent. All profiles are manually verified within 24 hours.
      </div>

      <div class="btn-row">
        <button class="btn btn-ghost" onclick="prevStep(5)">← Back</button>
        <button class="btn btn-success" onclick="submitForm()">✓ Submit Biodata</button>
      </div>
    </div>

    <!-- SUCCESS -->
    <div class="success-screen" id="successScreen">
      <div class="success-icon">🌸</div>
      <h2>Your Profile is Live!</h2>
      <p>Thank you for registering with Vivah. Our team will verify your profile within 24 hours. You'll receive a notification the moment a compatible match is found.</p>
      <div class="id-badge" id="profileId">VIVAH-000000</div>
      <br>
      <button class="btn btn-primary" onclick="startNew()">Register Another Profile</button>
    </div>

  </div><!-- /card -->
</div><!-- /card-wrap -->

<!-- Toast stack -->
<div id="toast-stack"></div>

<script>
  // ── STATE ──
  let currentStep = 1;
  const totalSteps = 5;

  // ── PROGRESS ──
  function setProgress(step) {
    const pct = (step / totalSteps) * 100;
    document.getElementById('progressBar').style.width = pct + '%';
  }

  // ── STEP NAV ──
  function nextStep(from) {
    if (from === 1 && !document.getElementById('fname').value.trim()) {
      toast('⚠️', 'Please enter your first name', 'info'); return;
    }
    if (from === 5) { submitForm(); return; }
    goTo(from + 1);
  }

  function prevStep(from) { goTo(from - 1); }

  function goTo(n) {
    document.getElementById('step' + currentStep).classList.remove('active');
    document.getElementById('s' + currentStep).classList.remove('active');
    document.getElementById('s' + currentStep).classList.add('done');
    currentStep = n;
    document.getElementById('step' + currentStep).classList.add('active');
    document.getElementById('s' + currentStep).classList.remove('done');
    document.getElementById('s' + currentStep).classList.add('active');
    setProgress(n);
    window.scrollTo({ top: 0, behavior: 'smooth' });

    // Simulated real-time match check on step 4
    if (n === 4) {
      setTimeout(() => {
        toast('⭐', 'We found 3 early matches! Fill partner expectations to refine.', 'match');
      }, 1200);
    }
  }

  // ── PHOTO PREVIEW ──
  function previewPhoto(input) {
    if (input.files && input.files[0]) {
      const reader = new FileReader();
      reader.onload = e => {
        const prev = document.getElementById('photo-preview');
        prev.src = e.target.result;
        prev.style.display = 'block';
        document.getElementById('photo-icon').style.display = 'none';
      };
      reader.readAsDataURL(input.files[0]);
    }
  }

  // ── RANGE SLIDER ──
  const incomeLabels = [
    '₹0','₹1 LPA','₹2 LPA','₹3 LPA','₹4 LPA','₹5 LPA',
    '₹7 LPA','₹10 LPA','₹15 LPA','₹20 LPA','₹30 LPA',
    '₹50 LPA+','₹75 LPA+','₹1 Cr+'
  ];

  function updateRange(el, valId) {
    const pct = (el.value / el.max) * 100;
    el.style.setProperty('--val', pct + '%');
    const idx = Math.round((el.value / el.max) * (incomeLabels.length - 1));
    document.getElementById(valId).textContent = incomeLabels[idx];
  }

  // ── TOAST ──
  function toast(icon, msg, type = '') {
    const stack = document.getElementById('toast-stack');
    const el = document.createElement('div');
    el.className = 'toast ' + type;
    el.innerHTML = `<span class="toast-icon">${icon}</span><span class="toast-msg">${msg}</span>`;
    stack.appendChild(el);
    setTimeout(() => {
      el.style.animation = 'slideOut .3s ease forwards';
      setTimeout(() => el.remove(), 300);
    }, 4000);
  }

  // ── MATCH NOTIFICATION PANEL ──
  function showMatchNotification() {
    const panel = document.getElementById('matchPanel');
    panel.style.display = panel.style.display === 'block' ? 'none' : 'block';
    document.getElementById('bell-dot').style.display = 'none';
  }

  // ── SUBMIT ──
  function submitForm() {
    const mobile = document.getElementById('mobile').value.trim();
    const email = document.getElementById('email').value.trim();
    if (!mobile || !email) {
      toast('⚠️', 'Please enter your mobile and email.', 'info'); return;
    }

    // Hide form, show success
    for (let i = 1; i <= 5; i++) {
      const s = document.getElementById('step' + i);
      if (s) s.classList.remove('active');
    }
    document.getElementById('successScreen').style.display = 'block';
    setProgress(5);

    // Generate profile ID
    const pid = 'VIVAH-' + Math.floor(100000 + Math.random() * 900000);
    document.getElementById('profileId').textContent = pid;

    // Fire notifications
    setTimeout(() => toast('📱', 'SMS sent to ' + (mobile || 'your number'), 'success'), 500);
    setTimeout(() => toast('📧', 'Confirmation email dispatched!', 'success'), 1200);
    setTimeout(() => toast('💬', 'WhatsApp alert activated', 'success'), 2000);
    setTimeout(() => toast('🌸', 'Welcome to Vivah! Finding your match...', 'match'), 3000);

    // Simulated match notification after delay
    setTimeout(() => {
      toast('⭐', 'Exciting! Your profile matched with 12 profiles!', 'match');
      document.getElementById('bell-dot').style.display = 'block';
    }, 5000);
  }

  // ── RESET ──
  function startNew() {
    document.getElementById('successScreen').style.display = 'none';
    document.getElementById('fname').value = '';
    goTo(1);
    for (let i = 1; i <= 5; i++) {
      const step = document.getElementById('s' + i);
      step.classList.remove('active', 'done');
    }
    document.getElementById('s1').classList.add('active');
    document.getElementById('step1').classList.add('active');
  }

  // ── REAL-TIME LIVE COUNTERS ──
  function animateCounters() {
    const lc = document.getElementById('live-count');
    const mc = document.getElementById('match-count');
    setInterval(() => {
      const cur = parseInt(lc.textContent.replace(',', ''));
      if (Math.random() > 0.6) {
        lc.textContent = (cur + Math.floor(Math.random() * 3 + 1)).toLocaleString();
      }
    }, 4000);
    setInterval(() => {
      const cur = parseInt(mc.textContent);
      mc.textContent = cur + (Math.random() > 0.5 ? 1 : 0);
    }, 7000);
  }

  // ── SIMULATED REAL-TIME TOASTS ──
  const liveEvents = [
    { icon: '🎉', msg: 'Meena & Rajan just matched from Trichy!', type: 'match' },
    { icon: '👤', msg: 'New profile: Suresh, 29, Software Eng, Chennai', type: 'info' },
    { icon: '💌', msg: 'Ananya received 5 interest requests today', type: 'success' },
    { icon: '⭐', msg: 'Vijay & Priya: 96% compatibility found!', type: 'match' },
    { icon: '✅', msg: 'Karthik\'s profile verified successfully', type: 'success' },
  ];
  let eventIndex = 0;

  function showLiveEvent() {
    const e = liveEvents[eventIndex % liveEvents.length];
    toast(e.icon, e.msg, e.type);
    eventIndex++;
  }

  // Init
  animateCounters();
  setTimeout(() => showLiveEvent(), 3000);
  setInterval(() => showLiveEvent(), 12000);
  setProgress(1);
</script>
</body>
</html>
