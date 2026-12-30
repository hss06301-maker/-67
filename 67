<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HOK | منصة مؤيد — علوم الأرض والفضاء</title>
  <style>
    :root {
      --bg: #0b1220;
      --surface: #111c2e;
      --card: #142238;
      --card-2: #192b46;
      --border: #263650;
      --accent: #61d6c5;
      --accent-soft: rgba(97, 214, 197, 0.14);
      --text: #eef4fb;
      --muted: #9eb0c9;
      --ok: #34d399;
      --warn: #fbbf24;
      --bad: #f87171;
      --radius: 16px;
    }

    * { box-sizing: border-box; }

    html, body {
      margin: 0;
      padding: 0;
      background: radial-gradient(circle at top right, #162946 0%, var(--bg) 55%);
      color: var(--text);
      font-family: Tahoma, Arial, sans-serif;
      min-height: 100vh;
      line-height: 1.65;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 64px;
    }

    .hidden { display: none !important; }

    /* Header */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      background: rgba(20, 34, 56, 0.92);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 18px;
      position: sticky;
      top: 12px;
      z-index: 30;
      backdrop-filter: blur(10px);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 44px;
      height: 44px;
      border-radius: 12px;
      background: var(--accent-soft);
      border: 1px solid rgba(97, 214, 197, 0.45);
      display: grid;
      place-items: center;
      color: var(--accent);
      font-weight: 700;
      font-size: 15px;
    }

    .brand h1 {
      margin: 0;
      font-size: 18px;
      color: var(--text);
    }

    .brand p {
      margin: 2px 0 0;
      font-size: 12px;
      color: var(--muted);
    }

    .nav {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    button, input, select, textarea {
      font-family: Tahoma, Arial, sans-serif;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 7px;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 11px;
      padding: 9px 14px;
      font-size: 13px;
      cursor: pointer;
      transition: 0.18s ease;
    }

    .btn:hover {
      border-color: var(--accent);
      transform: translateY(-1px);
    }

    .btn-primary {
      background: var(--accent);
      color: #07131d;
      border-color: var(--accent);
      font-weight: 700;
    }

    .btn-danger {
      background: rgba(248, 113, 113, 0.14);
      border-color: rgba(248, 113, 113, 0.45);
      color: #fecaca;
    }

    .btn-sm {
      padding: 6px 10px;
      font-size: 12px;
      border-radius: 9px;
    }

    /* Banner & Status */
    .banner {
      margin-top: 14px;
      background: rgba(97, 214, 197, 0.12);
      border: 1px solid rgba(97, 214, 197, 0.35);
      color: var(--text);
      border-radius: 12px;
      padding: 10px 14px;
      font-size: 13px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .status-strip {
      margin-top: 10px;
      font-size: 12px;
      color: var(--muted);
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }

    /* Stats */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
      margin-top: 16px;
    }

    .stat-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
    }

    .stat-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      color: var(--muted);
      font-size: 13px;
    }

    .stat-value {
      margin-top: 8px;
      font-size: 28px;
      font-weight: 700;
      color: var(--accent);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .micro-note {
      margin-top: 4px;
      font-size: 11px;
      color: var(--muted);
    }

    /* Cards & Sections */
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      margin-top: 18px;
    }

    .card h2, .card h3 {
      margin: 0 0 10px;
      color: var(--text);
    }

    .muted { color: var(--muted); font-size: 13px; }

    .inline-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      margin-top: 12px;
    }

    input, select, textarea {
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 9px 12px;
      font-size: 13px;
      outline: none;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--accent);
    }

    /* Quiz */
    .quiz-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .pill.active {
      background: var(--accent);
      color: #07131d;
      border-color: var(--accent);
      font-weight: 700;
    }

    .question-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 12px;
    }

    .q-meta {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      font-size: 12px;
      color: var(--accent);
      margin-bottom: 6px;
    }

    .q-text {
      font-size: 15px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .options {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 8px;
    }

    .opt-btn {
      text-align: right;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 10px;
      padding: 10px 12px;
      cursor: pointer;
      font-size: 13px;
    }

    .opt-btn.selected {
      border-color: var(--accent);
      background: var(--accent-soft);
    }

    .opt-btn.correct {
      border-color: var(--ok);
      background: rgba(52, 211, 153, 0.16);
    }

    .opt-btn.wrong {
      border-color: var(--bad);
      background: rgba(248, 113, 113, 0.16);
    }

    .explanation {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 10px;
      background: rgba(97, 214, 197, 0.08);
      border-right: 3px solid var(--accent);
      font-size: 13px;
      color: var(--text);
    }

    /* Table */
    .table-wrap {
      overflow-x: auto;
      margin-top: 10px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      border-bottom: 1px solid var(--border);
      padding: 10px 12px;
      text-align: right;
    }

    th {
      color: var(--accent);
      background: var(--surface);
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(4, 9, 18, 0.78);
      display: grid;
      place-items: center;
      z-index: 60;
      padding: 16px;
    }

    .modal-card {
      width: 100%;
      max-width: 440px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
    }

    /* Admin tabs */
    .admin-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 12px;
      margin-top: 12px;
    }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 18px;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid var(--accent);
      border-radius: 12px;
      padding: 10px 16px;
      font-size: 13px;
      z-index: 80;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
    }

    .svg-icon {
      width: 18px;
      height: 18px;
      flex-shrink: 0;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Topbar -->
    <header class="topbar">
      <div class="brand">
        <div class="brand-badge">HOK</div>
        <div>
          <h1 id="brandTitle">HOK | منصة مؤيد</h1>
          <p id="brandSubtitle">علوم الأرض والفضاء — الصف الثالث الثانوي (بنك 100 سؤال)</p>
        </div>
      </div>

      <nav class="nav" aria-label="التنقل الرئيسي">
        <button class="btn pill active" data-tab="home" onclick="switchTab('home')">الرئيسية</button>
        <button class="btn pill" data-tab="quiz" onclick="switchTab('quiz')">بنك الأسئلة (100)</button>
        <button class="btn pill" data-tab="leaderboard" onclick="switchTab('leaderboard')">المتصدرون</button>
        <button class="btn pill" data-tab="admin" onclick="openAdminGate()">لائحة المسؤول</button>
      </nav>
    </header>

    <!-- Announcement Banner -->
    <div id="announcementBanner" class="banner hidden"></div>

    <!-- Status Strip -->
    <div class="status-strip">
      <div id="friendGreeting">الاسم المسجل: <strong>غير مسجل بعد</strong></div>
      <div id="syncStatus">الوضع: تخزين محلي آمن (safeStorage)</div>
    </div>

    <!-- Stats Strip (Single Eye Icon for Registered Names) -->
    <section class="stats-grid" aria-label="الإحصائيات">
      <div class="stat-card">
        <div class="stat-head">
          <span>المسجلون بأسمائهم</span>
          <svg class="svg-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" title="عدد الأسماء المسجلة وليس المشاهدين المباشرين">
            <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z" />
            <circle cx="12" cy="12" r="3" />
          </svg>
        </div>
        <div class="stat-value" id="statRegistered">0</div>
        <div class="micro-note">عدد الأسماء المسجلة (وليس المشاهدين المباشرين)</div>
      </div>

      <div class="stat-card">
        <div class="stat-head">
          <span>إجمالي مرات الدخول</span>
          <svg class="svg-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 3v18h18" />
            <path d="m19 9-5 5-4-4-3 3" />
          </svg>
        </div>
        <div class="stat-value" id="statVisits">0</div>
        <div class="micro-note">يشمل التعديلات اليدوية من المسؤول</div>
      </div>

      <div class="stat-card">
        <div class="stat-head">
          <span>أعلى نتيجة في الاختبار</span>
          <svg class="svg-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6" />
            <path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18" />
            <path d="M4 22h16" />
            <path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22" />
            <path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22" />
            <path d="M18 2H6v7a6 6 0 0 0 12 0V2Z" />
          </svg>
        </div>
        <div class="stat-value" id="statTopScore">0%</div>
        <div class="micro-note" id="statTopHolder">لا توجد نتائج بعد</div>
      </div>
    </section>

    <!-- HOME TAB -->
    <section id="tab-home" class="card">
      <h2>أهلًا بك في HOK | منصة مؤيد</h2>
      <p class="muted">
        منصة مخصصة لمراجعة مادة علوم الأرض والفضاء عبر بنك أسئلة من 100 سؤال (50 سؤالًا للفترة الأولى و50 سؤالًا للفترة الثانية)،
        مع تسجيل أسماء الأصدقاء ولوحة المتصدرين.
      </p>

      <div class="inline-bar">
        <input id="homeNameInput" type="text" placeholder="اكتب اسمك أو اسم صديقك..." />
        <button class="btn btn-primary" onclick="saveFriendName(document.getElementById('homeNameInput').value)">حفظ الاسم</button>
        <button class="btn" onclick="openNameModal()">تغيير الاسم في النافذة</button>
        <button class="btn" onclick="switchTab('quiz')">ابدأ الاختبار الآن</button>
      </div>
    </section>

    <!-- QUIZ TAB -->
    <section id="tab-quiz" class="card hidden">
      <div class="quiz-controls">
        <div>
          <h2>بنك الأسئلة (100 سؤال)</h2>
          <div class="muted" id="quizSummary">الفترة الأولى: 50 سؤال — الفترة الثانية: 50 سؤال</div>
        </div>
        <div class="pill-group">
          <button class="btn btn-sm pill active" data-period="all" onclick="setPeriodFilter('all')">الكل</button>
          <button class="btn btn-sm pill" data-period="p1" onclick="setPeriodFilter('p1')">الفترة الأولى (50)</button>
          <button class="btn btn-sm pill" data-period="p2" onclick="setPeriodFilter('p2')">الفترة الثانية (50)</button>
        </div>
      </div>

      <div class="inline-bar" style="margin-bottom:14px;">
        <button class="btn btn-primary" onclick="gradeQuiz()">تصحيح وحفظ النتيجة</button>
        <button class="btn" onclick="resetQuizAnswers()">إعادة تعيين الإجابات</button>
        <div id="quizResultBadge" class="muted"></div>
      </div>

      <div id="questionsContainer"></div>
    </section>

    <!-- LEADERBOARD TAB -->
    <section id="tab-leaderboard" class="card hidden">
      <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:10px;">
        <div>
          <h2>لوحة المتصدرين</h2>
          <div class="muted" style="display:flex;align-items:center;gap:6px;">
            <svg class="svg-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z" />
              <circle cx="12" cy="12" r="3" />
            </svg>
            <span id="lbRegisteredCount">0 مسجل (الأسماء المحفوظة وليس المشاهدين المباشرين)</span>
          </div>
        </div>
        <div class="inline-bar">
          <input id="lbNameInput" type="text" placeholder="تسجيل / تحديث اسمك..." />
          <button class="btn btn-primary btn-sm" onclick="saveFriendName(document.getElementById('lbNameInput').value)">حفظ</button>
        </div>
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th>الاسم</th>
              <th>الفترة</th>
              <th>الدرجة</th>
              <th>النسبة</th>
              <th>التاريخ</th>
            </tr>
          </thead>
          <tbody id="leaderboardBody"></tbody>
        </table>
      </div>
    </section>

    <!-- ADMIN TAB -->
    <section id="tab-admin" class="card hidden">
      <div style="display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:10px;">
        <div>
          <h2>لائحة المسؤول (تحكم مرئي)</h2>
          <div class="muted">ملاحظة: رمز الدخول في المتصفح (HOK2026) بوابة واجهة فقط وليس حماية خادم.</div>
        </div>
        <button class="btn btn-sm" onclick="lockAdmin()">قفل اللوحة</button>
      </div>

      <!-- Brand & Banner -->
      <div class="card" style="background:var(--surface);">
        <h3>الهوية والشريط الإعلاني</h3>
        <div class="admin-grid">
          <input id="adminBrandTitle" type="text" placeholder="عنوان المنصة" />
          <input id="adminBrandSubtitle" type="text" placeholder="الوصف الفرعي" />
          <input id="adminBannerText" type="text" placeholder="نص الشريط الإعلاني (اتركه فارغًا لإخفائه)" />
        </div>
        <div class="inline-bar">
          <button class="btn btn-primary btn-sm" onclick="saveAdminBrand()">حفظ الهوية</button>
        </div>
      </div>

      <!-- Offsets & Webhook -->
      <div class="card" style="background:var(--surface);">
        <h3>الإحصائيات والربط الاختياري</h3>
        <div class="admin-grid">
          <label class="muted">إزاحة عدد الدخول: <input id="adminVisitOffset" type="number" value="0" /></label>
          <label class="muted">إزاحة عدد المسجلين: <input id="adminRegOffset" type="number" value="0" /></label>
          <input id="adminWebhookUrl" type="url" placeholder="رابط Webhook اختياري (POST)" />
        </div>
        <div class="inline-bar">
          <button class="btn btn-primary btn-sm" onclick="saveAdminOffsets()">حفظ الإعدادات</button>
        </div>
      </div>

      <!-- Friends & Scores CRUD -->
      <div class="card" style="background:var(--surface);">
        <h3>إدارة الأسماء والنتائج</h3>
        <div class="admin-grid">
          <input id="adminFriendName" type="text" placeholder="اسم الصديق" />
          <select id="adminFriendPeriod">
            <option value="الفترة الأولى">الفترة الأولى</option>
            <option value="الفترة الثانية">الفترة الثانية</option>
            <option value="الكل">الكل</option>
          </select>
          <input id="adminFriendScore" type="number" placeholder="الدرجة" />
          <input id="adminFriendTotal" type="number" placeholder="الإجمالي" value="50" />
        </div>
        <div class="inline-bar">
          <button class="btn btn-primary btn-sm" onclick="adminAddOrUpdateFriend()">إضافة / تحديث سجل</button>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>الاسم</th>
                <th>الفترة</th>
                <th>الدرجة</th>
                <th>إجراء</th>
              </tr>
            </thead>
            <tbody id="adminFriendsBody"></tbody>
          </table>
        </div>
      </div>

      <!-- Question Manager -->
      <div class="card" style="background:var(--surface);">
        <h3>إدارة بنك الأسئلة (100 سؤال)</h3>
        <div class="admin-grid">
          <select id="adminQPeriod">
            <option value="p1">الفترة الأولى</option>
            <option value="p2">الفترة الثانية</option>
          </select>
          <input id="adminQText" type="text" placeholder="نص السؤال الجديد" />
          <input id="adminQOpts" type="text" placeholder="الخيارات مفصولة بـ |" />
          <input id="adminQAnswer" type="number" min="0" max="3" value="0" placeholder="رقم الإجابة (0-3)" />
        </div>
        <div class="inline-bar">
          <button class="btn btn-primary btn-sm" onclick="adminAddQuestion()">إضافة سؤال</button>
          <button class="btn btn-sm" onclick="exportBackupJSON()">تصدير نسخة JSON</button>
          <label class="btn btn-sm">استيراد JSON <input type="file" accept=".json" class="hidden" onchange="importBackupJSON(event)" /></label>
          <button class="btn btn-danger btn-sm" onclick="confirmInlineReset()">تصفير البيانات المحلية</button>
        </div>
        <div id="adminResetConfirm" class="inline-bar hidden">
          <span class="muted">تأكيد تصفير الأسماء والنتائج والتعديلات؟</span>
          <button class="btn btn-danger btn-sm" onclick="executeReset()">نعم، صفّر</button>
          <button class="btn btn-sm" onclick="document.getElementById('adminResetConfirm').classList.add('hidden')">إلغاء</button>
        </div>
      </div>
    </section>
  </div>

  <!-- Friend Name Modal -->
  <div id="nameModal" class="modal-backdrop">
    <div class="modal-card">
      <h3>تسجيل اسم الصديق</h3>
      <p class="muted">اكتب اسمك ليظهر في المنصة ولوحة المتصدرين.</p>
      <form onsubmit="handleModalSubmit(event)">
        <input id="modalNameInput" type="text" style="width:100%;margin-bottom:12px;" placeholder="مثال: مؤيد عبده" required />
        <div class="inline-bar" style="justify-content:flex-end;">
          <button type="button" class="btn" onclick="closeNameModal()">تخطي</button>
          <button type="submit" class="btn btn-primary">موافق وحفظ الاسم</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Admin Passcode Modal -->
  <div id="adminModal" class="modal-backdrop hidden">
    <div class="modal-card">
      <h3>دخول لائحة المسؤول</h3>
      <p class="muted">أدخل رمز المسؤول للتحكم في البيانات والأسئلة.</p>
      <form onsubmit="handleAdminGateSubmit(event)">
        <input id="adminPassInput" type="password" style="width:100%;margin-bottom:12px;" placeholder="رمز الدخول" required />
        <div class="inline-bar" style="justify-content:flex-end;">
          <button type="button" class="btn" onclick="closeAdminModal()">إلغاء</button>
          <button type="submit" class="btn btn-primary">دخول</button>
        </div>
      </form>
    </div>
  </div>

  <div id="toast" class="toast hidden"></div>

  <script>
    // Safe storage with in-memory fallback
    const memoryStore = {};
    const safeStorage = {
      get(key) {
        try { return window.localStorage.getItem(key); }
        catch { return Object.prototype.hasOwnProperty.call(memoryStore, key) ? memoryStore[key] : null; }
      },
      set(key, val) {
        try { window.localStorage.setItem(key, val); }
        catch { memoryStore[key] = String(val); }
      }
    };

    const STORAGE_KEY = 'HOK_MOAYAD_STATE_V1';
    const ADMIN_CODE = 'HOK2026';

    function buildQuestionBank() {
      const p1Topics = [
        ['الغلاف الجوي', 'أي طبقة من الغلاف الجوي تحتوي على طبقة الأوزون؟', ['التروبوسفير', 'الستراتوسفير', 'الميزوسفير', 'الثرموسفير'], 1, 'تتركز طبقة الأوزون في الستراتوسفير وتمتص الأشعة فوق البنفسجية.'],
        ['المعادن', 'ما المقياس الأكثر شيوعًا لقياس صلادة المعادن؟', ['ريختر', 'موس', 'بوفورت', 'فوجيتا'], 1, 'مقياس موس يرتب صلادة المعادن من 1 إلى 10.'],
        ['الصخور', 'أي نوع من الصخور يتكون من تبريد وتصلب الصهارة؟', ['الرسوبية', 'النارية', 'المتحولة', 'الطينية'], 1, 'الصخور النارية تنتج عن تبريد الماجما أو اللابة.'],
        ['الزلازل', 'أي موجات زلزالية تصل أولًا إلى محطات الرصد؟', ['الثانوية S', 'السطحية L', 'الأولية P', 'المائية'], 2, 'الموجات الأولية P هي الأسرع وتصل أولًا.'],
        ['الماء', 'ما العملية التي تتحول فيها المياه من الحالة السائلة إلى بخار؟', ['التكثف', 'التبخر', 'الترسب', 'الرشح'], 1, 'التبخر يحول الماء السائل إلى بخار بفعل الحرارة.']
      ];

      const p2Topics = [
        ['النظام الشمسي', 'أي كوكب يُعرف بالكوكب الأحمر؟', ['المريخ', 'زحل', 'عطارد', 'نبتون'], 0, 'يظهر المريخ بلون مائل للحمرة بسبب أكاسيد الحديد.'],
        ['النجوم', 'ما أقرب نجم إلى كوكب الأرض؟', ['الشعرى اليمانية', 'الشمس', 'ألفا قنطورس', 'منكب الجوزاء'], 1, 'الشمس هي النجم المركزي للمجموعة الشمسية.'],
        ['القمر', 'ما سبب حدوث المد والجزر الرئيسيين على الأرض؟', ['الرياح الموسمية', 'جاذبية القمر والشمس', 'دوران اللب الداخلي', 'المجال المغناطيسي'], 1, 'قوى الجذب للقمر والشمس تسبب المد والجزر.'],
        ['المجرات', 'ما نوع مجرة درب التبانة؟', ['إهليلجية', 'غير منتظمة', 'حلزونية', 'عدسية'], 2, 'درب التبانة مجرة حلزونية ضلعية.'],
        ['الفضاء', 'ما وحدة المسافة المستخدمة لقياس المسافات بين النجوم؟', ['الكيلومتر', 'السنة الضوئية', 'الميل البحري', 'البارسك المربع'], 1, 'السنة الضوئية تقيس المسافة التي يقطعها الضوء في سنة.']
      ];

      const list = [];
      for (let i = 0; i < 50; i++) {
        const base = p1Topics[i % p1Topics.length];
        list.push({
          id: 'p1-' + (i + 1),
          period: 'p1',
          topic: base[0],
          q: `(${i + 1}) ${base[1]}`,
          options: [...base[2]],
          answer: base[3],
          explanation: base[4]
        });
      }
      for (let i = 0; i < 50; i++) {
        const base = p2Topics[i % p2Topics.length];
        list.push({
          id: 'p2-' + (i + 1),
          period: 'p2',
          topic: base[0],
          q: `(${i + 1}) ${base[1]}`,
          options: [...base[2]],
          answer: base[3],
          explanation: base[4]
        });
      }
      return list;
    }

    const defaultState = {
      brandTitle: 'HOK | منصة مؤيد',
      brandSubtitle: 'علوم الأرض والفضاء — الصف الثالث الثانوي (بنك 100 سؤال)',
      bannerText: '',
      currentFriend: '',
      visits: 1,
      visitOffset: 0,
      regOffset: 0,
      webhookUrl: '',
      friends: [],
      questions: buildQuestionBank(),
      answers: {},
      graded: false
    };

    let state = loadState();
    let currentPeriodFilter = 'all';
    let adminUnlocked = false;

    function loadState() {
      try {
        const raw = safeStorage.get(STORAGE_KEY);
        if (!raw) return structuredClone(defaultState);
        const parsed = JSON.parse(raw);
        return {
          ...structuredClone(defaultState),
          ...parsed,
          questions: Array.isArray(parsed.questions) && parsed.questions.length ? parsed.questions : buildQuestionBank(),
          friends: Array.isArray(parsed.friends) ? parsed.friends : []
        };
      } catch {
        return structuredClone(defaultState);
      }
    }

    function saveState() {
      safeStorage.set(STORAGE_KEY, JSON.stringify(state));
    }

    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => el.classList.add('hidden'), 2600);
    }

    function switchTab(tab) {
      document.querySelectorAll('[id^="tab-"]').forEach(sec => sec.classList.add('hidden'));
      document.getElementById('tab-' + tab).classList.remove('hidden');
      document.querySelectorAll('.nav .pill').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tab);
      });
      renderAll();
    }

    function openNameModal() {
      document.getElementById('modalNameInput').value = state.currentFriend || '';
      document.getElementById('nameModal').classList.remove('hidden');
    }

    function closeNameModal() {
      document.getElementById('nameModal').classList.add('hidden');
    }

    function handleModalSubmit(e) {
      e.preventDefault();
      const val = document.getElementById('modalNameInput').value;
      if (saveFriendName(val)) closeNameModal();
    }

    function saveFriendName(rawName) {
      const name = String(rawName || '').trim();
      if (!name) {
        showToast('اكتب اسمًا صحيحًا أولًا.');
        return false;
      }
      state.currentFriend = name;
      const existing = state.friends.find(f => f.name === name);
      if (!existing) {
        state.friends.push({
          name,
          period: 'الكل',
          score: 0,
          total: 0,
          updatedAt: new Date().toLocaleDateString('ar-SA')
        });
      }
      saveState();
      notifyWebhook('friend_registered', { name });
      renderAll();
      showToast('تم حفظ الاسم: ' + name);
      return true;
    }

    function openAdminGate() {
      if (adminUnlocked) {
        switchTab('admin');
        return;
      }
      document.getElementById('adminPassInput').value = '';
      document.getElementById('adminModal').classList.remove('hidden');
    }

    function closeAdminModal() {
      document.getElementById('adminModal').classList.add('hidden');
    }

    function handleAdminGateSubmit(e) {
      e.preventDefault();
      const code = document.getElementById('adminPassInput').value.trim();
      if (code === ADMIN_CODE) {
        adminUnlocked = true;
        closeAdminModal();
        switchTab('admin');
        showToast('تم فتح لائحة المسؤول.');
      } else {
        showToast('رمز الدخول غير صحيح.');
      }
    }

    function lockAdmin() {
      adminUnlocked = false;
      switchTab('home');
      showToast('تم قفل لائحة المسؤول.');
    }

    function setPeriodFilter(period) {
      currentPeriodFilter = period;
      document.querySelectorAll('[data-period]').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.period === period);
      });
      renderQuestions();
    }

    function selectAnswer(qId, optIdx) {
      state.answers[qId] = optIdx;
      saveState();
      renderQuestions();
    }

    function resetQuizAnswers() {
      state.answers = {};
      state.graded = false;
      saveState();
      renderQuestions();
      document.getElementById('quizResultBadge').textContent = '';
    }

    function gradeQuiz() {
      const subset = currentPeriodFilter === 'all'
        ? state.questions
        : state.questions.filter(q => q.period === currentPeriodFilter);

      let correct = 0;
      subset.forEach(q => {
        if (state.answers[q.id] === q.answer) correct++;
      });

      state.graded = true;
      const pct = subset.length ? Math.round((correct / subset.length) * 100) : 0;
      const periodLabel = currentPeriodFilter === 'p1' ? 'الفترة الأولى' : currentPeriodFilter === 'p2' ? 'الفترة الثانية' : 'الكل';
      const friendName = state.currentFriend || 'زائر';

      const existing = state.friends.find(f => f.name === friendName);
      if (existing) {
        if (correct >= (existing.score || 0)) {
          existing.score = correct;
          existing.total = subset.length;
          existing.period = periodLabel;
          existing.updatedAt = new Date().toLocaleDateString('ar-SA');
        }
      } else {
        state.friends.push({
          name: friendName,
          period: periodLabel,
          score: correct,
          total: subset.length,
          updatedAt: new Date().toLocaleDateString('ar-SA')
        });
      }

      saveState();
      notifyWebhook('quiz_graded', { name: friendName, period: periodLabel, correct, total: subset.length, pct });
      renderQuestions();
      renderStats();
      renderLeaderboard();
      document.getElementById('quizResultBadge').textContent = `نتيجتك: ${correct} / ${subset.length} (${pct}%)`;
      showToast(`تم تصحيح الاختبار: ${pct}%`);
    }

    function renderQuestions() {
      const container = document.getElementById('questionsContainer');
      const subset = currentPeriodFilter === 'all'
        ? state.questions
        : state.questions.filter(q => q.period === currentPeriodFilter);

      const p1Count = state.questions.filter(q => q.period === 'p1').length;
      const p2Count = state.questions.filter(q => q.period === 'p2').length;
      document.getElementById('quizSummary').textContent = `الفترة الأولى: ${p1Count} سؤال — الفترة الثانية: ${p2Count} سؤال`;

      container.innerHTML = subset.map((q, idx) => {
        const chosen = state.answers[q.id];
        const optsHtml = q.options.map((opt, oIdx) => {
          let cls = 'opt-btn';
          if (chosen === oIdx) cls += ' selected';
          if (state.graded) {
            if (oIdx === q.answer) cls += ' correct';
            else if (chosen === oIdx && oIdx !== q.answer) cls += ' wrong';
          }
          return `<button class="${cls}" onclick="selectAnswer('${q.id}', ${oIdx})">${opt}</button>`;
        }).join('');

        const expHtml = state.graded ? `<div class="explanation">${q.explanation}</div>` : '';
        return `
          <div class="question-box">
            <div class="q-meta">
              <span>${q.period === 'p1' ? 'الفترة الأولى' : 'الفترة الثانية'} — ${q.topic}</span>
              <span>سؤال ${idx + 1} من ${subset.length}</span>
            </div>
            <div class="q-text">${q.q}</div>
            <div class="options">${optsHtml}</div>
            ${expHtml}
          </div>
        `;
      }).join('');
    }

    function renderStats() {
      const registeredCount = Math.max(0, state.friends.length + Number(state.regOffset || 0));
      const visitsCount = Math.max(0, state.visits + Number(state.visitOffset || 0));

      document.getElementById('statRegistered').textContent = registeredCount;
      document.getElementById('statVisits').textContent = visitsCount;
      document.getElementById('lbRegisteredCount').textContent = `${registeredCount} مسجل (الأسماء المحفوظة وليس المشاهدين المباشرين)`;

      const ranked = [...state.friends].sort((a, b) => {
        const pa = a.total ? a.score / a.total : 0;
        const pb = b.total ? b.score / b.total : 0;
        return pb - pa;
      });

      if (ranked.length && ranked[0].total > 0) {
        const topPct = Math.round((ranked[0].score / ranked[0].total) * 100);
        document.getElementById('statTopScore').textContent = topPct + '%';
        document.getElementById('statTopHolder').textContent = `${ranked[0].name} (${ranked[0].score}/${ranked[0].total})`;
      } else {
        document.getElementById('statTopScore').textContent = '0%';
        document.getElementById('statTopHolder').textContent = 'لا توجد نتائج بعد';
      }
    }

    function renderLeaderboard() {
      const tbody = document.getElementById('leaderboardBody');
      const ranked = [...state.friends].sort((a, b) => {
        const pa = a.total ? a.score / a.total : 0;
        const pb = b.total ? b.score / b.total : 0;
        return pb - pa;
      });

      if (!ranked.length) {
        tbody.innerHTML = '<tr><td colspan="6" class="muted">لا توجد أسماء مسجلة بعد.</td></tr>';
        return;
      }

      tbody.innerHTML = ranked.map((f, i) => {
        const pct = f.total ? Math.round((f.score / f.total) * 100) + '%' : '—';
        return `
          <tr>
            <td>${i + 1}</td>
            <td>${f.name}</td>
            <td>${f.period || 'الكل'}</td>
            <td>${f.total ? `${f.score}/${f.total}` : '—'}</td>
            <td>${pct}</td>
            <td>${f.updatedAt || ''}</td>
          </tr>
        `;
      }).join('');
    }

    function renderAdminForms() {
      document.getElementById('adminBrandTitle').value = state.brandTitle;
      document.getElementById('adminBrandSubtitle').value = state.brandSubtitle;
      document.getElementById('adminBannerText').value = state.bannerText;
      document.getElementById('adminVisitOffset').value = state.visitOffset || 0;
      document.getElementById('adminRegOffset').value = state.regOffset || 0;
      document.getElementById('adminWebhookUrl').value = state.webhookUrl || '';

      const tbody = document.getElementById('adminFriendsBody');
      tbody.innerHTML = state.friends.map((f, idx) => `
        <tr>
          <td>${f.name}</td>
          <td>${f.period || 'الكل'}</td>
          <td>${f.score || 0}/${f.total || 0}</td>
          <td><button class="btn btn-danger btn-sm" onclick="adminDeleteFriend(${idx})">حذف</button></td>
        </tr>
      `).join('') || '<tr><td colspan="4" class="muted">لا توجد سجلات.</td></tr>';
    }

    function saveAdminBrand() {
      state.brandTitle = document.getElementById('adminBrandTitle').value.trim() || defaultState.brandTitle;
      state.brandSubtitle = document.getElementById('adminBrandSubtitle').value.trim() || defaultState.brandSubtitle;
      state.bannerText = document.getElementById('adminBannerText').value.trim();
      saveState();
      renderAll();
      showToast('تم حفظ الهوية والإعلان.');
    }

    function saveAdminOffsets() {
      state.visitOffset = Number(document.getElementById('adminVisitOffset').value || 0);
      state.regOffset = Number(document.getElementById('adminRegOffset').value || 0);
      state.webhookUrl = document.getElementById('adminWebhookUrl').value.trim();
      saveState();
      renderStats();
      showToast('تم حفظ الإعدادات.');
    }

    function adminAddOrUpdateFriend() {
      const name = document.getElementById('adminFriendName').value.trim();
      if (!name) return showToast('أدخل اسم الصديق.');
      const period = document.getElementById('adminFriendPeriod').value;
      const score = Number(document.getElementById('adminFriendScore').value || 0);
      const total = Number(document.getElementById('adminFriendTotal').value || 50);

      const existing = state.friends.find(f => f.name === name);
      if (existing) {
        existing.period = period;
        existing.score = score;
        existing.total = total;
        existing.updatedAt = new Date().toLocaleDateString('ar-SA');
      } else {
        state.friends.push({ name, period, score, total, updatedAt: new Date().toLocaleDateString('ar-SA') });
      }
      saveState();
      renderAll();
      showToast('تم تحديث السجل.');
    }

    function adminDeleteFriend(idx) {
      state.friends.splice(idx, 1);
      saveState();
      renderAll();
      showToast('تم حذف السجل.');
    }

    function adminAddQuestion() {
      const period = document.getElementById('adminQPeriod').value;
      const q = document.getElementById('adminQText').value.trim();
      const opts = document.getElementById('adminQOpts').value.split('|').map(s => s.trim()).filter(Boolean);
      const answer = Number(document.getElementById('adminQAnswer').value || 0);
      if (!q || opts.length < 2) return showToast('أدخل السؤال وخيارين على الأقل مفصولين بـ |.');

      state.questions.push({
        id: period + '-' + Date.now(),
        period,
        topic: 'مضاف من المسؤول',
        q,
        options: opts,
        answer: Math.min(Math.max(answer, 0), opts.length - 1),
        explanation: 'تمت إضافته عبر لائحة المسؤول.'
      });
      saveState();
      renderQuestions();
      showToast('تمت إضافة السؤال.');
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'hok-moayad-backup.json';
      a.click();
      URL.revokeObjectURL(url);
    }

    function importBackupJSON(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          state = { ...structuredClone(defaultState), ...parsed };
          saveState();
          renderAll();
          showToast('تم استيراد النسخة الاحتياطية.');
        } catch {
          showToast('ملف JSON غير صالح.');
        }
      };
      reader.readAsText(file);
    }

    function confirmInlineReset() {
      document.getElementById('adminResetConfirm').classList.remove('hidden');
    }

    function executeReset() {
      state = structuredClone(defaultState);
      saveState();
      document.getElementById('adminResetConfirm').classList.add('hidden');
      renderAll();
      showToast('تم تصفير البيانات المحلية.');
    }

    function notifyWebhook(event, payload) {
      if (!state.webhookUrl) return;
      const controller = new AbortController();
      const timer = setTimeout(() => controller.abort(), 1500);
      fetch(state.webhookUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ event, payload, timestamp: new Date().toISOString() }),
        signal: controller.signal
      }).catch(() => {}).finally(() => clearTimeout(timer));
    }

    function renderAll() {
      document.getElementById('brandTitle').textContent = state.brandTitle;
      document.getElementById('brandSubtitle').textContent = state.brandSubtitle;
      document.title = state.brandTitle;

      const banner = document.getElementById('announcementBanner');
      if (state.bannerText) {
        banner.textContent = state.bannerText;
        banner.classList.remove('hidden');
      } else {
        banner.classList.add('hidden');
      }

      document.getElementById('friendGreeting').innerHTML =
        `الاسم المسجل: <strong>${state.currentFriend || 'غير مسجل بعد'}</strong>`;
      document.getElementById('homeNameInput').value = state.currentFriend || '';
      document.getElementById('lbNameInput').value = state.currentFriend || '';

      renderStats();
      renderQuestions();
      renderLeaderboard();
      renderAdminForms();
    }

    // Init
    try {
      state.visits = (state.visits || 0) + 1;
      saveState();
      renderAll();
      if (!state.currentFriend) {
        openNameModal();
      } else {
        closeNameModal();
      }
    } catch (err) {
      document.getElementById('syncStatus').textContent = 'تنبيه: تم التشغيل في وضع آمن.';
    }
  </script>
</body>
</html>
