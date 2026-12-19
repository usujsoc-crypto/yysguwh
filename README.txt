<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>مؤسسة الوليد للإنسانية – بوابة المساعدات المباشرة</title>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #071911;
      --bg-card: #102a1d;
      --bg-input: #23332b;
      --green-header: #064e2b;
      --green-btn-top: #2ea55f;
      --green-btn-bot: #166a39;
      --green-submit: #25d366;
      --gold: #eab308;
      --gold-light: #facc15;
      --text-white: #f8fafc;
      --text-muted: #cbd5e1;
      --border-soft: rgba(255, 255, 255, 0.12);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Tajawal', sans-serif;
    }

    body {
      background-color: var(--bg-dark);
      color: var(--text-white);
      line-height: 1.6;
      overflow-x: hidden;
    }

    /* Header */
    header {
      background-color: var(--green-header);
      padding: 12px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 1000;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
    }

    .logo-badge {
      background: #ffffff;
      color: #064e2b;
      padding: 6px 14px;
      border-radius: 999px;
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 800;
      font-size: 0.95rem;
      text-decoration: none;
    }

    .logo-icon {
      background: #0b6b3a;
      color: #fff;
      width: 28px;
      height: 22px;
      border-radius: 4px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.75rem;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .lang-btn {
      background: transparent;
      border: 1.5px solid var(--gold);
      color: #fff;
      padding: 4px 12px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .menu-btn {
      background: transparent;
      border: none;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .menu-btn span {
      display: block;
      width: 26px;
      height: 3px;
      background-color: var(--gold);
      border-radius: 2px;
    }

    /* Sidebar Drawer */
    .drawer-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      z-index: 1999;
      display: none;
    }

    .drawer-overlay.active {
      display: block;
    }

    .drawer {
      position: fixed;
      top: 0;
      left: -300px;
      width: 270px;
      height: 100vh;
      background-color: #161614;
      z-index: 2000;
      transition: left 0.3s ease;
      padding: 20px 16px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      box-shadow: 4px 0 20px rgba(0, 0, 0, 0.6);
    }

    .drawer.active {
      left: 0;
    }

    .drawer-close {
      align-self: flex-end;
      background: transparent;
      border: none;
      color: #fff;
      font-size: 1.6rem;
      cursor: pointer;
      margin-bottom: 10px;
    }

    .drawer a {
      text-decoration: none;
      color: #fff;
      padding: 12px 14px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 1rem;
      font-weight: 500;
      transition: background 0.2s;
    }

    .drawer a.active-link {
      background: #2f2a15;
      color: var(--gold-light);
      font-weight: 700;
    }

    .drawer a:hover {
      background: rgba(255, 255, 255, 0.08);
    }

    /* Container */
    .container {
      max-width: 600px;
      margin: 0 auto;
      padding: 16px;
    }

    /* Hero Card */
    .hero {
      background: linear-gradient(180deg, rgba(16, 42, 29, 0.92), rgba(7, 25, 17, 0.95));
      border: 1px solid var(--border-soft);
      border-radius: 18px;
      padding: 36px 20px;
      text-align: center;
      margin-bottom: 20px;
    }

    .hero h1 {
      color: var(--gold);
      font-size: 1.65rem;
      font-weight: 800;
      line-height: 1.45;
      margin-bottom: 14px;
    }

    .hero p {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    /* Action Buttons Grid */
    .quick-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 22px;
    }

    .quick-btn {
      background: linear-gradient(180deg, var(--green-btn-top), var(--green-btn-bot));
      color: #fff;
      text-decoration: none;
      text-align: center;
      padding: 14px 10px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.95rem;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
      border: none;
      cursor: pointer;
    }

    /* Project Cards */
    .project-card {
      background-color: #161c18;
      border-radius: 16px;
      overflow: hidden;
      margin-bottom: 18px;
      border: 1px solid var(--border-soft);
    }

    .project-card img {
      width: 100%;
      height: 190px;
      object-fit: cover;
      display: block;
    }

    .project-card .card-body {
      padding: 16px;
    }

    .project-card h3 {
      color: var(--gold);
      font-size: 1.2rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .project-card p {
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    /* Form Section */
    .form-section {
      background-color: #0e1e15;
      border: 1px solid var(--border-soft);
      border-radius: 18px;
      padding: 24px 18px;
      margin-bottom: 30px;
    }

    .form-section h2 {
      color: var(--gold);
      text-align: center;
      font-size: 1.5rem;
      font-weight: 800;
      margin-bottom: 14px;
    }

    .note-box {
      background-color: #1a2a21;
      border: 1px solid rgba(255, 255, 255, 0.14);
      border-radius: 12px;
      padding: 12px 14px;
      text-align: center;
      font-size: 0.88rem;
      color: #e2e8f0;
      margin-bottom: 20px;
    }

    .form-group {
      margin-bottom: 16px;
    }

    .form-group label {
      display: block;
      font-weight: 700;
      margin-bottom: 6px;
      font-size: 0.95rem;
      color: #fff;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%;
      background-color: var(--bg-input);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 10px;
      padding: 13px 14px;
      color: #fff;
      font-size: 0.95rem;
      outline: none;
    }

    .form-group input::placeholder,
    .form-group textarea::placeholder {
      color: #94a3b8;
    }

    .form-group input:focus,
    .form-group select:focus,
    .form-group textarea:focus {
      border-color: var(--gold);
    }

    .submit-btn {
      width: 100%;
      background: linear-gradient(90deg, #16a34a, #22c55e);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 15px;
      font-size: 1.1rem;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      margin-top: 10px;
    }

    /* Tracking Modal */
    .modal {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.75);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 3000;
      padding: 16px;
    }

    .modal.active {
      display: flex;
    }

    .modal-content {
      background: #102a1d;
      border: 1px solid var(--gold);
      border-radius: 16px;
      padding: 22px;
      width: 100%;
      max-width: 400px;
      text-align: center;
    }

    .modal-content h3 {
      color: var(--gold);
      margin-bottom: 12px;
    }

    .modal-content input {
      width: 100%;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid var(--border-soft);
      background: var(--bg-input);
      color: #fff;
      margin-bottom: 12px;
      text-align: center;
    }

    .modal-close {
      margin-top: 10px;
      background: transparent;
      border: 1px solid var(--text-muted);
      color: #fff;
      padding: 8px 18px;
      border-radius: 999px;
      cursor: pointer;
    }

    /* Floating Button */
    .install-fab {
      position: fixed;
      bottom: 18px;
      left: 18px;
      background: linear-gradient(180deg, #2ea55f, #166a39);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 10px 18px;
      font-weight: 700;
      font-size: 0.9rem;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.45);
      cursor: pointer;
      z-index: 900;
    }

    .footer {
      text-align: center;
      padding: 16px;
      color: #94a3b8;
      font-size: 0.85rem;
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <a href="#home" class="logo-badge">
      <span>الوليد للإنسانية</span>
      <span class="logo-icon">✔</span>
    </a>
    <div class="header-actions">
      <button class="lang-btn" onclick="alert('Language switcher placeholder')">EN</button>
      <button class="menu-btn" onclick="toggleDrawer(true)" aria-label="القائمة">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>
  </header>

  <!-- Sidebar Drawer -->
  <div class="drawer-overlay" id="drawerOverlay" onclick="toggleDrawer(false)"></div>
  <nav class="drawer" id="drawer">
    <button class="drawer-close" onclick="toggleDrawer(false)">×</button>
    <a href="#home" class="active-link" onclick="toggleDrawer(false)">🏠 الرئيسية</a>
    <a href="#aid-form" onclick="toggleDrawer(false)">📄 نموذج التسجيل</a>
    <a href="#projects" onclick="toggleDrawer(false)">📁 المشاريع</a>
    <a href="#aid-form" onclick="toggleDrawer(false)">🤝 المساعدات</a>
    <a href="#" onclick="openModal('trackModal'); toggleDrawer(false);">🔎 متابعة طلب</a>
    <a href="https://wa.me/963941394702" target="_blank">💬 تواصل بالواتس</a>
    <a href="https://wa.me/963941394702?text=مرحباً%20أريد%20التحدث%20مع%20الإدارة" target="_blank">🗨️ المحادثة المباشرة مع الإدارة</a>
    <a href="#" onclick="openModal('statsModal'); toggleDrawer(false);">📊 إحصائياتنا</a>
  </nav>

  <!-- Main Content -->
  <div class="container" id="home">
    <!-- Hero -->
    <section class="hero">
      <h1>مؤسسة الوليد للإنسانية – بوابة المساعدات المباشرة</h1>
      <p>استعراض المشاريع والدعم والتسجيل المباشر في صفحة واحدة.</p>
    </section>

    <!-- Quick Actions -->
    <div class="quick-grid">
      <a href="#aid-form" class="quick-btn">تقديم طلب مساعدة</a>
      <button class="quick-btn" onclick="openModal('trackModal')">تتبع معاملتك</button>
      <a href="https://wa.me/963941394702?text=مرحباً%20أريد%20التحدث%20مع%20الإدارة" target="_blank" class="quick-btn">المحادثة المباشرة مع الإدارة</a>
      <button class="quick-btn" onclick="openModal('statsModal')">إحصائياتنا</button>
    </div>

    <!-- Projects Section -->
    <section id="projects">
      <div class="project-card">
        <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=800&q=80" alt="مشاريع الإسكان">
        <div class="card-body">
          <h3>مشاريع الإسكان</h3>
          <p>وحدات سكنية للأسر.</p>
        </div>
      </div>

      <div class="project-card">
        <img src="https://images.unsplash.com/photo-1580519542036-c47de6196ba5?auto=format&fit=crop&w=800&q=80" alt="تسليم وتخصيص">
        <div class="card-body">
          <h3>تسليم وتخصيص</h3>
          <p>حلول متكاملة ومباشرة.</p>
        </div>
      </div>

      <div class="project-card">
        <img src="https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?auto=format&fit=crop&w=800&q=80" alt="خدماتنا الإنسانية">
        <div class="card-body">
          <h3>خدماتنا الإنسانية</h3>
          <p>تجهيز الاحتياجات الأساسية.</p>
        </div>
      </div>
    </section>

    <!-- Aid Form -->
    <section class="form-section" id="aid-form">
      <h2>نموذج طلب مساعدة</h2>
      <div class="note-box">
        💡 بعد إرسال الطلب سيتم حفظ بياناتك وإصدار رقم معاملة وفتح واتساب مباشرة.
      </div>

      <form id="requestForm">
        <div class="form-group">
          <label>الاسم الكامل:</label>
          <input type="text" id="fullName" placeholder="الاسم الرباعي كما في الهوية" required>
        </div>

        <div class="form-group">
          <label>رقم الجوال:</label>
          <input type="tel" id="phone" placeholder="مثال: 966500000000" required>
        </div>

        <div class="form-group">
          <label>البريد الإلكتروني (اختياري):</label>
          <input type="email" id="email" placeholder="example@domain.com (اختياري)">
        </div>

        <div class="form-group">
          <label>رقم الهوية:</label>
          <input type="text" id="nationalId" placeholder="رقم الهوية الوطنية أو الإقامة" required>
        </div>

        <div class="form-group">
          <label>رقم الحساب أو الآيبان:</label>
          <input type="text" id="iban" placeholder="رقم الحساب البنكي (IBAN)" required>
        </div>

        <div class="form-group">
          <label>اسم البنك:</label>
          <input type="text" id="bankName" placeholder="مثال: البنك الأهلي، بنك الراجحي..." required>
        </div>

        <div class="form-group">
          <label>الدولة:</label>
          <input type="text" id="country" placeholder="مكان الإقامة الحالية" required>
        </div>

        <div class="form-group">
          <label>نوع المساعدة:</label>
          <select id="aidType" required>
            <option value="">-- اختر نوع المساعدة المطلوب --</option>
            <option value="مساعدة مالية">مساعدة مالية</option>
            <option value="مساعدة سكنية">مساعدة سكنية</option>
            <option value="تأمين سيارة">تأمين سيارة</option>
            <option value="سداد ديون">سداد ديون</option>
            <option value="علاج ومستشفيات">علاج ومستشفيات</option>
          </select>
        </div>

        <div class="form-group">
          <label>تفاصيل الطلب (اختياري):</label>
          <textarea id="details" rows="4" placeholder="يمكنك كتابة شرح موجز عن حالتك (اختياري)"></textarea>
        </div>

        <button type="submit" class="submit-btn">إرسال الطلب ◄</button>
      </form>
    </section>

    <div class="footer">
      جميع الحقوق محفوظة © 2026
    </div>
  </div>

  <!-- Track Modal -->
  <div class="modal" id="trackModal">
    <div class="modal-content">
      <h3>تتبع معاملتك</h3>
      <input type="text" id="trackInput" placeholder="أدخل رقم المعاملة">
      <button class="quick-btn" style="width:100%" onclick="trackRequest()">بحث</button>
      <p id="trackResult" style="margin-top:12px; font-size:0.9rem; color:#facc15;"></p>
      <button class="modal-close" onclick="closeModal('trackModal')">إغلاق</button>
    </div>
  </div>

  <!-- Stats Modal -->
  <div class="modal" id="statsModal">
    <div class="modal-content">
      <h3>إحصائياتنا</h3>
      <p style="margin:8px 0;">عدد الطلبات المسجلة محلياً: <strong id="localCount">0</strong></p>
      <p style="margin:8px 0; color:#cbd5e1;">المشاريع النشطة: <strong>+120 مشروع</strong></p>
      <button class="modal-close" onclick="closeModal('statsModal')">إغلاق</button>
    </div>
  </div>

  <!-- Floating Button -->
  <button class="install-fab" onclick="alert('لإضافة الصفحة للشاشة الرئيسية: افتح قائمة المتصفح واختر (إضافة إلى الشاشة الرئيسية).')">
    ↓ تثبيت التطبيق
  </button>

  <script>
    const WHATSAPP_NUMBER = "963941394702";

    function toggleDrawer(open) {
      document.getElementById('drawer').classList.toggle('active', open);
      document.getElementById('drawerOverlay').classList.toggle('active', open);
    }

    function openModal(id) {
      document.getElementById(id).classList.add('active');
      if (id === 'statsModal') {
        const saved = JSON.parse(localStorage.getItem('aidRequests') || '[]');
        document.getElementById('localCount').textContent = saved.length;
      }
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove('active');
    }

    function trackRequest() {
      const ref = document.getElementById('trackInput').value.trim();
      const result = document.getElementById('trackResult');
      const saved = JSON.parse(localStorage.getItem('aidRequests') || '[]');
      const found = saved.find(item => item.ref === ref);
      if (found) {
        result.textContent = `تم العثور على الطلب (${found.ref}) باسم: ${found.fullName} – الحالة: قيد المراجعة.`;
      } else {
        result.textContent = 'لم يتم العثور على رقم المعاملة في هذا الجهاز.';
      }
    }

    document.getElementById('requestForm').addEventListener('submit', function(e) {
      e.preventDefault();

      const refNumber = "AID-" + Math.floor(100000 + Math.random() * 900000);
      const data = {
        ref: refNumber,
        fullName: document.getElementById('fullName').value.trim(),
        phone: document.getElementById('phone').value.trim(),
        email: document.getElementById('email').value.trim() || 'غير محدد',
        nationalId: document.getElementById('nationalId').value.trim(),
        iban: document.getElementById('iban').value.trim(),
        bankName: document.getElementById('bankName').value.trim(),
        country: document.getElementById('country').value.trim(),
        aidType: document.getElementById('aidType').value,
        details: document.getElementById('details').value.trim() || 'لا توجد تفاصيل إضافية'
      };

      const saved = JSON.parse(localStorage.getItem('aidRequests') || '[]');
      saved.push(data);
      localStorage.setItem('aidRequests', JSON.stringify(saved));

      const message =
`طلب مساعدة جديد
رقم المعاملة: ${data.ref}
الاسم الكامل: ${data.fullName}
رقم الجوال: ${data.phone}
البريد الإلكتروني: ${data.email}
رقم الهوية: ${data.nationalId}
رقم الحساب/الآيبان: ${data.iban}
اسم البنك: ${data.bankName}
الدولة: ${data.country}
نوع المساعدة: ${data.aidType}
تفاصيل الطلب: ${data.details}`;

      const whatsappUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
      window.open(whatsappUrl, '_blank');
    });
  </script>
</body>
</html>



