<!doctype html>
<html lang="mn">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Урилга Бүтээгч — Цахим урилгын студи</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Cormorant Garamond & Montserrat -->
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Montserrat:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --p-bg: radial-gradient(circle at top center, #1c2541 0%, #0b0f1d 100%);
      --p-card: rgba(20, 26, 46, 0.9);
      --p-ink: #f4efe6;
      --p-gold: #d4af37;
      --p-gold-light: #f3e5ab;
      --p-accent: #6e1a28;
      --p-accent-2: #173e31;
      --p-border: rgba(212, 175, 55, 0.35);
    }

    * { box-sizing: border-box; }

    body {
      font-family: 'Montserrat', sans-serif;
      background: radial-gradient(circle at top center, #141c33 0%, #090d1a 100%);
      color: #f8fafc;
      min-height: 100vh;
      margin: 0;
    }

    .font-serif-inv {
      font-family: 'Cormorant Garamond', Georgia, serif;
    }

    /* Урьдчилан харах тайз */
    .preview-stage {
      background: var(--p-bg);
      color: var(--p-ink);
      font-family: 'Cormorant Garamond', Georgia, serif;
      position: relative;
      overflow-x: hidden;
      overflow-y: auto;
    }

    .inv-card {
      background: var(--p-card);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid var(--p-border);
      border-radius: 16px;
      padding: 10px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), inset 0 0 20px rgba(212, 175, 55, 0.08);
    }

    .inv-frame {
      border: 1px solid rgba(212, 175, 55, 0.25);
      border-radius: 10px;
      padding: 28px 16px;
    }

    .inv-org {
      font-family: 'Montserrat', sans-serif;
      font-size: 11px;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: var(--p-gold-light);
      opacity: 0.92;
    }

    .inv-title {
      font-size: 32px;
      line-height: 1.15;
      font-weight: 700;
      background: linear-gradient(135deg, #f3e5ab 0%, #d4af37 50%, #aa8220 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .inv-h2 {
      font-size: 21px;
      color: var(--p-gold-light);
      margin: 26px 0 12px;
      font-weight: 600;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }
    .inv-h2::before, .inv-h2::after {
      content: "";
      height: 1px;
      flex: 1;
      background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.5), transparent);
    }

    /* Дугтуй */
    .inv-env {
      display: block;
      width: 100%;
      max-width: 250px;
      height: 155px;
      margin: 22px auto;
      position: relative;
      border: 1px solid var(--p-gold);
      border-radius: 10px;
      background: linear-gradient(145deg, #f7f1e3 0%, #e6dcc8 100%);
      color: #141a2e;
      cursor: pointer;
      box-shadow: 0 12px 30px rgba(0,0,0,0.45);
      overflow: hidden;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .inv-env:hover {
      transform: translateY(-3px);
      box-shadow: 0 16px 36px rgba(212, 175, 55, 0.25);
    }
    .inv-env::before {
      content: "";
      position: absolute;
      inset: 0 0 42%;
      background: linear-gradient(180deg, #dcd0b8 0%, #c7b89c 100%);
      clip-path: polygon(0 0, 100% 0, 50% 100%);
      border-bottom: 1px solid rgba(0,0,0,0.1);
    }
    .inv-env::after {
      content: "✉";
      position: absolute;
      top: 48%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--p-accent);
      color: var(--p-gold-light);
      display: grid;
      place-items: center;
      font-size: 18px;
      border: 2px solid var(--p-gold);
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }
    .inv-env span {
      position: absolute;
      left: 0;
      right: 0;
      bottom: 14px;
      font-family: 'Montserrat', sans-serif;
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 1px;
      text-transform: uppercase;
      color: #2c2416;
    }

    /* Календарь: Зөвхөн сонгосон өдрийг тодруулна */
    .inv-cal {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 4px;
      font-family: 'Montserrat', sans-serif;
    }
    .inv-cal b {
      font-size: 10px;
      color: var(--p-gold-light);
      padding-bottom: 4px;
      font-weight: 500;
    }
    .inv-cal i {
      font-style: normal;
      font-size: 11px;
      padding: 6px 0;
      border-radius: 6px;
      background: rgba(255, 255, 255, 0.05);
      color: rgba(244, 239, 230, 0.65);
    }
    .inv-cal i.blank { background: none; }
    .inv-cal i.day {
      background: var(--p-accent);
      color: #fff;
      font-weight: 700;
      box-shadow: 0 0 12px rgba(212, 175, 55, 0.6);
      border: 1.5px solid var(--p-gold-light);
      transform: scale(1.06);
    }

    /* Тоолуур */
    .inv-count {
      display: flex;
      justify-content: center;
      gap: 6px;
    }
    .inv-count span {
      flex: 1;
      border-radius: 10px;
      padding: 10px 4px;
      background: linear-gradient(180deg, var(--p-accent), rgba(0, 0, 0, 0.45));
      border-top: 3px solid var(--p-gold);
      font-family: 'Montserrat', sans-serif;
      font-size: 9px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }
    .inv-count span:nth-child(even) {
      background: linear-gradient(180deg, var(--p-accent-2), rgba(0, 0, 0, 0.45));
    }
    .inv-count b {
      display: block;
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-size: 26px;
      font-weight: 700;
      line-height: 1.1;
      color: var(--p-gold-light);
    }

    .inv-btn {
      font: 500 12px 'Montserrat', sans-serif;
      background: rgba(212, 175, 55, 0.12);
      color: var(--p-gold-light);
      border: 1px solid var(--p-gold);
      border-radius: 30px;
      padding: 9px 20px;
      text-decoration: none;
      display: inline-block;
      transition: all 0.25s ease;
      cursor: pointer;
    }
    .inv-btn:hover {
      background: var(--p-gold);
      color: #0b0f1d;
    }
    .inv-btn-primary {
      background: var(--p-accent);
      color: #fff;
      border-color: var(--p-gold);
    }

    /* Цас */
    .snow-flake {
      position: absolute;
      top: -20px;
      color: #fff;
      opacity: 0.55;
      pointer-events: none;
      animation: fall linear infinite;
      z-index: 5;
    }
    @keyframes fall {
      to { transform: translateY(1050px) rotate(360deg); }
    }

    /* Scrollbar */
    .custom-scroll::-webkit-scrollbar { width: 6px; }
    .custom-scroll::-webkit-scrollbar-track { background: #0f172a; }
    .custom-scroll::-webkit-scrollbar-thumb { background: #334155; border-radius: 4px; }
    .custom-scroll::-webkit-scrollbar-thumb:hover { background: #475569; }
  </style>
</head>
<body class="flex flex-col min-h-screen">

  <!-- Toast мэдэгдэл -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 hidden transform translate-y-2 opacity-0 transition-all duration-300 bg-slate-900 border border-amber-400/50 text-amber-100 px-4 py-3 rounded-xl shadow-2xl text-xs font-medium flex items-center gap-2">
    <span class="text-amber-400">✦</span>
    <span id="toastText"></span>
  </div>

  <!-- ==================== 1. НЭВТРЭХ / БҮРТГҮҮЛЭХ (AUTH VIEW) ==================== -->
  <div id="authView" class="flex-1 flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-slate-900/90 backdrop-blur-xl border border-amber-400/30 rounded-2xl p-6 sm:p-8 shadow-2xl shadow-black/60">
      <div class="text-center mb-6">
        <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-amber-300 via-amber-500 to-yellow-600 flex items-center justify-center text-slate-950 font-bold text-2xl mx-auto shadow-lg shadow-amber-500/20 mb-3">
          ✦
        </div>
        <h1 class="font-serif-inv text-3xl font-bold text-amber-200 tracking-wide">Урилга Бүтээгч</h1>
        <p class="text-xs text-slate-400 mt-1">Цахим урилгаа хялбархан бүтээж, хадгалж, татаж аваарай</p>
      </div>

      <!-- Табууд -->
      <div class="grid grid-cols-2 bg-slate-800/80 p-1 rounded-xl border border-slate-700 mb-5">
        <button id="tabLogin" type="button" class="py-2 rounded-lg text-xs font-semibold bg-amber-500 text-slate-950 transition cursor-pointer">
          Нэвтрэх
        </button>
        <button id="tabRegister" type="button" class="py-2 rounded-lg text-xs font-semibold text-slate-300 hover:text-white transition cursor-pointer">
          Бүртгүүлэх
        </button>
      </div>

      <!-- Алдаа / Амжилтын мэдэгдэл -->
      <div id="authAlert" class="hidden mb-4 px-3.5 py-2.5 rounded-xl text-xs font-medium border"></div>

      <!-- НЭВТРЭХ ФОРМ -->
      <form id="loginForm" class="space-y-4">
        <div>
          <label class="block text-xs text-slate-300 mb-1.5">Имэйл хаяг</label>
          <input id="loginEmail" type="email" required placeholder="example@mail.mn" class="w-full bg-slate-800/80 border border-slate-700 focus:border-amber-400 rounded-xl px-4 py-2.5 text-sm text-white outline-none transition">
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1.5">Нууц үг</label>
          <input id="loginPassword" type="password" required placeholder="••••••••" class="w-full bg-slate-800/80 border border-slate-700 focus:border-amber-400 rounded-xl px-4 py-2.5 text-sm text-white outline-none transition">
        </div>
        <button type="submit" class="w-full bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-semibold text-sm py-2.5 rounded-xl shadow-lg shadow-amber-500/20 transition cursor-pointer">
          Нэвтрэх
        </button>
      </form>

      <!-- БҮРТГҮҮЛЭХ ФОРМ -->
      <form id="registerForm" class="space-y-4 hidden">
        <div>
          <label class="block text-xs text-slate-300 mb-1.5">Таны нэр</label>
          <input id="regName" type="text" required placeholder="Жишээ: Болд" class="w-full bg-slate-800/80 border border-slate-700 focus:border-amber-400 rounded-xl px-4 py-2.5 text-sm text-white outline-none transition">
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1.5">Имэйл хаяг</label>
          <input id="regEmail" type="email" required placeholder="example@mail.mn" class="w-full bg-slate-800/80 border border-slate-700 focus:border-amber-400 rounded-xl px-4 py-2.5 text-sm text-white outline-none transition">
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1.5">Нууц үг</label>
          <input id="regPassword" type="password" required minlength="4" placeholder="Хамгийн багадаа 4 тэмдэгт" class="w-full bg-slate-800/80 border border-slate-700 focus:border-amber-400 rounded-xl px-4 py-2.5 text-sm text-white outline-none transition">
        </div>
        <button type="submit" class="w-full bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-semibold text-sm py-2.5 rounded-xl shadow-lg shadow-amber-500/20 transition cursor-pointer">
          Бүртгэл үүсгэх
        </button>
      </form>

      <!-- Туршилтаар орох -->
      <div class="mt-6 pt-5 border-t border-slate-800 text-center">
        <button id="demoBtn" type="button" class="w-full bg-slate-800 hover:bg-slate-700 text-amber-300 border border-amber-400/30 font-semibold text-xs py-2.5 rounded-xl transition cursor-pointer">
          Туршилтаар орох (Demo)
        </button>
        <p class="text-[11px] text-slate-500 mt-3">Бүх өгөгдөл таны хөтөч дээр (localStorage) хадгалагдана.</p>
      </div>
    </div>
  </div>

  <!-- ==================== 2. ҮНДСЭН ДЭЭД ЦЭС (APP HEADER) ==================== -->
  <header id="appHeader" class="hidden bg-slate-900/95 border-b border-slate-800 px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3 shrink-0 z-30">
    <div id="brandHomeBtn" class="flex items-center gap-3 cursor-pointer">
      <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-amber-600 flex items-center justify-center text-slate-950 font-bold text-lg shadow-lg">
        ✦
      </div>
      <div>
        <h1 class="text-base sm:text-lg font-bold text-white leading-tight">Урилга Бүтээгч</h1>
        <p class="text-[11px] text-slate-400">Цахим урилгын студи</p>
      </div>
    </div>

    <div class="flex flex-wrap items-center gap-2 sm:gap-3">
      <div id="editorHeaderActions" class="hidden flex flex-wrap items-center gap-2">
        <button id="backToDashBtn" type="button" class="bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-xs font-medium px-3 py-2 rounded-xl transition cursor-pointer">
          ← Миний урилгууд
        </button>
        <button id="saveInvBtn" type="button" class="bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-xl shadow-lg shadow-emerald-600/20 transition cursor-pointer">
          Хадгалах
        </button>
        <button id="downloadBtn" type="button" class="bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-semibold text-xs sm:text-sm px-3.5 py-2 rounded-xl shadow-lg shadow-amber-500/20 transition flex items-center gap-1.5 cursor-pointer">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
          Урилга татаж авах (HTML)
        </button>
      </div>

      <div class="flex items-center gap-2 pl-2 border-l border-slate-800">
        <div class="text-right hidden sm:block">
          <div id="headerUserName" class="text-xs font-semibold text-amber-200 leading-tight"></div>
          <div id="headerUserEmail" class="text-[10px] text-slate-400"></div>
        </div>
        <button id="logoutBtn" type="button" class="bg-slate-800 hover:bg-rose-500/20 hover:text-rose-300 hover:border-rose-500/40 text-slate-300 border border-slate-700 text-xs font-medium px-3 py-2 rounded-xl transition cursor-pointer">
          Гарах
        </button>
      </div>
    </div>
  </header>

  <!-- ==================== 3. МИНИЙ УРИЛГУУД (DASHBOARD VIEW) ==================== -->
  <main id="dashboardView" class="hidden flex-1 max-w-6xl w-full mx-auto p-4 sm:p-8">
    <div class="flex flex-wrap items-center justify-between gap-4 mb-8">
      <div>
        <h2 class="font-serif-inv text-3xl sm:text-4xl font-bold text-amber-200">Миний урилгууд</h2>
        <p class="text-xs sm:text-sm text-slate-400 mt-1">Хадгалсан урилгуудаа эндээс засах, хувилах, устгах эсвэл шинээр үүсгэх боломжтой.</p>
      </div>
      <button id="newInvBtn" type="button" class="bg-gradient-to-r from-amber-500 to-yellow-500 hover:from-amber-400 hover:to-yellow-400 text-slate-950 font-semibold text-sm px-5 py-2.5 rounded-xl shadow-lg shadow-amber-500/20 transition cursor-pointer">
        + Шинэ урилга
      </button>
    </div>

    <div id="invGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>

    <div id="emptyDash" class="hidden text-center py-16 px-4 bg-slate-900/50 border border-dashed border-slate-700 rounded-2xl">
      <div class="text-4xl mb-3 opacity-80">✉</div>
      <h3 class="text-lg font-semibold text-white mb-1">Одоогоор хадгалсан урилга алга</h3>
      <p class="text-xs text-slate-400 mb-5">«+ Шинэ урилга» товчийг дарж өөрийн анхны урилгаа бүтээгээрэй.</p>
      <button id="emptyNewBtn" type="button" class="bg-amber-500 hover:bg-amber-400 text-slate-950 font-semibold text-xs px-5 py-2.5 rounded-xl transition cursor-pointer">
        + Шинэ урилга үүсгэх
      </button>
    </div>
  </main>

  <!-- ==================== 4. УРИЛГА ЗАСВАРЛАГЧ + LIVE PREVIEW ==================== -->
  <div id="editorView" class="hidden flex-1 flex flex-col lg:flex-row lg:h-[calc(100vh-64px)] overflow-hidden">

    <!-- ЗҮҮН ТАЛ: Засварлагч -->
    <aside class="w-full lg:w-[440px] xl:w-[470px] bg-slate-900/95 border-b lg:border-b-0 lg:border-r border-slate-800 p-4 sm:p-5 overflow-y-auto custom-scroll space-y-6 shrink-0">

      <!-- 1. Загвар -->
      <section>
        <h2 class="text-xs font-semibold uppercase tracking-wider text-amber-400 mb-3">1. Өнгөний загвар</h2>
        <div class="grid grid-cols-3 gap-2.5" id="themeSelector">
          <button type="button" data-theme="navy" class="theme-btn border-2 border-amber-400 bg-slate-800 rounded-xl p-2 text-center transition cursor-pointer">
            <div class="w-full h-7 rounded-lg mb-1.5 bg-gradient-to-r from-[#1c2541] via-[#0b0f1d] to-[#d4af37] border border-amber-300/40"></div>
            <span class="text-[11px] font-medium text-white block leading-tight">Гүн хөх &amp; Алтлаг</span>
          </button>
          <button type="button" data-theme="burgundy" class="theme-btn border-2 border-slate-700 hover:border-slate-500 bg-slate-800 rounded-xl p-2 text-center transition cursor-pointer">
            <div class="w-full h-7 rounded-lg mb-1.5 bg-gradient-to-r from-[#6e1a28] via-[#2b0910] to-[#d4af37] border border-amber-300/40"></div>
            <span class="text-[11px] font-medium text-white block leading-tight">Бордо &amp; Алтлаг</span>
          </button>
          <button type="button" data-theme="emerald" class="theme-btn border-2 border-slate-700 hover:border-slate-500 bg-slate-800 rounded-xl p-2 text-center transition cursor-pointer">
            <div class="w-full h-7 rounded-lg mb-1.5 bg-gradient-to-r from-[#173e31] via-[#071a14] to-[#d4af37] border border-amber-300/40"></div>
            <span class="text-[11px] font-medium text-white block leading-tight">Маргад ногоон &amp; Алтлаг</span>
          </button>
        </div>
      </section>

      <!-- 2. Мэдээлэл -->
      <section class="space-y-3">
        <h2 class="text-xs font-semibold uppercase tracking-wider text-amber-400">2. Үндсэн мэдээлэл</h2>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Байгууллагын нэр</label>
          <input id="inpOrg" type="text" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Гарчиг</label>
          <input id="inpTitle" type="text" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Мэндчилгээний мөр</label>
          <input id="inpGreeting" type="text" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
        </div>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Урилгын текст</label>
          <textarea id="inpMessage" rows="3" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition resize-none"></textarea>
        </div>
        <div class="grid grid-cols-1 gap-3">
          <div>
            <label class="block text-xs text-slate-300 mb-1">Огноо, цаг</label>
            <input id="inpDateTime" type="datetime-local" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
          </div>
          <div>
            <label class="block text-xs text-slate-300 mb-1">Байршил</label>
            <input id="inpPlace" type="text" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
          </div>
          <div>
            <label class="block text-xs text-slate-300 mb-1">Хувцаслалт (Dress code)</label>
            <input id="inpDress" type="text" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
          </div>
        </div>
        <label class="flex items-center justify-between bg-slate-800/70 border border-slate-700 rounded-xl px-3.5 py-2.5 cursor-pointer">
          <span class="text-xs text-slate-200">Цас будрах эффект</span>
          <input id="inpSnow" type="checkbox" class="w-4 h-4 accent-amber-500">
        </label>
      </section>

      <!-- 3. Хөтөлбөр -->
      <section class="space-y-3">
        <div class="flex items-center justify-between">
          <h2 class="text-xs font-semibold uppercase tracking-wider text-amber-400">3. Хөтөлбөр</h2>
          <button id="addTimelineBtn" type="button" class="text-[11px] font-semibold bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-400/30 px-2.5 py-1 rounded-lg transition cursor-pointer">
            + Цаг нэмэх
          </button>
        </div>
        <div id="timelineList" class="space-y-2"></div>
      </section>

      <!-- 4. Хөгжим -->
      <section class="space-y-3">
        <h2 class="text-xs font-semibold uppercase tracking-wider text-amber-400">4. Хөгжим</h2>
        <div>
          <label class="block text-xs text-slate-300 mb-1">YouTube дууны линк (заавал биш)</label>
          <input id="inpYoutube" type="url" placeholder="https://www.youtube.com/watch?v=..." class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
        </div>
        <label class="flex items-center justify-between bg-slate-800/70 border border-slate-700 rounded-xl px-3.5 py-2.5 cursor-pointer">
          <span class="text-xs text-slate-200">YouTube байхгүй үед Jingle Bells ая тоглуулах</span>
          <input id="inpSynth" type="checkbox" class="w-4 h-4 accent-amber-500">
        </label>
      </section>

      <!-- 5. Google Form RSVP -->
      <section class="space-y-3 pb-4">
        <h2 class="text-xs font-semibold uppercase tracking-wider text-amber-400">5. Google Form хариу авах</h2>
        <div>
          <label class="block text-xs text-slate-300 mb-1">Google Form линк</label>
          <input id="inpFormUrl" type="url" placeholder="https://docs.google.com/forms/d/e/.../viewform" class="w-full bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3.5 py-2 text-sm text-white outline-none transition">
        </div>
        <div class="grid grid-cols-2 gap-2">
          <label class="flex items-center gap-2 bg-slate-800/80 border border-slate-700 rounded-xl p-2.5 cursor-pointer">
            <input type="radio" name="formMode" value="link" class="accent-amber-500">
            <span class="text-[11px] text-slate-200">Товчоор нээх (Link)</span>
          </label>
          <label class="flex items-center gap-2 bg-slate-800/80 border border-slate-700 rounded-xl p-2.5 cursor-pointer">
            <input type="radio" name="formMode" value="embed" class="accent-amber-500">
            <span class="text-[11px] text-slate-200">Хуудас дотор (Embed)</span>
          </label>
        </div>
      </section>
    </aside>

    <!-- БАРУУН ТАЛ: Live Preview -->
    <section id="previewStage" class="preview-stage flex-1 p-4 sm:p-8 flex flex-col items-center custom-scroll min-h-[600px]">
      <!-- Цас орох давхарга -->
      <div id="previewSnow" class="pointer-events-none absolute inset-0 overflow-hidden"></div>

      <!-- Удирдлагын жижиг мөр -->
      <div class="relative z-20 flex flex-wrap items-center justify-center gap-2 mb-5">
        <button id="toggleEnvPreviewBtn" type="button" class="text-xs font-medium bg-slate-900/70 hover:bg-slate-800 text-amber-200 border border-amber-400/30 px-3.5 py-1.5 rounded-full transition cursor-pointer">
          Дугтуй хаах / нээх
        </button>
        <span class="text-[11px] text-slate-300/80 bg-slate-900/60 px-3 py-1.5 rounded-full border border-white/10">Шууд урьдчилан харах (Live Preview)</span>
      </div>

      <!-- Урилгын карт -->
      <div class="relative z-20 w-full max-w-[440px] inv-card text-center mb-10">
        <div class="inv-frame">
          <p id="prevOrg" class="inv-org mb-2"></p>
          <h1 id="prevTitle" class="inv-title mb-3"></h1>
          <p id="prevGreeting" class="italic opacity-90 text-lg"></p>

          <!-- Дугтуй -->
          <div id="prevEnvWrap">
            <button id="prevEnvBtn" type="button" class="inv-env" aria-label="Дугтуйг нээх">
              <span>Дугтуйг нээх</span>
            </button>
          </div>

          <!-- Урилгын үндсэн хэсэг -->
          <div id="prevBody" class="hidden">
            <p id="prevMessage" class="text-base sm:text-lg leading-relaxed my-3"></p>

            <h2 id="prevCalTitle" class="inv-h2"></h2>
            <div id="prevCal" class="inv-cal"></div>

            <h2 class="inv-h2">Хэзээ, хаана</h2>
            <p id="prevWhen" class="font-semibold text-lg" style="color: var(--p-gold-light);"></p>
            <p id="prevPlace" class="text-base opacity-90 mb-3"></p>
            <a id="prevMap" target="_blank" rel="noopener" class="inv-btn">Газрын зураг үзэх</a>

            <h2 class="inv-h2">Хөтөлбөр</h2>
            <ul id="prevTimeline" class="text-left max-w-[280px] mx-auto list-none p-0 space-y-1.5 mb-3"></ul>
            <div id="prevDress" class="inline-block text-xs italic px-4 py-1.5 rounded-full" style="color: var(--p-gold-light); background: rgba(212,175,55,0.08);"></div>

            <h2 class="inv-h2">Үдэшлэг эхлэхэд</h2>
            <div id="prevCount" class="inv-count my-3"></div>

            <div id="prevYtBox" class="my-3"></div>
            <button id="prevPlayBtn" type="button" class="inv-btn mt-1">♪ Ая тоглуулах</button>

            <h2 class="inv-h2">Хариу өгөх</h2>
            <div id="prevRsvpArea"></div>
          </div>
        </div>
      </div>
    </section>
  </div>

<script>
(() => {
  // === ТОГТМОЛУУД & ЗАГВАРУУД ===
  const THEMES = {
    navy: {
      name: "Гүн хөх & Алтлаг",
      bg: "radial-gradient(circle at top center, #1c2541 0%, #0b0f1d 100%)",
      card: "rgba(20, 26, 46, 0.9)",
      ink: "#f4efe6",
      gold: "#d4af37",
      goldLight: "#f3e5ab",
      accent: "#6e1a28",
      accent2: "#173e31",
      border: "rgba(212, 175, 55, 0.35)"
    },
    burgundy: {
      name: "Бордо & Алтлаг",
      bg: "radial-gradient(circle at top center, #5c1623 0%, #1c060a 100%)",
      card: "rgba(46, 12, 19, 0.88)",
      ink: "#f8f1e7",
      gold: "#d4af37",
      goldLight: "#f5e3a3",
      accent: "#8f2432",
      accent2: "#3b1c22",
      border: "rgba(212, 175, 55, 0.4)"
    },
    emerald: {
      name: "Маргад ногоон & Алтлаг",
      bg: "radial-gradient(circle at top center, #173e31 0%, #071410 100%)",
      card: "rgba(12, 34, 27, 0.88)",
      ink: "#f2f5f0",
      gold: "#d4af37",
      goldLight: "#f3e5ab",
      accent: "#7a1f30",
      accent2: "#1f5140",
      border: "rgba(212, 175, 55, 0.38)"
    }
  };

  const DEFAULT_INV = () => ({
    id: "inv_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
    org: "«Байгууллагын нэр» ХХК",
    title: "Шинэ жилийн үдэшлэгийн урилга",
    greeting: "Эрхэм хүндэт хамт олон оо,",
    message: "Өнгөрч буй оныг үдэж, ирж буй оныг хамтдаа угтах баярын үдэшлэгт Таныг хүндэтгэн урьж байна.",
    dateTime: "2026-12-29T18:00",
    place: "«Зочид буудал, танхимын нэр», Улаанбаатар",
    dress: "Албан ёсны, сонгодог",
    theme: "navy",
    snow: true,
    timeline: [
      { time: "18:00", text: "Зочид хүлээн авах" },
      { time: "19:00", text: "Нээлт, мэндчилгээ" },
      { time: "20:00", text: "Зоог, шагнал гардуулах" },
      { time: "21:00", text: "Бүжиг, тоглоом" }
    ],
    youtube: "",
    useSynth: true,
    formUrl: "",
    formMode: "link",
    updatedAt: new Date().toISOString()
  });

  const USERS_KEY = "urilga_app_users_v1";
  const SESSION_KEY = "urilga_app_session_v1";
  const invKey = email => `urilga_app_invs_${email.toLowerCase()}`;

  const $ = id => document.getElementById(id);

  // === ТУСЛАХ ФУНКЦУУД ===
  function escHtml(str) {
    return String(str ?? "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;")
      .replace(/'/g, "&#39;");
  }

  function showToast(msg) {
    const t = $("toast");
    $("toastText").textContent = msg;
    t.classList.remove("hidden");
    requestAnimationFrame(() => {
      t.classList.remove("translate-y-2", "opacity-0");
    });
    clearTimeout(showToast._timer);
    showToast._timer = setTimeout(() => {
      t.classList.add("translate-y-2", "opacity-0");
      setTimeout(() => t.classList.add("hidden"), 300);
    }, 2600);
  }

  function getYtId(url) {
    if (!url) return null;
    const m = url.match(/(?:v=|youtu\.be\/|embed\/|shorts\/)([\w-]{11})/);
    return m ? m[1] : null;
  }

  function getEmbedFormUrl(url) {
    if (!url) return "";
    const trimmed = url.trim();
    if (trimmed.includes("embedded=true")) return trimmed;
    if (trimmed.includes("docs.google.com/forms")) {
      return trimmed + (trimmed.includes("?") ? "&" : "?") + "embedded=true";
    }
    return trimmed;
  }

  function formatMnDate(dtStr) {
    if (!dtStr) return "";
    const d = new Date(dtStr);
    if (isNaN(d)) return dtStr;
    const y = d.getFullYear();
    const m = d.getMonth() + 1;
    const day = d.getDate();
    const hh = String(d.getHours()).padStart(2, "0");
    const mm = String(d.getMinutes()).padStart(2, "0");
    return `${y} оны ${m} сарын ${day}, ${hh}:${mm} цаг`;
  }

  function buildCalendarHtml(dtStr) {
    const d = new Date(dtStr || "2026-12-29T18:00");
    const year = isNaN(d) ? 2026 : d.getFullYear();
    const month = isNaN(d) ? 11 : d.getMonth();
    const eventDay = isNaN(d) ? 29 : d.getDate();

    const firstDayJs = new Date(year, month, 1).getDay(); // 0=Ням
    const blankCount = (firstDayJs + 6) % 7; // Даваагаас эхэлнэ
    const daysInMonth = new Date(year, month + 1, 0).getDate();

    let html = ["Да", "Мя", "Лх", "Пү", "Ба", "Бя", "Ня"].map(w => `<b>${w}</b>`).join("");
    for (let i = 0; i < blankCount; i++) html += `<i class="blank"></i>`;
    for (let day = 1; day <= daysInMonth; day++) {
      html += `<i class="${day === eventDay ? "day" : ""}">${day}</i>`;
    }
    return { title: `${year} оны ${month + 1}-р сар`, html };
  }

  // === AUDIO (Jingle Bells Synth) ===
  let ac = null;
  function playNote(ctx, freq, start, dur, vol = 0.12) {
    if (!freq) return;
    const o = ctx.createOscillator();
    const g = ctx.createGain();
    o.type = "sine";
    o.frequency.value = freq;
    g.gain.setValueAtTime(0.001, start);
    g.gain.exponentialRampToValueAtTime(vol, start + 0.02);
    g.gain.exponentialRampToValueAtTime(0.001, start + dur);
    o.connect(g).connect(ctx.destination);
    o.start(start);
    o.stop(start + dur);
  }

  function playJingleBells() {
    try {
      if (ac) { ac.close().catch(() => {}); ac = null; }
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      if (!AudioCtx) return;
      ac = new AudioCtx();
      let t = ac.currentTime + 0.08;
      const b = 0.27;
      const melody = [
        [659.25, 1], [659.25, 1], [659.25, 2],
        [659.25, 1], [659.25, 1], [659.25, 2],
        [659.25, 1], [783.99, 1], [523.25, 1.5], [587.33, 0.5], [659.25, 4],
        [698.46, 1], [698.46, 1], [698.46, 1.5], [698.46, 0.5],
        [698.46, 1], [659.25, 1], [659.25, 1], [659.25, 0.5], [659.25, 0.5],
        [659.25, 1], [587.33, 1], [587.33, 1], [659.25, 1], [587.33, 2], [783.99, 2]
      ];
      melody.forEach(([f, len]) => {
        playNote(ac, f, t, len * b * 0.95, 0.13);
        playNote(ac, f * 0.5, t, len * b * 1.1, 0.05);
        t += len * b;
      });
    } catch (e) {}
  }

  // === ХЭРЭГЛЭГЧИЙН БҮРТГЭЛ & СЕССИОН ===
  let currentUser = null;
  let currentInv = DEFAULT_INV();
  let envOpen = true;
  let countTimer = null;

  function loadUsers() {
    try { return JSON.parse(localStorage.getItem(USERS_KEY) || "[]"); }
    catch { return []; }
  }
  function saveUsers(users) {
    localStorage.setItem(USERS_KEY, JSON.stringify(users));
  }
  function loadUserInvs(email) {
    try { return JSON.parse(localStorage.getItem(invKey(email)) || "[]"); }
    catch { return []; }
  }
  function saveUserInvs(email, list) {
    localStorage.setItem(invKey(email), JSON.stringify(list));
  }

  function setAuthAlert(msg, isError = true) {
    const el = $("authAlert");
    el.textContent = msg;
    el.className = `mb-4 px-3.5 py-2.5 rounded-xl text-xs font-medium border ${
      isError
        ? "bg-rose-500/15 border-rose-500/40 text-rose-200"
        : "bg-emerald-500/15 border-emerald-500/40 text-emerald-200"
    }`;
    el.classList.remove("hidden");
  }

  function switchView(view) {
    $("authView").classList.toggle("hidden", view !== "auth");
    $("appHeader").classList.toggle("hidden", view === "auth");
    $("dashboardView").classList.toggle("hidden", view !== "dashboard");
    $("editorView").classList.toggle("hidden", view !== "editor");
    $("editorHeaderActions").classList.toggle("hidden", view !== "editor");

    if (view === "dashboard") {
      renderDashboard();
    }
    if (view === "editor") {
      renderPreview();
      startCountdown();
    }
  }

  function loginUser(user) {
    currentUser = user;
    localStorage.setItem(SESSION_KEY, JSON.stringify(user));
    $("headerUserName").textContent = user.name;
    $("headerUserEmail").textContent = user.email;
    switchView("dashboard");
  }

  // Auth табууд
  $("tabLogin").onclick = () => {
    $("loginForm").classList.remove("hidden");
    $("registerForm").classList.add("hidden");
    $("tabLogin").className = "py-2 rounded-lg text-xs font-semibold bg-amber-500 text-slate-950 transition cursor-pointer";
    $("tabRegister").className = "py-2 rounded-lg text-xs font-semibold text-slate-300 hover:text-white transition cursor-pointer";
    $("authAlert").classList.add("hidden");
  };
  $("tabRegister").onclick = () => {
    $("registerForm").classList.remove("hidden");
    $("loginForm").classList.add("hidden");
    $("tabRegister").className = "py-2 rounded-lg text-xs font-semibold bg-amber-500 text-slate-950 transition cursor-pointer";
    $("tabLogin").className = "py-2 rounded-lg text-xs font-semibold text-slate-300 hover:text-white transition cursor-pointer";
    $("authAlert").classList.add("hidden");
  };

  $("registerForm").onsubmit = e => {
    e.preventDefault();
    const name = $("regName").value.trim();
    const email = $("regEmail").value.trim().toLowerCase();
    const password = $("regPassword").value;
    if (!name || !email || password.length < 4) {
      setAuthAlert("Бүх талбарыг зөв бөглөнө үү.");
      return;
    }
    const users = loadUsers();
    if (users.some(u => u.email === email)) {
      setAuthAlert("Энэ имэйл хаягаар бүртгэл аль хэдийн үүссэн байна.");
      return;
    }
    const newUser = { name, email, password };
    users.push(newUser);
    saveUsers(users);
    saveUserInvs(email, [DEFAULT_INV()]);
    showToast("Бүртгэл амжилттай үүслээ!");
    loginUser({ name, email });
  };

  $("loginForm").onsubmit = e => {
    e.preventDefault();
    const email = $("loginEmail").value.trim().toLowerCase();
    const password = $("loginPassword").value;
    const users = loadUsers();
    const found = users.find(u => u.email === email && u.password === password);
    if (!found) {
      setAuthAlert("Имэйл эсвэл нууц үг буруу байна.");
      return;
    }
    showToast("Тавтай морил, " + found.name + "!");
    loginUser({ name: found.name, email: found.email });
  };

  $("demoBtn").onclick = () => {
    const demoUser = { name: "Туршилтын хэрэглэгч", email: "demo@urilga.mn" };
    const list = loadUserInvs(demoUser.email);
    if (list.length === 0) {
      saveUserInvs(demoUser.email, [DEFAULT_INV()]);
    }
    showToast("Demo горимоор нэвтэрлээ");
    loginUser(demoUser);
  };

  $("logoutBtn").onclick = () => {
    if (ac) { ac.close().catch(() => {}); ac = null; }
    currentUser = null;
    localStorage.removeItem(SESSION_KEY);
    switchView("auth");
  };

  $("brandHomeBtn").onclick = () => {
    if (currentUser) switchView("dashboard");
  };
  $("backToDashBtn").onclick = () => switchView("dashboard");

  // === DASHBOARD ===
  function renderDashboard() {
    if (!currentUser) return;
    const list = loadUserInvs(currentUser.email);
    const grid = $("invGrid");
    grid.innerHTML = "";
    $("emptyDash").classList.toggle("hidden", list.length > 0);

    list.forEach(inv => {
      const th = THEMES[inv.theme] || THEMES.navy;
      const card = document.createElement("div");
      card.className = "bg-slate-900/90 border border-slate-800 hover:border-amber-400/40 rounded-2xl overflow-hidden flex flex-col transition shadow-xl";
      card.innerHTML = `
        <div class="p-5 flex-1 flex flex-col" style="background:${th.bg}">
          <span class="text-[10px] uppercase tracking-widest text-amber-200/80 mb-1">${escHtml(inv.org)}</span>
          <h3 class="font-serif-inv text-2xl font-bold text-amber-200 leading-snug mb-2">${escHtml(inv.title)}</h3>
          <p class="text-xs text-slate-200/80 mb-1">📅 ${escHtml(formatMnDate(inv.dateTime))}</p>
          <p class="text-xs text-slate-300/75 truncate">📍 ${escHtml(inv.place)}</p>
        </div>
        <div class="p-3 bg-slate-900 flex items-center justify-between gap-2 border-t border-slate-800">
          <button data-act="edit" class="flex-1 bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-400/30 text-xs font-semibold py-2 rounded-xl transition cursor-pointer">Засах</button>
          <button data-act="dup" class="bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium px-3 py-2 rounded-xl transition cursor-pointer">Хувилах</button>
          <button data-act="del" class="bg-slate-800 hover:bg-rose-500/20 text-rose-300 text-xs font-medium px-3 py-2 rounded-xl transition cursor-pointer">Устгах</button>
        </div>
      `;
      card.querySelector('[data-act="edit"]').onclick = () => openEditor(inv);
      card.querySelector('[data-act="dup"]').onclick = () => {
        const copy = JSON.parse(JSON.stringify(inv));
        copy.id = "inv_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6);
        copy.title = inv.title + " (Хуулбар)";
        copy.updatedAt = new Date().toISOString();
        const updated = [copy, ...loadUserInvs(currentUser.email)];
        saveUserInvs(currentUser.email, updated);
        showToast("Урилгыг хувиллаа");
        renderDashboard();
      };
      card.querySelector('[data-act="del"]').onclick = () => {
        const updated = loadUserInvs(currentUser.email).filter(x => x.id !== inv.id);
        saveUserInvs(currentUser.email, updated);
        showToast("Урилгыг устгалаа");
        renderDashboard();
      };
      grid.appendChild(card);
    });
  }

  function createNewInv() {
    openEditor(DEFAULT_INV());
  }
  $("newInvBtn").onclick = createNewInv;
  $("emptyNewBtn").onclick = createNewInv;

  // === EDITOR ===
  function openEditor(inv) {
    currentInv = JSON.parse(JSON.stringify(inv));
    $("inpOrg").value = currentInv.org;
    $("inpTitle").value = currentInv.title;
    $("inpGreeting").value = currentInv.greeting;
    $("inpMessage").value = currentInv.message;
    $("inpDateTime").value = currentInv.dateTime;
    $("inpPlace").value = currentInv.place;
    $("inpDress").value = currentInv.dress;
    $("inpSnow").checked = !!currentInv.snow;
    $("inpYoutube").value = currentInv.youtube || "";
    $("inpSynth").checked = currentInv.useSynth !== false;
    $("inpFormUrl").value = currentInv.formUrl || "";

    document.querySelectorAll('input[name="formMode"]').forEach(r => {
      r.checked = r.value === (currentInv.formMode || "link");
    });

    updateThemeButtons();
    renderTimelineInputs();
    envOpen = true;
    switchView("editor");
  }

  function updateThemeButtons() {
    document.querySelectorAll(".theme-btn").forEach(btn => {
      const active = btn.dataset.theme === currentInv.theme;
      btn.classList.toggle("border-amber-400", active);
      btn.classList.toggle("border-slate-700", !active);
    });
  }

  document.querySelectorAll(".theme-btn").forEach(btn => {
    btn.onclick = () => {
      currentInv.theme = btn.dataset.theme;
      updateThemeButtons();
      renderPreview();
    };
  });

  function renderTimelineInputs() {
    const list = $("timelineList");
    list.innerHTML = "";
    currentInv.timeline.forEach((row, idx) => {
      const div = document.createElement("div");
      div.className = "flex items-center gap-2";
      div.innerHTML = `
        <input type="text" value="${escHtml(row.time)}" placeholder="18:00" class="w-20 bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-2.5 py-2 text-xs text-amber-200 outline-none">
        <input type="text" value="${escHtml(row.text)}" placeholder="Үйл ажиллагаа" class="flex-1 bg-slate-800 border border-slate-700 focus:border-amber-400 rounded-xl px-3 py-2 text-xs text-white outline-none">
        <button type="button" class="text-rose-400 hover:bg-rose-500/20 px-2.5 py-2 rounded-xl text-xs transition cursor-pointer" title="Устгах">✕</button>
      `;
      const inputs = div.querySelectorAll("input");
      inputs[0].oninput = () => { currentInv.timeline[idx].time = inputs[0].value; renderPreview(); };
      inputs[1].oninput = () => { currentInv.timeline[idx].text = inputs[1].value; renderPreview(); };
      div.querySelector("button").onclick = () => {
        currentInv.timeline.splice(idx, 1);
        renderTimelineInputs();
        renderPreview();
      };
      list.appendChild(div);
    });
  }

  $("addTimelineBtn").onclick = () => {
    currentInv.timeline.push({ time: "22:00", text: "Хаалтын арга хэмжээ" });
    renderTimelineInputs();
    renderPreview();
  };

  // Input-уудтай шууд холбох
  [
    ["inpOrg", "org"],
    ["inpTitle", "title"],
    ["inpGreeting", "greeting"],
    ["inpMessage", "message"],
    ["inpDateTime", "dateTime"],
    ["inpPlace", "place"],
    ["inpDress", "dress"],
    ["inpYoutube", "youtube"],
    ["inpFormUrl", "formUrl"]
  ].forEach(([elId, key]) => {
    $(elId).oninput = () => {
      currentInv[key] = $(elId).value;
      renderPreview();
    };
  });

  $("inpSnow").onchange = () => { currentInv.snow = $("inpSnow").checked; renderPreview(); };
  $("inpSynth").onchange = () => { currentInv.useSynth = $("inpSynth").checked; renderPreview(); };
  document.querySelectorAll('input[name="formMode"]').forEach(r => {
    r.onchange = () => {
      if (r.checked) { currentInv.formMode = r.value; renderPreview(); }
    };
  });

  // Хадгалах
  $("saveInvBtn").onclick = () => {
    if (!currentUser) return;
    currentInv.updatedAt = new Date().toISOString();
    const list = loadUserInvs(currentUser.email);
    const idx = list.findIndex(x => x.id === currentInv.id);
    if (idx >= 0) list[idx] = JSON.parse(JSON.stringify(currentInv));
    else list.unshift(JSON.parse(JSON.stringify(currentInv)));
    saveUserInvs(currentUser.email, list);
    showToast("Урилга «Миний урилгууд»-д хадгалагдлаа!");
  };

  // === LIVE PREVIEW ===
  function applyThemeVars(themeKey) {
    const th = THEMES[themeKey] || THEMES.navy;
    const root = document.documentElement;
    root.style.setProperty("--p-bg", th.bg);
    root.style.setProperty("--p-card", th.card);
    root.style.setProperty("--p-ink", th.ink);
    root.style.setProperty("--p-gold", th.gold);
    root.style.setProperty("--p-gold-light", th.goldLight);
    root.style.setProperty("--p-accent", th.accent);
    root.style.setProperty("--p-accent-2", th.accent2);
    root.style.setProperty("--p-border", th.border);
  }

  function renderSnow() {
    const box = $("previewSnow");
    box.innerHTML = "";
    if (!currentInv.snow) return;
    for (let i = 0; i < 20; i++) {
      const f = document.createElement("span");
      f.className = "snow-flake";
      f.textContent = i % 3 === 0 ? "✦" : "❄";
      f.style.cssText = `left:${Math.random() * 96}%;font-size:${8 + Math.random() * 10}px;animation-duration:${7 + Math.random() * 8}s;animation-delay:-${Math.random() * 12}s`;
      box.appendChild(f);
    }
  }

  function renderPreview() {
    applyThemeVars(currentInv.theme);
    $("prevOrg").textContent = (currentInv.org || "Байгуллагын нэр") + " таныг урьж байна";
    $("prevTitle").textContent = currentInv.title || "Шинэ жилийн урилга";
    $("prevGreeting").textContent = currentInv.greeting || "";
    $("prevMessage").textContent = currentInv.message || "";

    $("prevEnvWrap").classList.toggle("hidden", envOpen);
    $("prevBody").classList.toggle("hidden", !envOpen);

    const cal = buildCalendarHtml(currentInv.dateTime);
    $("prevCalTitle").textContent = cal.title;
    $("prevCal").innerHTML = cal.html;

    $("prevWhen").textContent = formatMnDate(currentInv.dateTime);
    $("prevPlace").textContent = currentInv.place || "";
    $("prevMap").href = "https://www.google.com/maps/search/?api=1&query=" + encodeURIComponent(currentInv.place || "Улаанбаатар");

    $("prevTimeline").innerHTML = currentInv.timeline.map(r => `
      <li class="flex gap-3 py-1.5 border-b border-dashed border-amber-400/20 last:border-b-0 text-sm">
        <span class="font-semibold min-w-[46px]" style="color: var(--p-gold); font-family:'Montserrat',sans-serif; font-size:12px;">${escHtml(r.time)}</span>
        <span>${escHtml(r.text)}</span>
      </li>
    `).join("");

    $("prevDress").textContent = "Хувцаслалт: " + (currentInv.dress || "Чөлөөт");
    $("prevDress").classList.toggle("hidden", !currentInv.dress);

    // YouTube эсвэл Synth
    const ytId = getYtId(currentInv.youtube);
    if (ytId) {
      $("prevPlayBtn").textContent = "♪ YouTube дуу тоглуулах";
    } else if (currentInv.useSynth) {
      $("prevPlayBtn").textContent = "♪ Jingle Bells ая тоглуулах";
    } else {
      $("prevPlayBtn").textContent = "♪ Хөгжим идэвхгүй";
    }

    // Google Form RSVP
    const rsvpArea = $("prevRsvpArea");
    const url = (currentInv.formUrl || "").trim();
    if (!url) {
      rsvpArea.innerHTML = `<p class="text-xs opacity-65 font-sans">Зүүн талд Google Form линкээ оруулна уу.</p>`;
    } else if (currentInv.formMode === "embed") {
      rsvpArea.innerHTML = `<iframe src="${escHtml(getEmbedFormUrl(url))}" class="w-full h-[380px] rounded-xl bg-white border-0 mt-2" title="Google Form"></iframe>`;
    } else {
      rsvpArea.innerHTML = `
        <p class="text-sm mb-3 opacity-90">Та оролцох эсэхээ доорх товчоор дарж бүртгүүлнэ үү.</p>
        <a href="${escHtml(url)}" target="_blank" rel="noopener" class="inv-btn inv-btn-primary">Очно / Боломжгүй (Бүртгүүлэх)</a>
      `;
    }

    renderSnow();
    updateCountdown();
  }

  $("prevEnvBtn").onclick = () => {
    envOpen = true;
    renderPreview();
    const ytId = getYtId(currentInv.youtube);
    if (ytId) {
      $("prevYtBox").innerHTML = `<iframe width="100%" style="aspect-ratio:16/9;border:0;border-radius:10px" src="https://www.youtube.com/embed/${ytId}?autoplay=1" allow="autoplay; encrypted-media" allowfullscreen></iframe>`;
    } else if (currentInv.useSynth) {
      playJingleBells();
    }
  };

  $("toggleEnvPreviewBtn").onclick = () => {
    envOpen = !envOpen;
    $("prevYtBox").innerHTML = "";
    renderPreview();
  };

  $("prevPlayBtn").onclick = () => {
    const ytId = getYtId(currentInv.youtube);
    if (ytId) {
      $("prevYtBox").innerHTML = `<iframe width="100%" style="aspect-ratio:16/9;border:0;border-radius:10px" src="https://www.youtube.com/embed/${ytId}?autoplay=1" allow="autoplay; encrypted-media" allowfullscreen></iframe>`;
    } else if (currentInv.useSynth) {
      playJingleBells();
      showToast("Jingle Bells ая тоглож байна");
    }
  };

  function updateCountdown() {
    const target = new Date(currentInv.dateTime || "2026-12-29T18:00").getTime();
    let s = Math.max(0, Math.floor((target - Date.now()) / 1000));
    $("prevCount").innerHTML = [
      [s / 86400, "өдөр"],
      [(s / 3600) % 24, "цаг"],
      [(s / 60) % 60, "минут"],
      [s % 60, "секунд"]
    ].map(([v, n]) => `<span><b>${Math.floor(v)}</b>${n}</span>`).join("");
  }

  function startCountdown() {
    clearInterval(countTimer);
    updateCountdown();
    countTimer = setInterval(updateCountdown, 1000);
  }

  // === HTML ТАТАЖ АВАХ (STANDALONE urilga.html) ===
  $("downloadBtn").onclick = () => {
    const th = THEMES[currentInv.theme] || THEMES.navy;
    const cal = buildCalendarHtml(currentInv.dateTime);
    const ytId = getYtId(currentInv.youtube);
    const formUrl = (currentInv.formUrl || "").trim();

    const timelineHtml = currentInv.timeline.map(r =>
      `<li><span class="time">${escHtml(r.time)}</span><span>${escHtml(r.text)}</span></li>`
    ).join("\n      ");

    const rsvpHtml = !formUrl
      ? `<p class="hint">Зохион байгуулагчтай холбогдож хариугаа өгнө үү.</p>`
      : currentInv.formMode === "embed"
        ? `<iframe src="${escHtml(getEmbedFormUrl(formUrl))}" width="100%" height="520" style="border:0;border-radius:12px;background:#fff;margin-top:8px" title="Хариу өгөх">Ачаалж байна...</iframe>`
        : `<p>Та үдэшлэгт оролцох эсэхээ доорх товчоор дарж бүртгүүлнэ үү.</p><a class="btn primary" href="${escHtml(formUrl)}" target="_blank" rel="noopener">Очно / Боломжгүй (Бүртгүүлэх)</a><p class="hint">Товч дарахад Google Form бүртгэлийн хуудас нээгдэнэ.</p>`;

    const exported = `<!doctype html>
<html lang="mn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>${escHtml(currentInv.title)}</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:${th.bg};--card:${th.card};--ink:${th.ink};--gold:${th.gold};--gold-light:${th.goldLight};--accent:${th.accent};--accent2:${th.accent2};--border:${th.border}}
*{box-sizing:border-box}
body{margin:0;min-height:100vh;background:var(--bg);color:var(--ink);font:19px/1.6 "Cormorant Garamond",Georgia,serif;text-align:center;padding:env(safe-area-inset-top,16px) 12px env(safe-area-inset-bottom,24px);overflow-x:hidden}
main{max-width:500px;margin:20px auto;background:var(--card);backdrop-filter:blur(12px);border:1px solid var(--border);border-radius:16px;padding:12px;box-shadow:0 20px 50px rgba(0,0,0,.6)}
.frame{border:1px solid rgba(212,175,55,.25);border-radius:10px;padding:36px 20px}
.org{font-family:"Montserrat",sans-serif;font-size:12px;letter-spacing:2.5px;text-transform:uppercase;color:var(--gold-light);margin:0 0 12px;opacity:.9}
h1{font-size:38px;line-height:1.15;margin:0 0 16px;font-weight:700;background:linear-gradient(135deg,#f3e5ab 0%,#d4af37 50%,#aa8220 100%);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
h2{font-size:24px;color:var(--gold-light);margin:36px 0 16px;font-weight:600;display:flex;align-items:center;justify-content:center;gap:12px}
h2::before,h2::after{content:"";height:1px;flex:1;background:linear-gradient(90deg,transparent,rgba(212,175,55,.5),transparent)}
#env-wrap{margin:32px auto;transition:opacity .5s ease,transform .5s ease}
#env-wrap.closing{opacity:0;transform:scale(.92)}
#env{display:block;width:100%;max-width:280px;height:175px;margin:0 auto;position:relative;border:1px solid var(--gold);border-radius:10px;background:linear-gradient(145deg,#f7f1e3 0%,#e6dcc8 100%);cursor:pointer;box-shadow:0 12px 30px rgba(0,0,0,.45);overflow:hidden}
#env::before{content:"";position:absolute;inset:0 0 42%;background:linear-gradient(180deg,#dcd0b8 0%,#c7b89c 100%);clip-path:polygon(0 0,100% 0,50% 100%)}
#env::after{content:"✉";position:absolute;top:48%;left:50%;transform:translate(-50%,-50%);width:44px;height:44px;border-radius:50%;background:var(--accent);color:var(--gold-light);display:grid;place-items:center;font-size:20px;border:2px solid var(--gold)}
#env span{position:absolute;left:0;right:0;bottom:16px;font-family:"Montserrat",sans-serif;font-size:13px;font-weight:500;letter-spacing:1px;text-transform:uppercase;color:#2c2416}
#body{animation:fadeIn .7s ease forwards}
@keyframes fadeIn{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
[hidden]{display:none!important}
button,a.btn{font:500 14px "Montserrat",sans-serif;background:rgba(212,175,55,.12);color:var(--gold-light);border:1px solid var(--gold);border-radius:30px;padding:11px 26px;cursor:pointer;text-decoration:none;display:inline-block;margin:10px 4px 4px;transition:.25s}
button:hover,a.btn:hover{background:var(--gold);color:#0b0f1d}
a.btn.primary{background:var(--accent);color:#fff}
#cal{display:grid;grid-template-columns:repeat(7,1fr);gap:5px;font-family:"Montserrat",sans-serif}
#cal b{font-size:12px;color:var(--gold-light);padding-bottom:6px;font-weight:500}
#cal i{font-style:normal;font-size:13px;padding:7px 0;border-radius:8px;background:rgba(255,255,255,.05);color:rgba(244,239,230,.65)}
#cal i.blank{background:none}
#cal i.day{background:var(--accent);color:#fff;font-weight:700;box-shadow:0 0 14px rgba(212,175,55,.6);border:1.5px solid var(--gold-light);transform:scale(1.06)}
.timeline{text-align:left;max-width:300px;margin:0 auto 14px;list-style:none;padding:0}
.timeline li{display:flex;gap:14px;padding:8px 0;border-bottom:1px dashed rgba(212,175,55,.2)}
.timeline li:last-child{border-bottom:0}
.timeline .time{color:var(--gold);font-family:"Montserrat",sans-serif;font-size:14px;font-weight:500;min-width:48px}
.dress{display:inline-block;font-size:15px;font-style:italic;color:var(--gold-light);background:rgba(212,175,55,.08);padding:6px 18px;border-radius:20px}
#count{display:flex;justify-content:center;gap:8px;margin:16px 0}
#count span{flex:1;border-radius:10px;padding:12px 4px;background:linear-gradient(180deg,var(--accent),rgba(0,0,0,.45));border-top:3px solid var(--gold);font-family:"Montserrat",sans-serif;font-size:11px;text-transform:uppercase}
#count span:nth-child(even){background:linear-gradient(180deg,var(--accent2),rgba(0,0,0,.45))}
#count b{display:block;font-family:"Cormorant Garamond",Georgia,serif;font-size:32px;font-weight:700;color:var(--gold-light)}
.hint{font-family:"Montserrat",sans-serif;font-size:12px;opacity:.7;margin-top:8px}
.snow{position:fixed;top:-20px;color:#fff;opacity:.55;pointer-events:none;animation:fall linear infinite;z-index:-1}
@keyframes fall{to{transform:translateY(110vh) rotate(360deg)}}
</style>
</head>
<body>
<main><div class="frame">
  <p class="org">${escHtml(currentInv.org)} таныг урьж байна</p>
  <h1>${escHtml(currentInv.title)}</h1>
  <p style="font-style:italic;opacity:.9">${escHtml(currentInv.greeting)}</p>
  <div id="env-wrap"><button id="env"><span>Дугтуйг нээх</span></button></div>
  <div id="body" hidden>
    <p>${escHtml(currentInv.message)}</p>
    <h2>${escHtml(cal.title)}</h2>
    <div id="cal">${cal.html}</div>
    <h2>Хэзээ, хаана</h2>
    <p style="font-weight:600;font-size:21px;color:var(--gold-light)">${escHtml(formatMnDate(currentInv.dateTime))}</p>
    <p>${escHtml(currentInv.place)}</p>
    <a class="btn" href="https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(currentInv.place)}" target="_blank" rel="noopener">Газрын зураг үзэх</a>
    <h2>Хөтөлбөр</h2>
    <ul class="timeline">
      ${timelineHtml}
    </ul>
    ${currentInv.dress ? `<div class="dress">Хувцаслалт: ${escHtml(currentInv.dress)}</div>` : ""}
    <h2>Үдэшлэг эхлэхэд</h2>
    <div id="count"></div>
    <div id="yt-box"></div>
    ${(ytId || currentInv.useSynth) ? `<p><button id="replay">♪ Ая тоглуулах</button></p>` : ""}
    <h2>Хариу өгөх</h2>
    ${rsvpHtml}
  </div>
</div></main>
<script>
const TARGET_DATE="${escHtml(currentInv.dateTime)}";
const YT_ID="${ytId || ""}";
const USE_SYNTH=${currentInv.useSynth ? "true" : "false"};
const SNOW=${currentInv.snow ? "true" : "false"};
const $=id=>document.getElementById(id);
let ac=null;
function playSynth(){try{if(ac){ac.close().catch(()=>{});ac=null}const C=window.AudioContext||window.webkitAudioContext;if(!C)return;ac=new C();let t=ac.currentTime+.08,b=.27;[[659.25,1],[659.25,1],[659.25,2],[659.25,1],[659.25,1],[659.25,2],[659.25,1],[783.99,1],[523.25,1.5],[587.33,.5],[659.25,4],[698.46,1],[698.46,1],[698.46,1.5],[698.46,.5],[698.46,1],[659.25,1],[659.25,1],[659.25,.5],[659.25,.5],[659.25,1],[587.33,1],[587.33,1],[659.25,1],[587.33,2],[783.99,2]].forEach(([f,n])=>{const o=ac.createOscillator(),g=ac.createGain();o.type="sine";o.frequency.value=f;g.gain.setValueAtTime(.001,t);g.gain.exponentialRampToValueAtTime(.13,t+.02);g.gain.exponentialRampToValueAtTime(.001,t+n*b*.95);o.connect(g).connect(ac.destination);o.start(t);o.stop(t+n*b*.95);t+=n*b})}catch(e){}}
function play(){if(YT_ID){$("yt-box").innerHTML='<iframe width="100%" style="aspect-ratio:16/9;border:0;border-radius:10px" src="https://www.youtube.com/embed/'+YT_ID+'?autoplay=1" allow="autoplay; encrypted-media" allowfullscreen></iframe>';return}if(USE_SYNTH)playSynth()}
$("env").onclick=()=>{$("env-wrap").classList.add("closing");play();setTimeout(()=>{$("env-wrap").hidden=true;$("body").hidden=false},420)};
if($("replay"))$("replay").onclick=play;
function tick(){let s=Math.max(0,Math.floor((new Date(TARGET_DATE)-Date.now())/1000));$("count").innerHTML=[[s/86400,"өдөр"],[s/3600%24,"цаг"],[s/60%60,"минут"],[s%60,"секунд"]].map(([v,n])=>"<span><b>"+Math.floor(v)+"</b>"+n+"</span>").join("")}
tick();setInterval(tick,1000);
if(SNOW){for(let i=0;i<26;i++){const f=document.createElement("span");f.className="snow";f.textContent=i%3===0?"✦":"❄";f.style.cssText="left:"+Math.random()*97+"%;font-size:"+(8+Math.random()*12)+"px;animation-duration:"+(7+Math.random()*8)+"s;animation-delay:-"+Math.random()*15+"s";document.body.append(f)}}
<\/script>
</body>
</html>`;

    const blob = new Blob([exported], { type: "text/html;charset=utf-8" });
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "urilga.html";
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(() => URL.revokeObjectURL(a.href), 1500);
    showToast("urilga.html амжилттай татагдлаа!");
  };

  // === ЭХЛҮҮЛЭХ ===
  try {
    const savedSession = JSON.parse(localStorage.getItem(SESSION_KEY) || "null");
    if (savedSession && savedSession.email) {
      loginUser(savedSession);
    } else {
      switchView("auth");
    }
  } catch {
    switchView("auth");
  }
})();
</script>
</body>
</html>
