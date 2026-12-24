```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نوفا ستور | متجر التطبيقات والألعاب الحديث</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Inter:wght@400;600;700&display=swap');

    :root {
      --accent: #3b82f6;
      --accent-2: #8b5cf6;
      --accent-rgb: 59, 130, 246;
      --accent2-rgb: 139, 92, 246;
      --bg-main: #070b14;
      --bg-card: rgba(15, 23, 42, 0.72);
      --border-glass: rgba(255, 255, 255, 0.08);
    }

    * {
      box-sizing: border-box;
      font-family: 'Cairo', 'Inter', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg-main);
      color: #f8fafc;
      min-height: 100vh;
      overflow-x: hidden;
      transition: background-color 0.6s ease;
    }

    .ambient-bg {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background:
        radial-gradient(ellipse 65% 50% at 15% 10%, rgba(var(--accent-rgb), 0.24), transparent 55%),
        radial-gradient(ellipse 60% 50% at 88% 18%, rgba(var(--accent2-rgb), 0.22), transparent 55%),
        radial-gradient(circle at 50% 90%, rgba(var(--accent-rgb), 0.14), transparent 55%);
      transition: background 1.2s ease;
    }

    .ambient-bg::after {
      content: '';
      position: absolute;
      inset: 0;
      background-image:
        linear-gradient(rgba(255, 255, 255, 0.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255, 255, 255, 0.025) 1px, transparent 1px);
      background-size: 44px 44px;
      mask-image: radial-gradient(ellipse 80% 70% at 50% 25%, #000 35%, transparent 100%);
      -webkit-mask-image: radial-gradient(ellipse 80% 70% at 50% 25%, #000 35%, transparent 100%);
    }

    .glass {
      background: linear-gradient(160deg, rgba(20, 29, 52, 0.82), rgba(10, 15, 29, 0.78));
      backdrop-filter: blur(24px);
      -webkit-backdrop-filter: blur(24px);
      border: 1px solid rgba(255, 255, 255, 0.09);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08), 0 20px 50px -22px rgba(0, 0, 0, 0.75);
    }

    .hero-glow {
      position: relative;
      overflow: hidden;
    }
    .hero-glow::before {
      content: '';
      position: absolute;
      top: -60px;
      left: -60px;
      width: 260px;
      height: 260px;
      background: radial-gradient(circle, rgba(var(--accent2-rgb), 0.28), transparent 70%);
      pointer-events: none;
      filter: blur(18px);
    }

    .accent-gradient {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
    }

    .accent-text {
      background: linear-gradient(135deg, #ffffff 0%, var(--accent) 45%, var(--accent-2) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .btn-accent {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #ffffff;
      box-shadow: 0 10px 28px -6px rgba(var(--accent-rgb), 0.55), inset 0 1px 0 rgba(255,255,255,0.25);
      transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s ease, opacity 0.2s ease;
    }
    .btn-accent::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(110deg, transparent 25%, rgba(255,255,255,0.22) 50%, transparent 75%);
      transform: translateX(120%);
      transition: transform 0.55s ease;
    }
    .btn-accent:hover:not(:disabled)::after {
      transform: translateX(-120%);
    }
    .btn-accent:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 16px 34px -6px rgba(var(--accent-rgb), 0.72), inset 0 1px 0 rgba(255,255,255,0.35);
    }
    .btn-accent:disabled {
      opacity: 0.55;
      cursor: not-allowed;
    }

    .card-hover {
      position: relative;
      overflow: hidden;
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.28s ease, box-shadow 0.28s ease;
    }
    .card-hover::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--accent), var(--accent-2), transparent);
      opacity: 0.35;
      transition: opacity 0.28s ease;
    }
    .card-hover:hover {
      transform: translateY(-6px);
      border-color: rgba(var(--accent-rgb), 0.55);
      box-shadow: 0 24px 48px -16px rgba(var(--accent-rgb), 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.14);
    }
    .card-hover:hover::before {
      opacity: 1;
    }

    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    @keyframes pulseGlow {
      0%, 100% { opacity: 0.7; }
      50% { opacity: 1; }
    }
    .live-dot {
      animation: pulseGlow 1.8s infinite ease-in-out;
    }

    body.light-mode {
      background-color: #f1f5f9;
      color: #0f172a;
    }
    body.light-mode .glass {
      background: rgba(255, 255, 255, 0.86);
      border-color: rgba(15, 23, 42, 0.09);
      box-shadow: 0 18px 40px -20px rgba(15, 23, 42, 0.16);
    }
    body.light-mode .text-white {
      color: #0f172a !important;
    }
    body.light-mode .btn-accent,
    body.light-mode .btn-accent *,
    body.light-mode .accent-gradient,
    body.light-mode .accent-gradient * {
      color: #ffffff !important;
    }
    body.light-mode .text-slate-300,
    body.light-mode .text-slate-200 {
      color: #334155 !important;
    }
    body.light-mode .text-slate-400 {
      color: #64748b !important;
    }
    body.light-mode .bg-white\/5 {
      background-color: rgba(15, 23, 42, 0.05) !important;
    }
    body.light-mode .bg-white\/10 {
      background-color: rgba(15, 23, 42, 0.08) !important;
    }
    body.light-mode .bg-slate-950\/60,
    body.light-mode .bg-slate-900\/90,
    body.light-mode .bg-slate-900 {
      background-color: rgba(241, 245, 249, 0.95) !important;
      color: #0f172a !important;
    }
    body.light-mode .border-white\/10,
    body.light-mode .border-white\/15,
    body.light-mode .border-white\/5 {
      border-color: rgba(15, 23, 42, 0.1) !important;
    }
    body.light-mode .accent-text {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
  </style>
</head>
<body class="antialiased selection:bg-blue-500/30 selection:text-white">
  <div class="ambient-bg" id="ambientBg"></div>

  <!-- Toast Container -->
  <div id="toastContainer" class="fixed top-4 left-4 z-50 flex flex-col gap-2 max-w-sm w-full pointer-events-none px-2"></div>

  <!-- Header / Navbar -->
  <header class="sticky top-0 z-40 glass border-b border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <button type="button" id="brandHomeBtn" class="flex items-center gap-2.5 text-right focus:outline-none group">
        <div class="w-10 h-10 rounded-xl accent-gradient flex items-center justify-center shadow-lg shrink-0 group-hover:scale-105 transition-transform">
          <i data-lucide="sparkles" class="w-5 h-5 text-white"></i>
        </div>
        <div>
          <span id="siteBrandName" class="text-lg sm:text-xl font-extrabold tracking-tight block leading-none">نوفا ستور</span>
          <span id="siteBrandSubtitle" class="text-[11px] text-slate-400 font-semibold hidden sm:block">متجر التطبيقات والألعاب الحديث</span>
        </div>
      </button>

      <div class="flex-1 max-w-md hidden md:block">
        <div class="relative">
          <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
          <input id="searchInputDesktop" type="text" placeholder="ابحث عن تطبيق أو لعبة..."
            class="w-full bg-white/5 border border-white/10 rounded-xl pr-10 pl-4 py-2 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-blue-400/60 transition-colors" />
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button type="button" id="darkModeToggleBtn" title="تبديل الوضع الداكن / الفاتح"
          class="p-2 rounded-xl bg-white/10 text-white hover:bg-white/15 transition-colors flex items-center justify-center">
          <i data-lucide="moon" class="w-4 h-4"></i>
        </button>
        <button type="button" id="navStoreBtn"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-bold bg-white/10 text-white hover:bg-white/15 transition-colors flex items-center gap-1.5">
          <i data-lucide="store" class="w-4 h-4"></i>
          <span>المتجر</span>
        </button>
        <button type="button" id="navAdminBtn"
          class="hidden px-3 py-2 rounded-xl text-xs sm:text-sm font-bold btn-accent items-center gap-1.5">
          <i data-lucide="shield-check" class="w-4 h-4"></i>
          <span>لوحة الإدارة</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- ==================== STOREFRONT VIEW ==================== -->
    <section id="storeView" class="space-y-7">
      <!-- Hero Section -->
      <div class="hero-glow rounded-3xl glass p-6 sm:p-9 border border-white/15">
        <div class="relative z-10 flex flex-col lg:flex-row lg:items-center justify-between gap-7">
          <div class="space-y-3.5 max-w-2xl">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/5 border border-white/15 text-xs font-extrabold text-slate-100 shadow-inner">
              <span class="w-2.5 h-2.5 rounded-full accent-gradient live-dot"></span>
              <span id="siteHeroBadge">الإصدار الأسطوري • سرعة وأناقة فائقة</span>
            </div>
            <h1 id="siteHeroTitle" class="text-3xl sm:text-5xl font-black leading-tight tracking-tight">
              اكتشف وحمّل أقوى <span class="accent-text">التطبيقات والألعاب</span>
            </h1>
            <p class="text-sm sm:text-base text-slate-300 leading-relaxed">
              تجربة متجر حديثة بروابط تحميل مباشرة، تصنيفات مخصصة، وإصدارات مجدولة بالثواني والدقائق مع تحكم إداري كامل.
            </p>
          </div>

          <div class="grid grid-cols-3 gap-3.5 shrink-0">
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4 text-center min-w-[98px] shadow-lg">
              <div class="w-8 h-8 rounded-xl bg-blue-500/15 text-blue-400 flex items-center justify-center mx-auto mb-2">
                <i data-lucide="layers" class="w-4 h-4"></i>
              </div>
              <div id="heroTotalApps" class="text-xl sm:text-2xl font-black text-white">0</div>
              <div class="text-[11px] text-slate-400 font-bold mt-0.5">تطبيق ولعبة</div>
            </div>
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4 text-center min-w-[98px] shadow-lg">
              <div class="w-8 h-8 rounded-xl bg-purple-500/15 text-purple-400 flex items-center justify-center mx-auto mb-2">
                <i data-lucide="trending-up" class="w-4 h-4"></i>
              </div>
              <div id="heroTotalDownloads" class="text-xl sm:text-2xl font-black accent-text">0</div>
              <div class="text-[11px] text-slate-400 font-bold mt-0.5">إجمالي التحميلات</div>
            </div>
            <div class="rounded-2xl bg-slate-950/60 border border-white/10 p-4 text-center min-w-[98px] shadow-lg">
              <div class="w-8 h-8 rounded-xl bg-emerald-500/15 text-emerald-400 flex items-center justify-center mx-auto mb-2">
                <i data-lucide="grid" class="w-4 h-4"></i>
              </div>
              <div id="heroTotalSections" class="text-xl sm:text-2xl font-black text-white">0</div>
              <div class="text-[11px] text-slate-400 font-bold mt-0.5">أقسام متاحة</div>
            </div>
          </div>
        </div>

        <!-- Mobile Search -->
        <div class="mt-5 md:hidden">
          <div class="relative">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
            <input id="searchInputMobile" type="text" placeholder="ابحث عن تطبيق أو لعبة..."
              class="w-full bg-white/5 border border-white/10 rounded-xl pr-10 pl-4 py-2.5 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-blue-400/60" />
          </div>
        </div>
      </div>

      <!-- Dynamic Sections Filter Bar -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div id="categoryTabs" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1"></div>

        <div class="flex items-center gap-2 shrink-0">
          <label for="sortSelect" class="text-xs text-slate-400 font-semibold">ترتيب:</label>
          <select id="sortSelect" class="bg-slate-900/90 border border-white/10 rounded-xl px-3 py-2 text-xs sm:text-sm text-white focus:outline-none">
            <option value="newest">الأحدث نشراً</option>
            <option value="downloads">الأكثر تحميلاً</option>
            <option value="name">حسب الاسم</option>
          </select>
        </div>
      </div>

      <!-- Apps & Games Grid -->
      <div id="appsGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>

      <!-- Empty State -->
      <div id="emptyStoreState" class="hidden rounded-3xl glass p-12 text-center space-y-3">
        <div class="w-14 h-14 rounded-2xl bg-white/5 mx-auto flex items-center justify-center">
          <i data-lucide="package-search" class="w-7 h-7 text-slate-400"></i>
        </div>
        <h3 class="text-lg font-bold text-white">لا توجد نتائج مطابقة</h3>
        <p class="text-sm text-slate-400">جرّب تغيير كلمة البحث أو اختيار قسم آخر.</p>
      </div>
    </section>

    <!-- ==================== ADMIN PANEL VIEW ==================== -->
    <section id="adminView" class="hidden space-y-6">
      <!-- Admin Header -->
      <div class="glass rounded-3xl p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4 border border-white/10">
        <div class="flex items-center gap-3">
          <div class="w-11 h-11 rounded-2xl accent-gradient flex items-center justify-center shrink-0">
            <i data-lucide="layout-dashboard" class="w-6 h-6 text-white"></i>
          </div>
          <div>
            <h2 class="text-xl sm:text-2xl font-black text-white">لوحة التحكم والإدارة</h2>
            <p class="text-xs sm:text-sm text-slate-400">إدارة النشر، التوقيت، الأقفال، الأقسام، الألوان وإحصائيات التحميل</p>
          </div>
        </div>
        <div class="flex items-center gap-2">
          <button type="button" id="adminBackToStoreBtn" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs sm:text-sm font-bold text-white transition-colors flex items-center gap-1.5">
            <i data-lucide="eye" class="w-4 h-4"></i>
            <span>عرض المتجر</span>
          </button>
          <button type="button" id="adminLockBtn" class="px-3.5 py-2 rounded-xl bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/30 text-xs sm:text-sm font-bold text-rose-300 transition-colors flex items-center gap-1.5">
            <i data-lucide="lock" class="w-4 h-4"></i>
            <span>قفل الإدارة</span>
          </button>
        </div>
      </div>

      <!-- Admin Sub-Navigation Tabs -->
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1">
        <button type="button" data-admin-tab="manage" class="admin-tab-btn px-4 py-2.5 rounded-xl text-sm font-bold flex items-center gap-2 shrink-0 transition-all">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          <span>نشر وإدارة التطبيقات</span>
        </button>
        <button type="button" data-admin-tab="rankings" class="admin-tab-btn px-4 py-2.5 rounded-xl text-sm font-bold flex items-center gap-2 shrink-0 transition-all">
          <i data-lucide="trophy" class="w-4 h-4"></i>
          <span>ترتيب التحميلات</span>
        </button>
        <button type="button" data-admin-tab="settings" class="admin-tab-btn px-4 py-2.5 rounded-xl text-sm font-bold flex items-center gap-2 shrink-0 transition-all">
          <i data-lucide="settings" class="w-4 h-4"></i>
          <span>الإعدادات والأقسام والألوان</span>
        </button>
      </div>

      <!-- TAB 1: MANAGE & PUBLISH APPS -->
      <div id="adminTabManage" class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Form Column -->
        <div class="lg:col-span-5">
          <div class="glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
            <div class="flex items-center justify-between">
              <h3 id="formTitle" class="text-lg font-extrabold text-white flex items-center gap-2">
                <i data-lucide="upload-cloud" class="w-5 h-5 text-blue-400"></i>
                <span>نشر تطبيق أو لعبة جديدة</span>
              </h3>
              <button type="button" id="cancelEditBtn" class="hidden text-xs font-bold text-slate-400 hover:text-white px-2.5 py-1 rounded-lg bg-white/5">
                إلغاء التعديل
              </button>
            </div>

            <form id="appForm" class="space-y-3.5">
              <input type="hidden" id="editAppId" value="" />

              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">اسم التطبيق أو اللعبة *</label>
                <input id="appName" type="text" required placeholder="مثال: محرر الصور الاحترافي أو لعبة سباق"
                  class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400" />
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-300 mb-1">القسم *</label>
                  <select id="appCategory" required class="w-full bg-slate-900 border border-white/10 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400"></select>
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-300 mb-1">الإصدار والحجم</label>
                  <input id="appVersion" type="text" placeholder="v2.1 • 45 MB"
                    class="w-full bg-white/5 border border-white/10 rounded-xl px-3 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400" />
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">رابط التحميل المباشر *</label>
                <input id="appDownloadUrl" type="url" required placeholder="https://example.com/app.apk" dir="ltr"
                  class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400 text-left" />
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">صورة التطبيق (من جهازك)</label>
                <div class="flex items-center gap-3">
                  <div id="imagePreviewBox" class="w-16 h-16 rounded-2xl bg-white/5 border border-white/10 flex items-center justify-center overflow-hidden shrink-0">
                    <i data-lucide="image" class="w-6 h-6 text-slate-500"></i>
                  </div>
                  <div class="flex-1 space-y-1.5">
                    <label class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-bold text-white cursor-pointer transition-colors">
                      <i data-lucide="folder-open" class="w-4 h-4"></i>
                      <span>اختر صورة من الجهاز</span>
                      <input id="appImageFile" type="file" accept="image/*" class="hidden" />
                    </label>
                    <button type="button" id="clearImageBtn" class="hidden text-[11px] text-rose-400 hover:underline block">إزالة الصورة</button>
                    <p class="text-[11px] text-slate-400">يتم حفظ الصورة تلقائياً داخل المتجر.</p>
                  </div>
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">حجم وشكل الصورة في البطاقة</label>
                <select id="appImageSize" class="w-full bg-slate-900 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400">
                  <option value="banner">عريض / بانر (16:9)</option>
                  <option value="mobile">متوسط / جوال (4:3)</option>
                  <option value="square">مربع / أيقونة (1:1)</option>
                  <option value="tall">طولي / بوستر (3:4)</option>
                </select>
              </div>

              <div>
                <div class="flex items-center justify-between mb-1.5">
                  <label class="text-xs font-bold text-slate-300">لقطات الشاشة (حتى 6 صور قبل النشر)</label>
                  <span id="screenshotsCountBadge" class="text-[11px] font-bold text-blue-400">0 / 6</span>
                </div>
                <div class="space-y-2.5">
                  <label class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-xs font-bold text-white cursor-pointer transition-colors">
                    <i data-lucide="images" class="w-4 h-4"></i>
                    <span>إضافة لقطات شاشة (من الجهاز)</span>
                    <input id="appScreenshotsInput" type="file" accept="image/*" multiple class="hidden" />
                  </label>
                  <div id="screenshotsPreviewGrid" class="grid grid-cols-3 sm:grid-cols-6 gap-2"></div>
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">توقيت فتح التحميل قبل النشر (بالدقائق والثواني)</label>
                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <input id="appScheduleMinutes" type="number" min="0" placeholder="الدقائق (مثلاً 2)"
                      class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400" />
                    <span class="text-[10px] text-slate-400 mt-0.5 block">دقيقة</span>
                  </div>
                  <div>
                    <input id="appScheduleSeconds" type="number" min="0" max="59" placeholder="الثواني (مثلاً 30)"
                      class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400" />
                    <span class="text-[10px] text-slate-400 mt-0.5 block">ثانية</span>
                  </div>
                </div>
                <p class="text-[11px] text-slate-400 mt-1">اتركهما 0 أو فارغين للنشر الفوري، أو حدد الدقائق والثواني ليظهر بعداد تنازلي.</p>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">وصف التطبيق</label>
                <textarea id="appDescription" rows="2" placeholder="اكتب نبذة مختصرة عن مميزات التطبيق أو اللعبة..."
                  class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400"></textarea>
              </div>

              <label class="flex items-center justify-between p-3 rounded-xl bg-white/5 border border-white/10 cursor-pointer">
                <div class="flex items-center gap-2">
                  <i data-lucide="lock" class="w-4 h-4 text-amber-400"></i>
                  <span class="text-xs sm:text-sm font-bold text-slate-200">قفل التحميل مؤقتاً عند النشر</span>
                </div>
                <input id="appLocked" type="checkbox" class="w-4 h-4 accent-blue-500 rounded" />
              </label>

              <button type="submit" id="saveAppBtn" class="w-full py-3 rounded-xl btn-accent font-extrabold text-sm flex items-center justify-center gap-2">
                <i data-lucide="check-circle" class="w-4 h-4"></i>
                <span id="saveAppBtnText">نشر في المتجر الآن</span>
              </button>
            </form>
          </div>
        </div>

        <!-- Apps List Column -->
        <div class="lg:col-span-7 space-y-4">
          <div class="glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <h3 class="text-lg font-extrabold text-white">التطبيقات والألعاب المنشورة (<span id="adminAppsCount">0</span>)</h3>
              <input id="adminSearchInput" type="text" placeholder="بحث سريع في الإدارة..."
                class="bg-white/5 border border-white/10 rounded-xl px-3.5 py-2 text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400" />
            </div>
            <div id="adminAppsList" class="space-y-3 max-h-[680px] overflow-y-auto pr-1"></div>
          </div>
        </div>
      </div>

      <!-- TAB 2: DOWNLOAD RANKINGS -->
      <div id="adminTabRankings" class="hidden space-y-6">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="glass rounded-2xl p-4 border border-white/10">
            <div class="text-xs text-slate-400 font-bold">إجمالي التحميلات</div>
            <div id="statTotalDownloads" class="text-2xl sm:text-3xl font-black accent-text mt-1">0</div>
          </div>
          <div class="glass rounded-2xl p-4 border border-white/10">
            <div class="text-xs text-slate-400 font-bold">التطبيقات المتاحة</div>
            <div id="statActiveApps" class="text-2xl sm:text-3xl font-black text-emerald-400 mt-1">0</div>
          </div>
          <div class="glass rounded-2xl p-4 border border-white/10">
            <div class="text-xs text-slate-400 font-bold">المقفلة من الإدارة</div>
            <div id="statLockedApps" class="text-2xl sm:text-3xl font-black text-rose-400 mt-1">0</div>
          </div>
          <div class="glass rounded-2xl p-4 border border-white/10">
            <div class="text-xs text-slate-400 font-bold">المجدولة (قريباً)</div>
            <div id="statScheduledApps" class="text-2xl sm:text-3xl font-black text-amber-400 mt-1">0</div>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div class="lg:col-span-7 glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
            <div class="flex items-center justify-between gap-2">
              <h3 class="text-lg font-extrabold text-white flex items-center gap-2">
                <i data-lucide="award" class="w-5 h-5 text-amber-400"></i>
                <span>ترتيب الأكثر تحميلاً (عدد الأشخاص)</span>
              </h3>
              <select id="rankingFilterSelect" class="bg-slate-900 border border-white/10 rounded-xl px-3 py-1.5 text-xs text-white focus:outline-none"></select>
            </div>
            <div id="rankingList" class="space-y-3"></div>
          </div>

          <div class="lg:col-span-5 glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
            <h3 class="text-lg font-extrabold text-white">مخطط التحميلات</h3>
            <div class="relative h-72">
              <canvas id="downloadsChart"></canvas>
            </div>
          </div>
        </div>
      </div>

      <!-- TAB 3: SETTINGS (SITE UPDATE, SECTIONS, COLORS, PASSWORD) -->
      <div id="adminTabSettings" class="hidden grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Site Update & Legendary Identity -->
        <div class="glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
          <h3 class="text-lg font-extrabold text-white flex items-center gap-2">
            <i data-lucide="sparkles" class="w-5 h-5 text-cyan-400"></i>
            <span>تحديث الموقع والإصدار الأسطوري</span>
          </h3>
          <p class="text-xs text-slate-400">حدّث اسم المتجر، شارة الإصدار، والعنوان الرئيسي للموقع مباشرة.</p>

          <form id="siteUpdateForm" class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">اسم الموقع</label>
              <input id="siteNameInput" type="text" required placeholder="مثال: نوفا ستور"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">الوصف المختصر أسفل الاسم</label>
              <input id="siteSubtitleInput" type="text" placeholder="متجر التطبيقات والألعاب الحديث"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">شارة الإصدار (تظهر في أعلى الواجهة)</label>
              <input id="siteBadgeInput" type="text" placeholder="الإصدار الأسطوري • v3.0"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">العنوان الرئيسي في الواجهة</label>
              <input id="siteHeroTitleInput" type="text" required placeholder="اكتشف وحمّل أقوى التطبيقات والألعاب"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <button type="submit" class="w-full py-2.5 rounded-xl btn-accent text-sm font-extrabold flex items-center justify-center gap-2">
              <i data-lucide="refresh-cw" class="w-4 h-4"></i>
              <span>تحديث الموقع الآن</span>
            </button>
          </form>
        </div>
        <!-- Custom Sections -->
        <div class="glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
          <h3 class="text-lg font-extrabold text-white flex items-center gap-2">
            <i data-lucide="folder-plus" class="w-5 h-5 text-blue-400"></i>
            <span>إضافة الأقسام المخصصة</span>
          </h3>
          <p class="text-xs text-slate-400">أضف أي قسم تريده وسيظهر فوراً في المتجر وفي قائمة النشر.</p>

          <form id="addSectionForm" class="flex gap-2">
            <input id="newSectionName" type="text" required placeholder="اكتب اسم القسم..."
              class="flex-1 bg-white/5 border border-white/10 rounded-xl px-3.5 py-2 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400" />
            <button type="submit" class="px-4 py-2 rounded-xl btn-accent text-sm font-bold shrink-0">إضافة</button>
          </form>

          <div id="sectionsList" class="space-y-2 max-h-72 overflow-y-auto pr-1"></div>
        </div>

        <!-- Theme & Auto Color Settings -->
        <div class="glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
          <h3 class="text-lg font-extrabold text-white flex items-center gap-2">
            <i data-lucide="palette" class="w-5 h-5 text-purple-400"></i>
            <span>ألوان الموقع والمظهر</span>
          </h3>

          <label class="flex items-center justify-between p-3.5 rounded-2xl bg-white/5 border border-white/10 cursor-pointer">
            <div>
              <div class="text-sm font-bold text-white">تغيير الألوان تلقائياً</div>
              <div class="text-[11px] text-slate-400">تبديل ألوان المتجر تلقائياً بشكل مستمر</div>
            </div>
            <input id="autoColorToggle" type="checkbox" class="w-5 h-5 accent-blue-500 rounded" />
          </label>

          <div class="space-y-3">
            <div class="text-xs font-bold text-slate-300">اختيار يدوي للألوان:</div>
            <div class="grid grid-cols-2 gap-3">
              <div class="p-3 rounded-xl bg-white/5 border border-white/10 flex items-center justify-between">
                <span class="text-xs font-bold">اللون الأساسي</span>
                <input id="primaryColorPicker" type="color" class="w-9 h-8 rounded cursor-pointer bg-transparent border-0" />
              </div>
              <div class="p-3 rounded-xl bg-white/5 border border-white/10 flex items-center justify-between">
                <span class="text-xs font-bold">اللون الثانوي</span>
                <input id="secondaryColorPicker" type="color" class="w-9 h-8 rounded cursor-pointer bg-transparent border-0" />
              </div>
            </div>
          </div>

          <div class="space-y-2">
            <div class="text-xs font-bold text-slate-300">ثيمات جاهزة سريعة:</div>
            <div class="grid grid-cols-2 gap-2" id="themePresetsGrid"></div>
          </div>
        </div>

        <!-- Change Admin Password -->
        <div class="glass rounded-3xl p-5 sm:p-6 border border-white/10 space-y-4">
          <h3 class="text-lg font-extrabold text-white flex items-center gap-2">
            <i data-lucide="key-round" class="w-5 h-5 text-amber-400"></i>
            <span>تغيير رمز لوحة الإدارة</span>
          </h3>
          <p class="text-xs text-slate-400">الرمز سري ومحمي ولا يظهر لأي زائر في الموقع.</p>

          <form id="changePasswordForm" class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">الرمز الحالي</label>
              <input id="currentPwdInput" type="password" required placeholder="••••••••"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">الرمز الجديد</label>
              <input id="newPwdInput" type="password" required minlength="4" placeholder="أدخل الرمز الجديد"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">تأكيد الرمز الجديد</label>
              <input id="confirmPwdInput" type="password" required minlength="4" placeholder="أعد كتابة الرمز الجديد"
                class="w-full bg-white/5 border border-white/10 rounded-xl px-3.5 py-2.5 text-sm text-white focus:outline-none focus:border-blue-400" />
            </div>
            <button type="submit" class="w-full py-2.5 rounded-xl btn-accent text-sm font-extrabold">حفظ الرمز الجديد</button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== ADMIN LOGIN MODAL ==================== -->
  <div id="loginModal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-md flex items-center justify-center p-4">
    <div class="glass rounded-3xl max-w-md w-full p-6 sm:p-7 border border-white/15 space-y-5 shadow-2xl">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-10 h-10 rounded-xl accent-gradient flex items-center justify-center">
            <i data-lucide="shield-alert" class="w-5 h-5 text-white"></i>
          </div>
          <div>
            <h3 class="text-lg font-black text-white">دخول لوحة الإدارة</h3>
            <p class="text-xs text-slate-400">منطقة محمية — أدخل الرمز السري للمتابعة</p>
          </div>
        </div>
        <button type="button" id="closeLoginModalBtn" class="p-2 rounded-xl bg-white/5 hover:bg-white/10 text-slate-400 hover:text-white">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <form id="loginForm" class="space-y-4">
        <div class="relative">
          <input id="adminPasswordInput" type="password" required autocomplete="off" placeholder="أدخل رمز الإدارة..."
            class="w-full bg-white/5 border border-white/15 rounded-xl px-4 py-3 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-blue-400 pl-11" />
          <button type="button" id="togglePwdVisibilityBtn" class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white">
            <i data-lucide="eye" class="w-4 h-4"></i>
          </button>
        </div>
        <p id="loginErrorMsg" class="hidden text-xs font-bold text-rose-400"></p>
        <button type="submit" class="w-full py-3 rounded-xl btn-accent font-extrabold text-sm">فتح لوحة الإدارة</button>
      </form>
    </div>
  </div>

  <!-- ==================== APP DETAILS MODAL ==================== -->
  <div id="detailsModal" class="hidden fixed inset-0 z-50 bg-black/75 backdrop-blur-md flex items-center justify-center p-4">
    <div class="glass rounded-3xl max-w-lg w-full max-h-[90vh] overflow-y-auto p-6 border border-white/15 space-y-5 shadow-2xl">
      <div class="flex items-start justify-between gap-3">
        <div class="flex items-center gap-4">
          <div id="modalAppIcon" class="w-16 h-16 rounded-2xl overflow-hidden bg-white/10 flex items-center justify-center shrink-0"></div>
          <div>
            <span id="modalAppCategory" class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-white/10 text-slate-200 mb-1"></span>
            <h3 id="modalAppName" class="text-xl font-black text-white"></h3>
            <p id="modalAppMeta" class="text-xs text-slate-400 mt-0.5"></p>
          </div>
        </div>
        <button type="button" id="closeDetailsModalBtn" class="p-2 rounded-xl bg-white/5 hover:bg-white/10 text-slate-400 hover:text-white">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <p id="modalAppDesc" class="text-sm text-slate-300 leading-relaxed bg-white/5 rounded-2xl p-4 border border-white/5"></p>

      <div id="modalScreenshotsSection" class="hidden space-y-2">
        <div class="text-xs font-bold text-slate-400">لقطات الشاشة</div>
        <div id="modalScreenshotsGallery" class="flex gap-2.5 overflow-x-auto no-scrollbar pb-1"></div>
      </div>

      <div id="modalStatusBanner" class="hidden rounded-2xl p-3.5 text-xs font-bold flex items-center gap-2"></div>

      <div class="flex items-center justify-between pt-2">
        <div class="text-xs text-slate-400">
          عدد التحميلات: <span id="modalAppDownloads" class="text-white font-black text-sm">0</span>
        </div>
        <button type="button" id="modalDownloadBtn" class="px-6 py-3 rounded-xl btn-accent font-extrabold text-sm flex items-center gap-2">
          <i data-lucide="download" class="w-4 h-4"></i>
          <span>تحميل</span>
        </button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      const STORAGE_KEY = 'nova_store_state_v2';
      const DEFAULT_PASS = '07715aass';

      const THEME_PRESETS = [
        { name: 'سايبر أزرق', primary: '#3b82f6', secondary: '#8b5cf6' },
        { name: 'زمردي نيون', primary: '#10b981', secondary: '#06b6d4' },
        { name: 'ملكي ذهبي', primary: '#f59e0b', secondary: '#ef4444' },
        { name: 'قرمزي أسطوري', primary: '#ec4899', secondary: '#8b5cf6' },
        { name: 'شفق بنفسجي', primary: '#a855f7', secondary: '#ec4899' },
        { name: 'نيون كهربائي', primary: '#06b6d4', secondary: '#3b82f6' }
      ];

      const defaultState = {
        adminPassword: DEFAULT_PASS,
        siteInfo: {
          name: 'نوفا ستور',
          subtitle: 'متجر التطبيقات والألعاب الحديث',
          badge: 'الإصدار الأسطوري • سرعة وأناقة فائقة',
          heroTitle: 'اكتشف وحمّل أقوى التطبيقات والألعاب'
        },
        sections: ['تطبيقات', 'ألعاب', 'أدوات ذكية', 'برامج تصميم'],
        favorites: [],
        theme: {
          primary: '#3b82f6',
          secondary: '#8b5cf6',
          autoChange: false,
          darkMode: true
        },
        apps: [
          {
            id: 'app_1',
            name: 'نوفا لانشر برو',
            category: 'تطبيقات',
            version: 'v4.2 • 28 MB',
            description: 'واجهة سريعة وخفيفة لتخصيص هاتفك بأحدث الأيقونات والتأثيرات السلسة.',
            downloadUrl: 'https://example.com/nova-launcher',
            image: '',
            iconColor: 'from-blue-500 to-indigo-600',
            downloads: 1420,
            locked: false,
            publishAt: '',
            createdAt: Date.now() - 86400000 * 3
          },
          {
            id: 'app_2',
            name: 'أساطير السرعة 3D',
            category: 'ألعاب',
            version: 'v1.9 • 185 MB',
            description: 'لعبة سباقات سيارات عالية الدقة مع أطوار تنافسية أونلاين وسيارات قابلة للتعديل.',
            downloadUrl: 'https://example.com/speed-legends',
            image: '',
            iconColor: 'from-rose-500 to-orange-500',
            downloads: 2890,
            locked: false,
            publishAt: '',
            createdAt: Date.now() - 86400000 * 2
          },
          {
            id: 'app_3',
            name: 'محرر الفيديو الذكي',
            category: 'برامج تصميم',
            version: 'v3.0 • 92 MB',
            description: 'مونتاج احترافي بالذكاء الاصطناعي مع فلاتر سينمائية وتصدير بدقة 4K.',
            downloadUrl: 'https://example.com/smart-editor',
            image: '',
            iconColor: 'from-emerald-500 to-teal-600',
            downloads: 945,
            locked: false,
            publishAt: '',
            createdAt: Date.now() - 86400000
          }
        ]
      };

      let state = loadState();
      let isAdminAuthenticated = false;
      let activeView = 'store'; // 'store' | 'admin'
      let activeAdminTab = 'manage'; // 'manage' | 'rankings' | 'settings'
      let activeCategory = 'الكل';
      let searchQuery = '';
      let adminSearchQuery = '';
      let sortBy = 'newest';
      let rankingFilter = 'الكل';
      let uploadedImageDataUrl = '';
      let uploadedScreenshots = [];
      let autoColorTimer = null;
      let countdownTimer = null;
      let downloadsChartInstance = null;
      let currentModalAppId = null;

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return structuredClone(defaultState);
          const parsed = JSON.parse(raw);
          return {
            adminPassword: parsed.adminPassword || DEFAULT_PASS,
            siteInfo: {
              name: parsed.siteInfo?.name || defaultState.siteInfo.name,
              subtitle: parsed.siteInfo?.subtitle || defaultState.siteInfo.subtitle,
              badge: parsed.siteInfo?.badge || defaultState.siteInfo.badge,
              heroTitle: parsed.siteInfo?.heroTitle || defaultState.siteInfo.heroTitle
            },
            sections: Array.isArray(parsed.sections) && parsed.sections.length ? parsed.sections : [...defaultState.sections],
            favorites: Array.isArray(parsed.favorites) ? parsed.favorites : [],
            theme: {
              primary: parsed.theme?.primary || '#3b82f6',
              secondary: parsed.theme?.secondary || '#8b5cf6',
              autoChange: Boolean(parsed.theme?.autoChange),
              darkMode: parsed.theme?.darkMode !== undefined ? Boolean(parsed.theme.darkMode) : true
            },
            apps: Array.isArray(parsed.apps) ? parsed.apps : [...defaultState.apps]
          };
        } catch (e) {
          return structuredClone(defaultState);
        }
      }

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (e) {
          showToast('تنبيه: مساحة التخزين ممتلئة، جرّب استخدام صورة أصغر.', 'error');
        }
      }

      function hexToRgb(hex) {
        const clean = hex.replace('#', '');
        const bigint = parseInt(clean.length === 3 ? clean.split('').map(c => c + c).join('') : clean, 16);
        return `${(bigint >> 16) & 255}, ${(bigint >> 8) & 255}, ${bigint & 255}`;
      }

      function applyTheme(primary, secondary) {
        const root = document.documentElement;
        root.style.setProperty('--accent', primary);
        root.style.setProperty('--accent-2', secondary);
        root.style.setProperty('--accent-rgb', hexToRgb(primary));
        root.style.setProperty('--accent2-rgb', hexToRgb(secondary));
      }

      function syncAutoColorLoop() {
        if (autoColorTimer) {
          clearInterval(autoColorTimer);
          autoColorTimer = null;
        }
        if (state.theme.autoChange) {
          let idx = 0;
          autoColorTimer = setInterval(() => {
            idx = (idx + 1) % THEME_PRESETS.length;
            const preset = THEME_PRESETS[idx];
            applyTheme(preset.primary, preset.secondary);
          }, 3500);
        } else {
          applyTheme(state.theme.primary, state.theme.secondary);
        }
      }

      function showToast(message, type = 'success') {
        const container = document.getElementById('toastContainer');
        const el = document.createElement('div');
        const colors = type === 'error'
          ? 'bg-rose-950/90 border-rose-500/40 text-rose-200'
          : type === 'warning'
            ? 'bg-amber-950/90 border-amber-500/40 text-amber-200'
            : 'bg-slate-900/95 border-emerald-500/40 text-emerald-200';
        el.className = `pointer-events-auto rounded-2xl border px-4 py-3 text-xs sm:text-sm font-bold shadow-xl backdrop-blur-md transition-all duration-300 ${colors}`;
        el.textContent = message;
        container.appendChild(el);
        setTimeout(() => {
          el.style.opacity = '0';
          el.style.transform = 'translateY(-6px)';
          setTimeout(() => el.remove(), 300);
        }, 3200);
      }

      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function getAppStatus(app) {
        if (app.locked) {
          return { state: 'locked', label: 'مقفل من الإدارة', remainingMs: 0 };
        }
        if (app.publishAt) {
          const target = typeof app.publishAt === 'number' ? app.publishAt : new Date(app.publishAt).getTime();
          const now = Date.now();
          if (!Number.isNaN(target) && target > now) {
            return { state: 'scheduled', label: 'قريباً', remainingMs: target - now };
          }
        }
        return { state: 'ready', label: 'متاح للتحميل', remainingMs: 0 };
      }

      function formatRemaining(ms) {
        const totalSec = Math.max(0, Math.floor(ms / 1000));
        const d = Math.floor(totalSec / 86400);
        const h = Math.floor((totalSec % 86400) / 3600);
        const m = Math.floor((totalSec % 3600) / 60);
        const s = totalSec % 60;
        if (d > 0) return `${d}ي ${h}س ${m}د`;
        if (h > 0) return `${h}س ${m}د ${s}ث`;
        return `${m}د ${s}ث`;
      }

      function renderAppIcon(app, sizeClass = 'w-16 h-16') {
        if (app.image) {
          return `<img src="${app.image}" alt="${escapeHtml(app.name)}" class="${sizeClass} object-cover rounded-2xl border border-white/10" />`;
        }
        const grad = app.iconColor || 'from-blue-500 to-purple-600';
        const letter = escapeHtml((app.name || 'A').trim().charAt(0));
        return `<div class="${sizeClass} rounded-2xl bg-gradient-to-br ${grad} flex items-center justify-center text-white font-black text-2xl shadow-lg">${letter}</div>`;
      }

      function switchView(view) {
        if (view === 'admin' && !isAdminAuthenticated) {
          openLoginModal();
          return;
        }
        activeView = view;
        document.getElementById('storeView').classList.toggle('hidden', view !== 'store');
        document.getElementById('adminView').classList.toggle('hidden', view !== 'admin');
        if (view === 'store') {
          renderStore();
        } else {
          renderAdmin();
        }
        lucide.createIcons();
      }

      function switchAdminTab(tab) {
        activeAdminTab = tab;
        document.getElementById('adminTabManage').classList.toggle('hidden', tab !== 'manage');
        document.getElementById('adminTabRankings').classList.toggle('hidden', tab !== 'rankings');
        document.getElementById('adminTabSettings').classList.toggle('hidden', tab !== 'settings');

        document.querySelectorAll('.admin-tab-btn').forEach(btn => {
          const isActive = btn.dataset.adminTab === tab;
          btn.className = `admin-tab-btn px-4 py-2.5 rounded-xl text-sm font-bold flex items-center gap-2 shrink-0 transition-all ${
            isActive ? 'btn-accent' : 'bg-white/5 text-slate-300 hover:bg-white/10'
          }`;
        });

        if (tab === 'rankings') renderRankings();
        if (tab === 'settings') renderSettings();
        lucide.createIcons();
      }

      function applySiteInfo() {
        const info = state.siteInfo || defaultState.siteInfo;
        document.getElementById('siteBrandName').textContent = info.name;
        document.getElementById('siteBrandSubtitle').textContent = info.subtitle;
        document.getElementById('siteHeroBadge').textContent = info.badge;
        document.title = `${info.name} | ${info.subtitle}`;
        const words = (info.heroTitle || '').trim().split(' ');
        const titleEl = document.getElementById('siteHeroTitle');
        if (words.length > 2) {
          const head = escapeHtml(words.slice(0, -2).join(' '));
          const tail = escapeHtml(words.slice(-2).join(' '));
          titleEl.innerHTML = `${head} <span class="accent-text">${tail}</span>`;
        } else {
          titleEl.innerHTML = `<span class="accent-text">${escapeHtml(info.heroTitle)}</span>`;
        }
      }

      function renderStore() {
        applySiteInfo();
        const totalDownloads = state.apps.reduce((sum, a) => sum + (a.downloads || 0), 0);
        document.getElementById('heroTotalApps').textContent = state.apps.length.toLocaleString('en-US');
        document.getElementById('heroTotalDownloads').textContent = totalDownloads.toLocaleString('en-US');
        document.getElementById('heroTotalSections').textContent = state.sections.length.toLocaleString('en-US');

        // Category Tabs
        const tabsContainer = document.getElementById('categoryTabs');
        const allCategories = ['الكل', ...state.sections];
        tabsContainer.innerHTML = allCategories.map(cat => {
          const active = activeCategory === cat;
          return `<button type="button" data-cat="${escapeHtml(cat)}" class="cat-pill px-4 py-2 rounded-xl text-xs sm:text-sm font-bold shrink-0 transition-all ${
            active ? 'btn-accent' : 'bg-white/5 text-slate-300 hover:bg-white/10 border border-white/5'
          }">${escapeHtml(cat)}</button>`;
        }).join('');

        tabsContainer.querySelectorAll('.cat-pill').forEach(btn => {
          btn.addEventListener('click', () => {
            activeCategory = btn.dataset.cat;
            renderStore();
          });
        });

        // Filter & Sort Apps
        let filtered = state.apps.filter(app => {
          const matchCat = activeCategory === 'الكل' || app.category === activeCategory;
          const q = searchQuery.trim().toLowerCase();
          const matchSearch = !q || app.name.toLowerCase().includes(q) || (app.description || '').toLowerCase().includes(q) || app.category.toLowerCase().includes(q);
          return matchCat && matchSearch;
        });

        if (sortBy === 'downloads') {
          filtered.sort((a, b) => (b.downloads || 0) - (a.downloads || 0));
        } else if (sortBy === 'name') {
          filtered.sort((a, b) => a.name.localeCompare(b.name, 'ar'));
        } else {
          filtered.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        }

        const grid = document.getElementById('appsGrid');
        const emptyState = document.getElementById('emptyStoreState');

        if (!filtered.length) {
          grid.innerHTML = '';
          emptyState.classList.remove('hidden');
        } else {
          emptyState.classList.add('hidden');
          grid.innerHTML = filtered.map(app => {
            const status = getAppStatus(app);
            let badgeHtml = '';
            let actionBtnHtml = '';

            if (status.state === 'locked') {
              badgeHtml = `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-rose-600/90 text-white backdrop-blur-md flex items-center gap-1 shadow"><i data-lucide="lock" class="w-3 h-3"></i>مقفل</span>`;
              actionBtnHtml = `<button type="button" disabled class="flex-1 py-2.5 rounded-xl bg-white/5 text-slate-400 text-xs font-bold border border-white/10 cursor-not-allowed flex items-center justify-center gap-1.5"><i data-lucide="lock" class="w-3.5 h-3.5"></i>التحميل مقفل</button>`;
            } else if (status.state === 'scheduled') {
              badgeHtml = `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-500/90 text-slate-950 backdrop-blur-md flex items-center gap-1 shadow"><i data-lucide="clock" class="w-3 h-3"></i>قريباً</span>`;
              actionBtnHtml = `<button type="button" disabled class="flex-1 py-2.5 rounded-xl bg-amber-500/10 text-amber-300 text-xs font-bold border border-amber-500/20 cursor-not-allowed flex items-center justify-center gap-1.5"><i data-lucide="timer" class="w-3.5 h-3.5"></i><span class="countdown-label" data-app-id="${app.id}">${formatRemaining(status.remainingMs)}</span></button>`;
            } else {
              badgeHtml = '';
              actionBtnHtml = `<button type="button" data-download-id="${app.id}" class="download-trigger flex-1 py-2.5 rounded-xl btn-accent text-xs sm:text-sm font-extrabold flex items-center justify-center gap-1.5"><i data-lucide="download" class="w-4 h-4"></i>تحميل</button>`;
            }

            const sizeMap = { banner: 'h-28', mobile: 'h-24', square: 'h-24', tall: 'h-36' };
            const coverHeight = sizeMap[app.imageSize || 'banner'] || 'h-28';
            const isFav = (state.favorites || []).includes(app.id);
            const coverContent = app.image
              ? `<img src="${app.image}" alt="${escapeHtml(app.name)}" class="w-full ${coverHeight} object-cover" />`
              : `<div class="w-full ${coverHeight} bg-gradient-to-br ${app.iconColor || 'from-blue-600 to-purple-700'} flex items-center justify-center relative overflow-hidden">
                   <div class="w-16 h-16 rounded-2xl bg-black/25 backdrop-blur-md border border-white/20 flex items-center justify-center text-white font-black text-3xl shadow-2xl">${escapeHtml((app.name || 'A').trim().charAt(0))}</div>
                 </div>`;

            return `
              <article class="glass rounded-2xl overflow-hidden border border-white/10 card-hover flex flex-col justify-between cursor-pointer open-details-trigger" data-details-id="${app.id}">
                <div class="relative">
                  ${coverContent}
                  <div class="absolute inset-x-0 bottom-0 h-10 bg-gradient-to-t from-black/75 to-transparent pointer-events-none"></div>
                  <span class="absolute top-2 right-2 px-2 py-0.5 rounded-full text-[10px] font-bold bg-slate-950/75 text-white backdrop-blur-md border border-white/15">${escapeHtml(app.category)}</span>
                  <div class="absolute top-2 left-2 flex items-center gap-1">
                    ${badgeHtml}
                    <button type="button" data-fav-id="${app.id}" class="fav-trigger w-7 h-7 rounded-full bg-slate-950/70 backdrop-blur-md border border-white/15 flex items-center justify-center text-white hover:scale-110 transition-transform">
                      <i data-lucide="heart" class="w-3.5 h-3.5 ${isFav ? 'fill-rose-500 text-rose-500' : 'text-white'}"></i>
                    </button>
                  </div>
                  <div class="absolute bottom-2 left-2 px-2 py-0.5 rounded-md bg-amber-400 text-slate-950 text-[10px] font-black flex items-center gap-1 shadow">
                    <i data-lucide="download" class="w-2.5 h-2.5"></i>
                    <span>${(app.downloads || 0).toLocaleString('en-US')}</span>
                  </div>
                </div>

                <div class="p-3 sm:p-3.5 flex-1 flex flex-col justify-between gap-2.5">
                  <div class="space-y-1">
                    <div class="flex items-center justify-between gap-1.5">
                      <h3 class="font-extrabold text-xs sm:text-sm text-white truncate">${escapeHtml(app.name)}</h3>
                      <span class="text-[10px] font-bold px-1.5 py-0.5 rounded-md bg-white/10 text-slate-200 shrink-0">${escapeHtml(app.version || 'v1.0')}</span>
                    </div>
                    <p class="text-[11px] text-slate-300 line-clamp-2 leading-snug">${escapeHtml(app.description || 'تطبيق مميز جاهز للتحميل.')}</p>
                  </div>

                  <div class="flex items-center gap-1.5 pt-0.5">
                    ${actionBtnHtml}
                    <button type="button" data-share-id="${app.id}" title="مشاركة" class="share-trigger w-8 h-8 rounded-xl bg-white/10 hover:bg-white/15 border border-white/10 flex items-center justify-center text-slate-200 shrink-0 transition-colors">
                      <i data-lucide="share-2" class="w-3.5 h-3.5"></i>
                    </button>
                  </div>
                </div>
              </article>
            `;
          }).join('');

          grid.querySelectorAll('.download-trigger').forEach(btn => {
            btn.addEventListener('click', (e) => {
              e.stopPropagation();
              openDetailsModal(btn.dataset.downloadId);
            });
          });
          grid.querySelectorAll('.fav-trigger').forEach(btn => {
            btn.addEventListener('click', (e) => {
              e.stopPropagation();
              const id = btn.dataset.favId;
              state.favorites = state.favorites || [];
              if (state.favorites.includes(id)) {
                state.favorites = state.favorites.filter(f => f !== id);
              } else {
                state.favorites.push(id);
              }
              saveState();
              renderStore();
            });
          });
          grid.querySelectorAll('.share-trigger').forEach(btn => {
            btn.addEventListener('click', (e) => {
              e.stopPropagation();
              const app = state.apps.find(a => a.id === btn.dataset.shareId);
              if (!app) return;
              const text = `${app.name} - ${app.downloadUrl || ''}`;
              try {
                if (navigator.clipboard && navigator.clipboard.writeText) {
                  navigator.clipboard.writeText(text);
                } else {
                  const ta = document.createElement('textarea');
                  ta.value = text;
                  document.body.appendChild(ta);
                  ta.select();
                  document.execCommand('copy');
                  ta.remove();
                }
                showToast(`تم نسخ رابط "${app.name}" للمشاركة!`);
              } catch (err) {
                showToast('تم تجهيز الرابط للمشاركة.');
              }
            });
          });
          grid.querySelectorAll('.open-details-trigger').forEach(el => {
            el.addEventListener('click', () => openDetailsModal(el.dataset.detailsId));
          });
        }
        lucide.createIcons();
      }

      function handleDownload(appId) {
        const app = state.apps.find(a => a.id === appId);
        if (!app) return;
        const status = getAppStatus(app);
        if (status.state === 'locked') {
          showToast('هذا التطبيق مقفل حالياً من الإدارة.', 'error');
          return;
        }
        if (status.state === 'scheduled') {
          showToast(`التحميل سيفتح خلال ${formatRemaining(status.remainingMs)}`, 'warning');
          return;
        }

        app.downloads = (app.downloads || 0) + 1;
        saveState();
        renderStore();
        if (activeView === 'admin' && activeAdminTab === 'rankings') renderRankings();
        if (currentModalAppId === appId) {
          document.getElementById('modalAppDownloads').textContent = app.downloads.toLocaleString('en-US');
        }

        showToast(`بدأ تحميل "${app.name}" بنجاح!`);
        if (app.downloadUrl) {
          window.open(app.downloadUrl, '_blank', 'noopener,noreferrer');
        }
      }

      function openDetailsModal(appId) {
        const app = state.apps.find(a => a.id === appId);
        if (!app) return;
        currentModalAppId = appId;
        const status = getAppStatus(app);

        document.getElementById('modalAppIcon').innerHTML = renderAppIcon(app, 'w-16 h-16');
        document.getElementById('modalAppCategory').textContent = app.category;
        document.getElementById('modalAppName').textContent = app.name;
        document.getElementById('modalAppMeta').textContent = app.version || 'v1.0';
        document.getElementById('modalAppDesc').textContent = app.description || 'لا يوجد وصف إضافي.';
        document.getElementById('modalAppDownloads').textContent = (app.downloads || 0).toLocaleString('en-US');

        const ssSection = document.getElementById('modalScreenshotsSection');
        const ssGallery = document.getElementById('modalScreenshotsGallery');
        const shots = Array.isArray(app.screenshots) ? app.screenshots : [];
        if (shots.length) {
          ssGallery.innerHTML = shots.map((src, idx) =>
            `<img src="${src}" data-zoom-ss="${idx}" alt="لقطة شاشة ${idx + 1}" class="h-36 w-auto rounded-2xl border border-white/15 object-cover shrink-0 shadow-lg cursor-zoom-in hover:scale-[1.03] transition-transform" />`
          ).join('');
          ssGallery.querySelectorAll('[data-zoom-ss]').forEach(img => {
            img.addEventListener('click', () => {
              const overlay = document.createElement('div');
              overlay.className = 'fixed inset-0 z-[60] bg-black/90 backdrop-blur-md flex items-center justify-center p-4 cursor-zoom-out';
              overlay.innerHTML = `<img src="${img.src}" class="max-w-full max-h-[88vh] rounded-2xl border border-white/20 shadow-2xl object-contain" alt="preview" />`;
              overlay.addEventListener('click', () => overlay.remove());
              document.body.appendChild(overlay);
            });
          });
          ssSection.classList.remove('hidden');
        } else {
          ssGallery.innerHTML = '';
          ssSection.classList.add('hidden');
        }

        const banner = document.getElementById('modalStatusBanner');
        const dlBtn = document.getElementById('modalDownloadBtn');

        if (status.state === 'locked') {
          banner.className = 'rounded-2xl p-3.5 text-xs font-bold flex items-center gap-2 bg-rose-500/15 text-rose-300 border border-rose-500/30';
          banner.innerHTML = '<i data-lucide="lock" class="w-4 h-4"></i><span>تم إيقاف وقفل التحميل لهذا التطبيق من لوحة الإدارة.</span>';
          banner.classList.remove('hidden');
          dlBtn.disabled = true;
        } else if (status.state === 'scheduled') {
          banner.className = 'rounded-2xl p-3.5 text-xs font-bold flex items-center gap-2 bg-amber-500/15 text-amber-300 border border-amber-500/30';
          banner.innerHTML = `<i data-lucide="clock" class="w-4 h-4"></i><span>مجدول للنشر: يفتح التحميل خلال ${formatRemaining(status.remainingMs)}</span>`;
          banner.classList.remove('hidden');
          dlBtn.disabled = true;
        } else {
          banner.classList.add('hidden');
          dlBtn.disabled = false;
        }

        document.getElementById('detailsModal').classList.remove('hidden');
        lucide.createIcons();
      }

      function renderAdmin() {
        populateCategoryDropdown();
        renderAdminAppsList();
        switchAdminTab(activeAdminTab);
      }

      function populateCategoryDropdown() {
        const select = document.getElementById('appCategory');
        const currentVal = select.value;
        select.innerHTML = state.sections.map(sec => `<option value="${escapeHtml(sec)}">${escapeHtml(sec)}</option>`).join('');
        if (state.sections.includes(currentVal)) select.value = currentVal;
      }

      function renderAdminAppsList() {
        const list = document.getElementById('adminAppsList');
        const q = adminSearchQuery.trim().toLowerCase();
        const filtered = state.apps.filter(a => !q || a.name.toLowerCase().includes(q) || a.category.toLowerCase().includes(q));
        document.getElementById('adminAppsCount').textContent = state.apps.length;

        if (!filtered.length) {
          list.innerHTML = `<div class="text-center py-8 text-sm text-slate-400">لا توجد تطبيقات أو ألعاب مضافة بعد.</div>`;
          return;
        }

        list.innerHTML = filtered.map(app => {
          const status = getAppStatus(app);
          const statusChip = status.state === 'locked'
            ? '<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-rose-500/20 text-rose-300">مقفل</span>'
            : status.state === 'scheduled'
              ? '<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-amber-500/20 text-amber-300">مجدول</span>'
              : '<span class="px-2 py-0.5 rounded-md text-[10px] font-bold bg-emerald-500/20 text-emerald-300">منشور</span>';

          return `
            <div class="rounded-2xl bg-white/5 border border-white/10 p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex items-center gap-3 min-w-0">
                ${renderAppIcon(app, 'w-12 h-12 shrink-0')}
                <div class="min-w-0">
                  <div class="flex items-center gap-2 flex-wrap">
                    <span class="font-bold text-sm text-white truncate">${escapeHtml(app.name)}</span>
                    ${statusChip}
                  </div>
                  <div class="text-[11px] text-slate-400 mt-0.5">
                    ${escapeHtml(app.category)} • ${(app.downloads || 0).toLocaleString('en-US')} تحميل
                  </div>
                </div>
              </div>

              <div class="flex items-center gap-1.5 shrink-0">
                <button type="button" data-toggle-lock="${app.id}" title="${app.locked ? 'فتح التحميل' : 'قفل التحميل'}"
                  class="px-2.5 py-1.5 rounded-xl text-xs font-bold border transition-colors flex items-center gap-1 ${
                    app.locked
                      ? 'bg-emerald-500/15 border-emerald-500/30 text-emerald-300 hover:bg-emerald-500/25'
                      : 'bg-amber-500/15 border-amber-500/30 text-amber-300 hover:bg-amber-500/25'
                  }">
                  <i data-lucide="${app.locked ? 'unlock' : 'lock'}" class="w-3.5 h-3.5"></i>
                  <span>${app.locked ? 'فتح' : 'قفل'}</span>
                </button>
                <button type="button" data-edit-app="${app.id}"
                  class="px-2.5 py-1.5 rounded-xl bg-blue-500/15 border border-blue-500/30 text-blue-300 hover:bg-blue-500/25 text-xs font-bold flex items-center gap-1">
                  <i data-lucide="pencil" class="w-3.5 h-3.5"></i>
                  <span>تعديل</span>
                </button>
                <button type="button" data-delete-app="${app.id}"
                  class="p-1.5 rounded-xl bg-rose-500/15 border border-rose-500/30 text-rose-300 hover:bg-rose-500/25">
                  <i data-lucide="trash-2" class="w-4 h-4"></i>
                </button>
              </div>
            </div>
          `;
        }).join('');

        list.querySelectorAll('[data-toggle-lock]').forEach(btn => {
          btn.addEventListener('click', () => {
            const app = state.apps.find(a => a.id === btn.dataset.toggleLock);
            if (!app) return;
            app.locked = !app.locked;
            saveState();
            renderAdminAppsList();
            showToast(app.locked ? `تم قفل تحميل "${app.name}"` : `تم فتح تحميل "${app.name}"`);
          });
        });

        list.querySelectorAll('[data-edit-app]').forEach(btn => {
          btn.addEventListener('click', () => startEditApp(btn.dataset.editApp));
        });

        list.querySelectorAll('[data-delete-app]').forEach(btn => {
          btn.addEventListener('click', () => {
            const id = btn.dataset.deleteApp;
            state.apps = state.apps.filter(a => a.id !== id);
            saveState();
            renderAdminAppsList();
            showToast('تم حذف التطبيق من المتجر.');
          });
        });

        lucide.createIcons();
      }

      function startEditApp(appId) {
        const app = state.apps.find(a => a.id === appId);
        if (!app) return;
        document.getElementById('editAppId').value = app.id;
        document.getElementById('appName').value = app.name;
        populateCategoryDropdown();
        document.getElementById('appCategory').value = app.category;
        document.getElementById('appVersion').value = app.version || '';
        document.getElementById('appImageSize').value = app.imageSize || 'banner';
        document.getElementById('appDownloadUrl').value = app.downloadUrl || '';
        const remSec = app.publishAt ? Math.max(0, Math.ceil(((typeof app.publishAt === 'number' ? app.publishAt : new Date(app.publishAt).getTime()) - Date.now()) / 1000)) : 0;
        document.getElementById('appScheduleMinutes').value = remSec > 0 ? Math.floor(remSec / 60) : '';
        document.getElementById('appScheduleSeconds').value = remSec > 0 ? (remSec % 60) : '';
        document.getElementById('appDescription').value = app.description || '';
        document.getElementById('appLocked').checked = Boolean(app.locked);

        uploadedImageDataUrl = app.image || '';
        updateImagePreview(uploadedImageDataUrl);
        uploadedScreenshots = Array.isArray(app.screenshots) ? [...app.screenshots] : [];
        renderScreenshotsPreview();

        document.getElementById('formTitle').innerHTML = '<i data-lucide="pencil" class="w-5 h-5 text-amber-400"></i><span>تعديل التطبيق / التوقيت</span>';
        document.getElementById('saveAppBtnText').textContent = 'حفظ التعديلات';
        document.getElementById('cancelEditBtn').classList.remove('hidden');
        lucide.createIcons();
      }

      function resetAppForm() {
        document.getElementById('appForm').reset();
        document.getElementById('editAppId').value = '';
        document.getElementById('appImageSize').value = 'banner';
        uploadedImageDataUrl = '';
        updateImagePreview('');
        uploadedScreenshots = [];
        const ssInput = document.getElementById('appScreenshotsInput');
        if (ssInput) ssInput.value = '';
        renderScreenshotsPreview();
        document.getElementById('formTitle').innerHTML = '<i data-lucide="upload-cloud" class="w-5 h-5 text-blue-400"></i><span>نشر تطبيق أو لعبة جديدة</span>';
        document.getElementById('saveAppBtnText').textContent = 'نشر في المتجر الآن';
        document.getElementById('cancelEditBtn').classList.add('hidden');
        lucide.createIcons();
      }

      function renderScreenshotsPreview() {
        const grid = document.getElementById('screenshotsPreviewGrid');
        const badge = document.getElementById('screenshotsCountBadge');
        badge.textContent = `${uploadedScreenshots.length} / 6`;
        if (!uploadedScreenshots.length) {
          grid.innerHTML = '';
          return;
        }
        grid.innerHTML = uploadedScreenshots.map((src, idx) => `
          <div class="relative group aspect-square rounded-xl overflow-hidden border border-white/15 bg-white/5">
            <img src="${src}" alt="screenshot ${idx + 1}" class="w-full h-full object-cover" />
            <button type="button" data-remove-ss="${idx}" class="absolute top-1 left-1 w-5 h-5 rounded-full bg-rose-600/90 text-white text-xs font-bold flex items-center justify-center opacity-90 hover:opacity-100">×</button>
          </div>
        `).join('');
        grid.querySelectorAll('[data-remove-ss]').forEach(btn => {
          btn.addEventListener('click', () => {
            uploadedScreenshots.splice(Number(btn.dataset.removeSs), 1);
            renderScreenshotsPreview();
          });
        });
      }

      function updateImagePreview(dataUrl) {
        const box = document.getElementById('imagePreviewBox');
        const clearBtn = document.getElementById('clearImageBtn');
        if (dataUrl) {
          box.innerHTML = `<img src="${dataUrl}" class="w-full h-full object-cover" alt="preview" />`;
          clearBtn.classList.remove('hidden');
        } else {
          box.innerHTML = '<i data-lucide="image" class="w-6 h-6 text-slate-500"></i>';
          clearBtn.classList.add('hidden');
          lucide.createIcons();
        }
      }

      function renderRankings() {
        const totalDl = state.apps.reduce((s, a) => s + (a.downloads || 0), 0);
        let activeCount = 0, lockedCount = 0, scheduledCount = 0;
        state.apps.forEach(a => {
          const st = getAppStatus(a).state;
          if (st === 'locked') lockedCount++;
          else if (st === 'scheduled') scheduledCount++;
          else activeCount++;
        });

        document.getElementById('statTotalDownloads').textContent = totalDl.toLocaleString('en-US');
        document.getElementById('statActiveApps').textContent = activeCount;
        document.getElementById('statLockedApps').textContent = lockedCount;
        document.getElementById('statScheduledApps').textContent = scheduledCount;

        const filterSelect = document.getElementById('rankingFilterSelect');
        const opts = ['الكل', ...state.sections];
        filterSelect.innerHTML = opts.map(o => `<option value="${escapeHtml(o)}">${escapeHtml(o)}</option>`).join('');
        if (opts.includes(rankingFilter)) filterSelect.value = rankingFilter;

        const ranked = state.apps
          .filter(a => rankingFilter === 'الكل' || a.category === rankingFilter)
          .slice()
          .sort((a, b) => (b.downloads || 0) - (a.downloads || 0));

        const maxDl = Math.max(1, ...ranked.map(a => a.downloads || 0));
        const listEl = document.getElementById('rankingList');

        if (!ranked.length) {
          listEl.innerHTML = '<div class="text-center py-6 text-sm text-slate-400">لا توجد بيانات لهذا القسم.</div>';
        } else {
          listEl.innerHTML = ranked.map((app, i) => {
            const pct = Math.round(((app.downloads || 0) / maxDl) * 100);
            const rankBadge = i === 0 ? 'bg-amber-500 text-slate-950' : i === 1 ? 'bg-slate-300 text-slate-950' : i === 2 ? 'bg-amber-700 text-white' : 'bg-white/10 text-slate-300';
            return `
              <div class="rounded-2xl bg-white/5 border border-white/10 p-3.5 space-y-2">
                <div class="flex items-center justify-between gap-3">
                  <div class="flex items-center gap-3 min-w-0">
                    <span class="w-7 h-7 rounded-lg ${rankBadge} font-black text-xs flex items-center justify-center shrink-0">#${i + 1}</span>
                    ${renderAppIcon(app, 'w-10 h-10 shrink-0')}
                    <div class="min-w-0">
                      <div class="font-bold text-sm text-white truncate">${escapeHtml(app.name)}</div>
                      <div class="text-[11px] text-slate-400">${escapeHtml(app.category)}</div>
                    </div>
                  </div>
                  <div class="text-left shrink-0">
                    <div class="text-sm font-black text-white">${(app.downloads || 0).toLocaleString('en-US')}</div>
                    <div class="text-[10px] text-slate-400">شخص حمّلها</div>
                  </div>
                </div>
                <div class="w-full h-1.5 rounded-full bg-white/10 overflow-hidden">
                  <div class="h-full accent-gradient rounded-full" style="width: ${pct}%"></div>
                </div>
              </div>
            `;
          }).join('');
        }

        // Chart.js
        const ctx = document.getElementById('downloadsChart').getContext('2d');
        if (downloadsChartInstance) {
          downloadsChartInstance.destroy();
        }
        const topItems = ranked.slice(0, 6);
        downloadsChartInstance = new Chart(ctx, {
          type: 'bar',
          data: {
            labels: topItems.map(a => a.name.length > 14 ? a.name.slice(0, 14) + '…' : a.name),
            datasets: [{
              label: 'عدد التحميلات',
              data: topItems.map(a => a.downloads || 0),
              backgroundColor: state.theme.primary,
              borderRadius: 8
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { display: false } },
            scales: {
              x: { ticks: { color: '#cbd5e1', font: { family: 'Cairo', size: 11 } }, grid: { display: false } },
              y: { ticks: { color: '#94a3b8' }, grid: { color: 'rgba(255,255,255,0.06)' } }
            }
          }
        });
      }

      function renderSettings() {
        // Site Update inputs
        const info = state.siteInfo || defaultState.siteInfo;
        document.getElementById('siteNameInput').value = info.name;
        document.getElementById('siteSubtitleInput').value = info.subtitle;
        document.getElementById('siteBadgeInput').value = info.badge;
        document.getElementById('siteHeroTitleInput').value = info.heroTitle;

        // Sections list
        const secList = document.getElementById('sectionsList');
        secList.innerHTML = state.sections.map((sec, idx) => `
          <div class="flex items-center justify-between px-3.5 py-2.5 rounded-xl bg-white/5 border border-white/10">
            <span class="text-sm font-bold text-white">${escapeHtml(sec)}</span>
            ${state.sections.length > 1 ? `
              <button type="button" data-remove-section="${idx}" class="text-rose-400 hover:text-rose-300 p-1">
                <i data-lucide="x" class="w-4 h-4"></i>
              </button>
            ` : ''}
          </div>
        `).join('');

        secList.querySelectorAll('[data-remove-section]').forEach(btn => {
          btn.addEventListener('click', () => {
            const idx = Number(btn.dataset.removeSection);
            const removed = state.sections.splice(idx, 1)[0];
            saveState();
            renderSettings();
            populateCategoryDropdown();
            showToast(`تم حذف قسم "${removed}"`);
          });
        });

        // Theme controls
        document.getElementById('autoColorToggle').checked = state.theme.autoChange;
        document.getElementById('primaryColorPicker').value = state.theme.primary;
        document.getElementById('secondaryColorPicker').value = state.theme.secondary;

        const presetsGrid = document.getElementById('themePresetsGrid');
        presetsGrid.innerHTML = THEME_PRESETS.map((p, i) => `
          <button type="button" data-preset-idx="${i}" class="p-2.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex items-center gap-2 text-xs font-bold text-white transition-colors">
            <span class="w-4 h-4 rounded-full shrink-0" style="background: linear-gradient(135deg, ${p.primary}, ${p.secondary})"></span>
            <span class="truncate">${p.name}</span>
          </button>
        `).join('');

        presetsGrid.querySelectorAll('[data-preset-idx]').forEach(btn => {
          btn.addEventListener('click', () => {
            const preset = THEME_PRESETS[Number(btn.dataset.presetIdx)];
            state.theme.autoChange = false;
            state.theme.primary = preset.primary;
            state.theme.secondary = preset.secondary;
            saveState();
            syncAutoColorLoop();
            renderSettings();
            showToast(`تم تطبيق ثيم ${preset.name}`);
          });
        });

        lucide.createIcons();
      }

      function openLoginModal() {
        document.getElementById('adminPasswordInput').value = '';
        document.getElementById('loginErrorMsg').classList.add('hidden');
        document.getElementById('loginModal').classList.remove('hidden');
        setTimeout(() => document.getElementById('adminPasswordInput').focus(), 50);
      }

      // ==================== EVENT LISTENERS ====================
      let brandTapCount = 0;
      let brandTapTimer = null;
      document.getElementById('brandHomeBtn').addEventListener('click', () => {
        if (activeView !== 'store') {
          switchView('store');
        }
        brandTapCount += 1;
        clearTimeout(brandTapTimer);
        brandTapTimer = setTimeout(() => {
          brandTapCount = 0;
        }, 1500);
        if (brandTapCount >= 4) {
          brandTapCount = 0;
          clearTimeout(brandTapTimer);
          switchView('admin');
        }
      });
      document.getElementById('navStoreBtn').addEventListener('click', () => switchView('store'));
      document.getElementById('navAdminBtn').addEventListener('click', () => switchView('admin'));
      document.getElementById('adminBackToStoreBtn').addEventListener('click', () => switchView('store'));

      document.getElementById('adminLockBtn').addEventListener('click', () => {
        isAdminAuthenticated = false;
        switchView('store');
        showToast('تم قفل لوحة الإدارة بنجاح.');
      });

      document.getElementById('closeLoginModalBtn').addEventListener('click', () => {
        document.getElementById('loginModal').classList.add('hidden');
      });

      document.getElementById('togglePwdVisibilityBtn').addEventListener('click', () => {
        const input = document.getElementById('adminPasswordInput');
        input.type = input.type === 'password' ? 'text' : 'password';
      });

      document.getElementById('loginForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const entered = document.getElementById('adminPasswordInput').value;
        const errEl = document.getElementById('loginErrorMsg');
        if (entered === state.adminPassword) {
          isAdminAuthenticated = true;
          document.getElementById('loginModal').classList.add('hidden');
          switchView('admin');
          showToast('أهلاً بك في لوحة الإدارة!');
        } else {
          errEl.textContent = 'الرمز السري غير صحيح، حاول مرة أخرى.';
          errEl.classList.remove('hidden');
        }
      });

      document.querySelectorAll('.admin-tab-btn').forEach(btn => {
        btn.addEventListener('click', () => switchAdminTab(btn.dataset.adminTab));
      });

      // Search & Sort
      const syncSearch = (val) => {
        searchQuery = val;
        document.getElementById('searchInputDesktop').value = val;
        document.getElementById('searchInputMobile').value = val;
        renderStore();
      };
      document.getElementById('searchInputDesktop').addEventListener('input', (e) => syncSearch(e.target.value));
      document.getElementById('searchInputMobile').addEventListener('input', (e) => syncSearch(e.target.value));
      document.getElementById('sortSelect').addEventListener('change', (e) => {
        sortBy = e.target.value;
        renderStore();
      });
      document.getElementById('adminSearchInput').addEventListener('input', (e) => {
        adminSearchQuery = e.target.value;
        renderAdminAppsList();
      });
      document.getElementById('rankingFilterSelect').addEventListener('change', (e) => {
        rankingFilter = e.target.value;
        renderRankings();
      });

      // Image Upload & Resize to keep localStorage fast
      document.getElementById('appImageFile').addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            const canvas = document.createElement('canvas');
            const maxDim = 256;
            let w = img.width, h = img.height;
            if (w > maxDim || h > maxDim) {
              if (w > h) { h = Math.round((h * maxDim) / w); w = maxDim; }
              else { w = Math.round((w * maxDim) / h); h = maxDim; }
            }
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, w, h);
            uploadedImageDataUrl = canvas.toDataURL('image/webp', 0.82);
            updateImagePreview(uploadedImageDataUrl);
          };
          img.src = ev.target.result;
        };
        reader.readAsDataURL(file);
      });

      document.getElementById('appScreenshotsInput').addEventListener('change', (e) => {
        const files = Array.from(e.target.files || []);
        if (!files.length) return;
        const remaining = 6 - uploadedScreenshots.length;
        if (remaining <= 0) {
          showToast('الحد الأقصى هو 6 صور للقطات الشاشة.', 'warning');
          e.target.value = '';
          return;
        }
        const toProcess = files.slice(0, remaining);
        if (files.length > remaining) {
          showToast(`تم اختيار أول ${remaining} صور فقط (الحد الأقصى 6 صور).`, 'warning');
        }
        toProcess.forEach(file => {
          const reader = new FileReader();
          reader.onload = (ev) => {
            const img = new Image();
            img.onload = () => {
              const canvas = document.createElement('canvas');
              const maxDim = 480;
              let w = img.width, h = img.height;
              if (w > maxDim || h > maxDim) {
                if (w > h) { h = Math.round((h * maxDim) / w); w = maxDim; }
                else { w = Math.round((w * maxDim) / h); h = maxDim; }
              }
              canvas.width = w;
              canvas.height = h;
              canvas.getContext('2d').drawImage(img, 0, 0, w, h);
              if (uploadedScreenshots.length < 6) {
                uploadedScreenshots.push(canvas.toDataURL('image/webp', 0.75));
                renderScreenshotsPreview();
              }
            };
            img.src = ev.target.result;
          };
          reader.readAsDataURL(file);
        });
        e.target.value = '';
      });

      document.getElementById('clearImageBtn').addEventListener('click', () => {
        uploadedImageDataUrl = '';
        document.getElementById('appImageFile').value = '';
        updateImagePreview('');
      });

      document.getElementById('cancelEditBtn').addEventListener('click', resetAppForm);

      document.getElementById('appForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const editId = document.getElementById('editAppId').value;
        const name = document.getElementById('appName').value.trim();
        const category = document.getElementById('appCategory').value;
        const version = document.getElementById('appVersion').value.trim() || 'v1.0';
        const downloadUrl = document.getElementById('appDownloadUrl').value.trim();
        const schedMins = Math.max(0, parseInt(document.getElementById('appScheduleMinutes').value, 10) || 0);
        const schedSecs = Math.max(0, parseInt(document.getElementById('appScheduleSeconds').value, 10) || 0);
        const totalDelayMs = (schedMins * 60 + schedSecs) * 1000;
        const publishAt = totalDelayMs > 0 ? (Date.now() + totalDelayMs) : '';
        const description = document.getElementById('appDescription').value.trim();
        const locked = document.getElementById('appLocked').checked;
        const imageSize = document.getElementById('appImageSize').value || 'banner';

        if (!name || !downloadUrl) return;

        if (editId) {
          const existing = state.apps.find(a => a.id === editId);
          if (existing) {
            existing.name = name;
            existing.category = category;
            existing.version = version;
            existing.downloadUrl = downloadUrl;
            existing.publishAt = publishAt;
            existing.description = description;
            existing.locked = locked;
            existing.image = uploadedImageDataUrl;
            existing.imageSize = imageSize;
            existing.screenshots = [...uploadedScreenshots];
          }
          showToast(`تم تحديث "${name}" بنجاح!`);
        } else {
          const gradients = ['from-blue-500 to-indigo-600', 'from-purple-500 to-pink-600', 'from-emerald-500 to-cyan-600', 'from-amber-500 to-rose-600'];
          state.apps.unshift({
            id: 'app_' + Date.now(),
            name,
            category,
            version,
            downloadUrl,
            publishAt,
            description,
            locked,
            image: uploadedImageDataUrl,
            imageSize,
            screenshots: [...uploadedScreenshots],
            iconColor: gradients[Math.floor(Math.random() * gradients.length)],
            downloads: 0,
            createdAt: Date.now()
          });
          showToast(`تم نشر "${name}" في المتجر!`);
        }

        saveState();
        resetAppForm();
        renderAdminAppsList();
      });

      // Add Custom Section
      document.getElementById('addSectionForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('newSectionName').value.trim();
        if (!name) return;
        if (state.sections.includes(name)) {
          showToast('هذا القسم موجود بالفعل.', 'warning');
          return;
        }
        state.sections.push(name);
        document.getElementById('newSectionName').value = '';
        saveState();
        renderSettings();
        populateCategoryDropdown();
        showToast(`تمت إضافة قسم "${name}" بنجاح!`);
      });

      // Theme Controls
      document.getElementById('autoColorToggle').addEventListener('change', (e) => {
        state.theme.autoChange = e.target.checked;
        saveState();
        syncAutoColorLoop();
        showToast(state.theme.autoChange ? 'تم تفعيل تغيير الألوان التلقائي' : 'تم إيقاف التغيير التلقائي');
      });

      document.getElementById('primaryColorPicker').addEventListener('input', (e) => {
        state.theme.autoChange = false;
        state.theme.primary = e.target.value;
        document.getElementById('autoColorToggle').checked = false;
        saveState();
        syncAutoColorLoop();
      });

      document.getElementById('secondaryColorPicker').addEventListener('input', (e) => {
        state.theme.autoChange = false;
        state.theme.secondary = e.target.value;
        document.getElementById('autoColorToggle').checked = false;
        saveState();
        syncAutoColorLoop();
      });

      // Site Update Form
      document.getElementById('siteUpdateForm').addEventListener('submit', (e) => {
        e.preventDefault();
        state.siteInfo = {
          name: document.getElementById('siteNameInput').value.trim() || defaultState.siteInfo.name,
          subtitle: document.getElementById('siteSubtitleInput').value.trim() || defaultState.siteInfo.subtitle,
          badge: document.getElementById('siteBadgeInput').value.trim() || defaultState.siteInfo.badge,
          heroTitle: document.getElementById('siteHeroTitleInput').value.trim() || defaultState.siteInfo.heroTitle
        };
        saveState();
        applySiteInfo();
        showToast('تم تحديث مظهر ومعلومات الموقع بنجاح!');
      });

      // Change Admin Password
      document.getElementById('changePasswordForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const cur = document.getElementById('currentPwdInput').value;
        const next = document.getElementById('newPwdInput').value;
        const conf = document.getElementById('confirmPwdInput').value;

        if (cur !== state.adminPassword) {
          showToast('الرمز الحالي غير صحيح!', 'error');
          return;
        }
        if (next !== conf) {
          showToast('الرمز الجديد وتأكيده غير متطابقين!', 'error');
          return;
        }
        state.adminPassword = next;
        saveState();
        e.target.reset();
        showToast('تم تغيير رمز لوحة الإدارة بنجاح!');
      });

      // Details Modal
      document.getElementById('closeDetailsModalBtn').addEventListener('click', () => {
        document.getElementById('detailsModal').classList.add('hidden');
        currentModalAppId = null;
      });
      document.getElementById('modalDownloadBtn').addEventListener('click', () => {
        if (currentModalAppId) handleDownload(currentModalAppId);
      });

      // Live Countdown Updater every 1s
      countdownTimer = setInterval(() => {
        const labels = document.querySelectorAll('.countdown-label');
        if (!labels.length) return;
        let needsFullRefresh = false;
        labels.forEach(el => {
          const app = state.apps.find(a => a.id === el.dataset.appId);
          if (!app) return;
          const st = getAppStatus(app);
          if (st.state === 'ready') {
            needsFullRefresh = true;
          } else {
            el.textContent = formatRemaining(st.remainingMs);
          }
        });
        if (needsFullRefresh && activeView === 'store') {
          renderStore();
        }
      }, 1000);

      function applyDarkMode() {
        const isDark = state.theme.darkMode !== false;
        document.body.classList.toggle('light-mode', !isDark);
        const btn = document.getElementById('darkModeToggleBtn');
        if (btn) {
          btn.innerHTML = `<i data-lucide="${isDark ? 'sun' : 'moon'}" class="w-4 h-4"></i>`;
          lucide.createIcons();
        }
      }

      document.getElementById('darkModeToggleBtn').addEventListener('click', () => {
        state.theme.darkMode = state.theme.darkMode === false ? true : false;
        saveState();
        applyDarkMode();
        showToast(state.theme.darkMode ? 'تم تفعيل الوضع الداكن' : 'تم تفعيل الوضع الفاتح');
      });

      // Init
      applyDarkMode();
      syncAutoColorLoop();
      renderStore();
      lucide.createIcons();
    })();
  </script>
</body>
</html>
```
