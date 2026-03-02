<!doctype html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>مبادرة نافس التفاعلية الرقمية | إعداد: ماجدة الزهراني</title>
  <meta name="description" content="مبادرة نافس التفاعلية الرقمية - صفحة تفاعلية (أهداف، خطة، موارد، متابعة، شهادة) إعداد: ماجدة الزهراني" />
  <style>
    :root{
      --bg1:#070713;
      --bg2:#0b0b18;
      --card:rgba(255,255,255,.06);
      --card2:rgba(255,255,255,.085);
      --line:rgba(255,255,255,.12);
      --text:rgba(255,255,255,.92);
      --muted:rgba(255,255,255,.68);

      --p1:#a78bfa; /* lavender */
      --p2:#60a5fa; /* blue */
      --p3:#f472b6; /* pink */
      --ok:#34d399;
      --bad:#fb7185;

      --radius:22px;
      --shadow: 0 18px 60px rgba(0,0,0,.45);
      --font: ui-sans-serif, system-ui, -apple-system, "Segoe UI", "Tajawal", "Cairo", Arial, sans-serif;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:var(--font);
      color:var(--text);
      background:
        radial-gradient(1200px 600px at 15% 8%, rgba(167,139,250,.25), transparent 55%),
        radial-gradient(900px 500px at 85% 12%, rgba(96,165,250,.22), transparent 55%),
        radial-gradient(800px 500px at 60% 80%, rgba(244,114,182,.14), transparent 55%),
        linear-gradient(180deg, var(--bg1), var(--bg2));
      min-height:100vh;
    }
    a{color:inherit;text-decoration:none}
    .container{width:min(1120px,92vw);margin:0 auto}

    /* Top */
    .top{
      position:sticky;top:0;z-index:50;
      backdrop-filter:blur(12px);
      background:rgba(10,10,18,.55);
      border-bottom:1px solid var(--line);
    }
    .top .row{
      display:flex;align-items:center;justify-content:space-between;
      gap:12px;padding:12px 0;
    }
    .brand{display:flex;align-items:center;gap:10px;cursor:pointer}
    .logo{
      width:40px;height:40px;border-radius:14px;
      background:linear-gradient(135deg, rgba(167,139,250,.95), rgba(96,165,250,.88), rgba(244,114,182,.78));
      box-shadow: 0 16px 36px rgba(167,139,250,.18);
    }
    .brand b{display:block;font-weight:950;letter-spacing:.2px}
    .brand small{color:var(--muted);font-weight:750}
    .actions{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
    .btn{
      border:1px solid var(--line);
      background:rgba(255,255,255,.06);
      color:var(--text);
      padding:10px 14px;border-radius:999px;
      display:inline-flex;align-items:center;gap:10px;
      cursor:pointer;transition:.18s ease;
      font-weight:850;white-space:nowrap;
    }
    .btn:hover{transform:translateY(-1px);background:rgba(255,255,255,.09)}
    .btn.primary{
      border-color:transparent;
      background:linear-gradient(135deg, rgba(167,139,250,.95), rgba(96,165,250,.9));
      box-shadow: 0 18px 44px rgba(96,165,250,.12);
    }

    /* Hero */
    header{
      padding:34px 0 14px;
    }
    .hero{
      display:grid;grid-template-columns:1.2fr .8fr;gap:14px;
    }
    .panel{
      background:linear-gradient(180deg, rgba(255,255,255,.075), rgba(255,255,255,.04));
      border:1px solid var(--line);
      border-radius:var(--radius);
      box-shadow:var(--shadow);
      padding:20px;
      position:relative;overflow:hidden;
    }
    .glow{
      position:absolute;inset:auto -160px -180px auto;
      width:420px;height:420px;border-radius:50%;
      background:
        radial-gradient(circle at 35% 35%, rgba(167,139,250,.25), transparent 60%),
        radial-gradient(circle at 55% 45%, rgba(96,165,250,.22), transparent 62%),
        radial-gradient(circle at 45% 65%, rgba(244,114,182,.14), transparent 62%);
      filter:blur(5px);pointer-events:none;
    }
    .kicker{
      display:inline-flex;align-items:center;gap:10px;
      padding:7px 12px;border-radius:999px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      color:var(--muted);font-weight:900;font-size:13px;
    }
    h1{
      margin:14px 0 8px;
      font-size:clamp(24px,3.3vw,44px);
      line-height:1.12;
    }
    .sub{
      margin:0;color:var(--muted);
      line-height:1.9;font-weight:650;font-size:15px;
    }
    .tags{display:flex;flex-wrap:wrap;gap:10px;margin-top:14px}
    .tag{
      padding:8px 12px;border-radius:999px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      color:var(--muted);font-weight:800;font-size:13px;
    }

    /* Tabs */
    .tabsWrap{margin-top:14px}
    .tabs{
      display:flex;flex-wrap:wrap;gap:10px;
      background:rgba(255,255,255,.04);
      border:1px solid var(--line);
      border-radius:999px;
      padding:8px;
    }
    .tab{
      padding:10px 14px;border-radius:999px;
      border:1px solid transparent;
      color:var(--muted);font-weight:900;
      cursor:pointer;transition:.15s ease;
      background:transparent;
    }
    .tab:hover{color:var(--text);background:rgba(255,255,255,.06)}
    .tab.active{
      color:var(--text);
      background:linear-gradient(135deg, rgba(167,139,250,.35), rgba(96,165,250,.25));
      border-color:rgba(255,255,255,.08);
    }

    /* Cards */
    section{padding:16px 0}
    .grid2{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
    .grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .card{
      background:rgba(255,255,255,.05);
      border:1px solid var(--line);
      border-radius:18px;
      padding:16px;
    }
    .pill{
      display:inline-flex;align-items:center;gap:8px;
      padding:6px 10px;border-radius:999px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      color:var(--muted);font-weight:900;font-size:12px;
      margin-bottom:10px;
    }
    .card h3{margin:0 0 8px;font-size:16px}
    .card p{margin:0;color:var(--muted);line-height:1.85;font-weight:650;font-size:14px}

    /* Steps */
    .steps{display:grid;gap:10px}
    .step{
      display:flex;gap:12px;align-items:flex-start;
      padding:14px;border-radius:18px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
    }
    .num{
      width:34px;height:34px;border-radius:12px;
      display:grid;place-items:center;
      background:linear-gradient(135deg, rgba(167,139,250,.95), rgba(96,165,250,.88));
      font-weight:950;
    }
    .step b{display:block;margin-bottom:4px}
    .step small{display:block;color:var(--muted);font-weight:700;line-height:1.7}

    /* Resource rows */
    .resource{
      display:flex;align-items:center;justify-content:space-between;
      gap:10px;padding:14px;border-radius:18px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
    }
    .resource .left{display:flex;flex-direction:column;gap:4px}
    .resource .left b{font-size:15px}
    .resource .left span{color:var(--muted);font-weight:700;font-size:13px;line-height:1.6}

    /* Tracker */
    .checkrow{
      display:flex;align-items:center;justify-content:space-between;
      gap:10px;padding:12px 14px;border-radius:16px;
      border:1px solid var(--line);background:rgba(255,255,255,.04);
    }
    label{display:flex;align-items:center;gap:10px;cursor:pointer;font-weight:850}
    input[type="checkbox"]{width:18px;height:18px;accent-color:#a78bfa}
    .badge{
      padding:6px 10px;border-radius:999px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.03);
      color:var(--muted);
      font-weight:950;font-size:12px;white-space:nowrap;
    }

    /* Stats */
    .statGrid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
    .stat{
      background:rgba(255,255,255,.05);
      border:1px solid var(--line);
      border-radius:18px;padding:14px;
    }
    .stat strong{display:block;font-size:22px;margin-bottom:6px}
    .stat span{color:var(--muted);font-weight:750;font-size:13px;line-height:1.6}
    .bar{height:8px;background:rgba(255,255,255,.08);border-radius:999px;margin-top:10px;overflow:hidden}
    .bar i{display:block;height:100%;width:0%;
      background:linear-gradient(90deg, rgba(167,139,250,.95), rgba(96,165,250,.9));
      border-radius:999px;
    }

    /* Quiz */
    .q{display:grid;gap:10px}
    .q .item{
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      border-radius:18px;padding:14px;
    }
    .opts{display:grid;gap:8px;margin-top:10px}
    .opt{
      border:1px solid var(--line);
      border-radius:14px;padding:10px 12px;
      background:rgba(255,255,255,.03);
      cursor:pointer;font-weight:850;color:var(--muted);
      transition:.15s ease;
    }
    .opt:hover{background:rgba(255,255,255,.06);color:var(--text)}
    .opt.correct{border-color:rgba(52,211,153,.45);background:rgba(52,211,153,.12);color:var(--text)}
    .opt.wrong{border-color:rgba(251,113,133,.45);background:rgba(251,113,133,.12);color:var(--text)}

    /* Notes */
    textarea{
      width:100%;margin-top:10px;
      border-radius:16px;padding:12px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      color:var(--text);
      font-family:var(--font);
      font-weight:750;line-height:1.7;resize:vertical;
    }
    input[type="text"], select{
      width:100%;
      border-radius:16px;padding:12px;
      border:1px solid var(--line);
      background:rgba(255,255,255,.04);
      color:var(--text);
      font-family:var(--font);
      font-weight:850;
    }

    /* Pages */
    .page{display:none}
    .page.active{display:block}

    /* Footer */
    footer{
      padding:26px 0 40px;
      color:var(--muted);font-weight:750;
      border-top:1px solid var(--line);
      margin-top:14px;
    }

    /* Print */
    @media print{
      .top, .noPrint{display:none !important}
      body{background:#fff;color:#111}
      .panel,.card,.resource,.step,.checkrow,.q .item,.stat{
        box-shadow:none !important;
        background:#fff !important;
        border:1px solid #ddd !important;
        color:#111 !important;
      }
      .pill,.tag{border:1px solid #ddd !important;background:#fff !important;color:#444 !important}
    }
    @media (max-width: 900px){
      .hero{grid-template-columns:1fr}
      .grid2{grid-template-columns:1fr}
      .grid3{grid-template-columns:1fr}
    }
  </style>
</head>

<body>
  <!-- Top -->
  <div class="top">
    <div class="container">
      <div class="row">
        <div class="brand" onclick="goTop()">
          <div class="logo" aria-hidden="true"></div>
          <div>
            <b>مبادرة نافس التفاعلية الرقمية</b>
            <small>إعداد: ماجدة الزهراني</small>
          </div>
        </div>

        <div class="actions noPrint">
          <button class="btn" onclick="window.print()">🖨️ طباعة / PDF</button>
          <button class="btn primary" onclick="sharePage()">🔗 مشاركة</button>
        </div>
      </div>
    </div>
  </div>

  <!-- Hero -->
  <header>
    <div class="container">
      <div class="hero">
        <div class="panel">
          <div class="glow" aria-hidden="true"></div>

          <div class="kicker">✨ صفحة تفاعلية مثل Canva • تبويبات • متابعة • شهادة • حفظ تلقائي</div>
          <h1>مبادرة نافس التفاعلية الرقمية</h1>
          <p class="sub">
            قالب جاهز لعرض مبادرتك بشكل “موقع” تفاعلي: تعريف، أهداف، خطة تنفيذ، موارد وروابط،
            متابعة إنجاز، اختبار سريع، ونموذج شهادة.
            <br><span style="opacity:.95">كل شيء باسمك: <b>ماجدة الزهراني</b></span>
          </p>

          <div class="tags">
            <span class="tag">🏫 المدرسة: ابتدائية 83 للطفولة المبكرة</span>
            <span class="tag">👩‍💼 القائدة: أمل عمر خلف الزايدي</span>
            <span class="tag" id="today">📅 اليوم: —</span>
          </div>

          <div class="tabsWrap noPrint">
            <div class="tabs" role="tablist" aria-label="تبويبات المبادرة">
              <button class="tab active" data-page="p1" role="tab">🏷️ التعريف</button>
              <button class="tab" data-page="p2" role="tab">🎯 الأهداف</button>
              <button class="tab" data-page="p3" role="tab">🗺️ الخطة</button>
              <button class="tab" data-page="p4" role="tab">📚 الموارد</button>
              <button class="tab" data-page="p5" role="tab">✅ المتابعة</button>
              <button class="tab" data-page="p6" role="tab">🧠 اختبار</button>
              <button class="tab" data-page="p7" role="tab">📜 شهادة</button>
            </div>
          </div>
        </div>

        <div class="panel">
          <div class="kicker">📊 مؤشرات فورية</div>
          <div class="statGrid" style="margin-top:12px">
            <div class="stat">
              <strong id="done">0</strong>
              <span>مهام منجزة</span>
              <div class="bar"><i id="bar1"></i></div>
            </div>
            <div class="stat">
              <strong id="pct">0%</strong>
              <span>نسبة الإنجاز</span>
              <div class="bar"><i id="bar2"></i></div>
            </div>
            <div class="stat">
              <strong>⭐</strong>
              <span>تحفيز: نقاط + شارات + شهادات</span>
              <div class="bar"><i style="width:62%"></i></div>
            </div>
            <div class="stat">
              <strong>📌</strong>
              <span>قابلة للتعديل حسب الصف/الشعبة</span>
              <div class="bar"><i style="width:70%"></i></div>
            </div>
          </div>

          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn primary" onclick="celebrate()">🎉 تهنئة</button>
            <button class="btn" onclick="fillDemo()">✨ مثال</button>
            <button class="btn" onclick="resetTracker()">🧹 تصفير</button>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- Pages -->
  <main class="container">

    <!-- التعريف -->
    <section id="p1" class="page active" aria-label="التعريف">
      <div class="grid2">
        <div class="card">
          <div class="pill">🏷️ التعريف</div>
          <h3>وصف المبادرة</h3>
          <p>
            مبادرة تربوية رقمية تهدف إلى رفع الاستعداد وتحسين نواتج التعلم عبر
            تدريب قصير ومنتظم، متابعة أسبوعية، وتحفيز مستمر داخل الصف وخارجه.
          </p>
        </div>
        <div class="card">
          <div class="pill">👥 الفئة المستهدفة</div>
          <h3>طلاب/طالبات المرحلة المستهدفة</h3>
          <p>
            عدّلي هنا الصف/الشعبة (مثلاً: ثالث/سادس) + تحديد المحاور (قراءة/رياضيات/علوم)
            بما يناسب احتياجك.
          </p>
        </div>
      </div>

      <div class="grid3" style="margin-top:12px">
        <div class="card">
          <div class="pill">💎 قيمة مضافة</div>
          <h3>تفاعل ومتابعة</h3>
          <p>مؤشرات إنجاز + حفظ تلقائي + طباعة PDF لملف المبادرات.</p>
        </div>
        <div class="card">
          <div class="pill">🤝 شراكة</div>
          <h3>ولي الأمر</h3>
          <p>رسائل قصيرة + نموذج متابعة + تعزيز المشاركة المنزلية.</p>
        </div>
        <div class="card">
          <div class="pill">📈 قياس</div>
          <h3>تشخيص وتحسين</h3>
          <p>قياس قبلي/بعدي + تحليل النتائج + تحسين أسبوعي.</p>
        </div>
      </div>
    </section>

    <!-- الأهداف -->
    <section id="p2" class="page" aria-label="الأهداف">
      <div class="grid3">
        <div class="card">
          <div class="pill">🎯 هدف 1</div>
          <h3>رفع متوسط الأداء</h3>
          <p>زيادة متوسط نتائج المهارات الأساسية عبر تدريب أسبوعي منتظم ومهام قصيرة.</p>
        </div>
        <div class="card">
          <div class="pill">🎯 هدف 2</div>
          <h3>إتقان المهارات</h3>
          <p>ترسيخ مهارات القراءة والفهم، والعمليات الحسابية، والمفاهيم العلمية الأساسية.</p>
        </div>
        <div class="card">
          <div class="pill">🎯 هدف 3</div>
          <h3>تعزيز الدافعية</h3>
          <p>تحفيز بنقاط وشارات وشهادات لرفع الالتزام والمثابرة.</p>
        </div>
      </div>
    </section>

    <!-- الخطة -->
    <section id="p3" class="page" aria-label="الخطة">
      <div class="grid2">
        <div class="card">
          <div class="pill">🗺️ خطوات التنفيذ</div>
          <div class="steps">
            <div class="step">
              <div class="num">1</div>
              <div><b>تشخيص أولي</b><small>اختبار/قياس قصير + تحديد فجوات التعلم.</small></div>
            </div>
            <div class="step">
              <div class="num">2</div>
              <div><b>تدريب أسبوعي</b><small>10–15 دقيقة تدريب مركّز + نشاط/ورقة عمل.</small></div>
            </div>
            <div class="step">
              <div class="num">3</div>
              <div><b>تحفيز وشراكة</b><small>شارات ونقاط + إشعار لولي الأمر بالتقدم.</small></div>
            </div>
            <div class="step">
              <div class="num">4</div>
              <div><b>قياس بعدي</b><small>اختبار قصير + تحليل النتائج + تحسين الخطة.</small></div>
            </div>
          </div>
        </div>

        <div class="card">
          <div class="pill">📊 مؤشرات قياس مقترحة</div>
          <h3>KPIs بسيطة</h3>
          <p>
            • نسبة الإتقان (≥ 80%) لكل مهارة<br>
            • متوسط درجات التدريب الأسبوعي<br>
            • عدد الطالبات/الطلاب الذين حققوا تقدمًا<br>
            • نسبة التزام الأنشطة المنزلية<br>
            • تفاعل ولي الأمر (رسالة/توقيع/نموذج)
          </p>
          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn primary" onclick="go('p5')">✅ افتحي المتابعة</button>
            <button class="btn" onclick="go('p4')">📚 افتحي الموارد</button>
          </div>
        </div>
      </div>
    </section>

    <!-- الموارد -->
    <section id="p4" class="page" aria-label="الموارد">
      <div class="card">
        <div class="pill">📚 روابط الموارد</div>
        <p>عدّلي الروابط بالأسفل من داخل الكود (ابحثي عن: RES_LINKS).</p>
      </div>

      <div class="grid2" style="margin-top:12px">
        <div class="resource">
          <div class="left">
            <b>📄 بنك أوراق عمل (PDF)</b>
            <span>روابط Drive / PDF / ملف المدرسة.</span>
          </div>
          <a class="btn" id="pdfLink" href="#" target="_blank">فتح</a>
        </div>

        <div class="resource">
          <div class="left">
            <b>🧾 نموذج متابعة (Google Form)</b>
            <span>للواجبات + تواصل ولي الأمر.</span>
          </div>
          <a class="btn" id="formLink" href="#" target="_blank">فتح</a>
        </div>

        <div class="resource">
          <div class="left">
            <b>📊 لوحة نتائج (Google Sheet)</b>
            <span>تسجيل الدرجات وتحليل النتائج.</span>
          </div>
          <a class="btn" id="sheetLink" href="#" target="_blank">فتح</a>
        </div>

        <div class="resource">
          <div class="left">
            <b>🎥 فيديو تدريبي قصير</b>
            <span>شرح مهارة + مثال (1–2 دقيقة).</span>
          </div>
          <a class="btn" id="videoLink" href="#" target="_blank">فتح</a>
        </div>
      </div>
    </section>

    <!-- المتابعة -->
    <section id="p5" class="page" aria-label="المتابعة">
      <div class="grid2">
        <div class="card">
          <div class="pill">✅ قائمة متابعة التنفيذ</div>

          <div class="checkrow">
            <label><input type="checkbox" data-task /> إعداد التشخيص القبلي</label>
            <span class="badge">تشخيص</span>
          </div>
          <div class="checkrow">
            <label><input type="checkbox" data-task /> تنفيذ تدريب أسبوع 1</label>
            <span class="badge">تدريب</span>
          </div>
          <div class="checkrow">
            <label><input type="checkbox" data-task /> تنفيذ تدريب أسبوع 2</label>
            <span class="badge">تدريب</span>
          </div>
          <div class="checkrow">
            <label><input type="checkbox" data-task /> تفعيل التحفيز (شارات/نقاط)</label>
            <span class="badge">تحفيز</span>
          </div>
          <div class="checkrow">
            <label><input type="checkbox" data-task /> إشراك ولي الأمر (رسالة/نموذج)</label>
            <span class="badge">شراكة</span>
          </div>
          <div class="checkrow">
            <label><input type="checkbox" data-task /> قياس بعدي + تحليل النتائج</label>
            <span class="badge">قياس</span>
          </div>

          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn primary" onclick="celebrate()">🎉 تهنئة</button>
            <button class="btn" onclick="exportTracker()">📦 تصدير</button>
            <button class="btn" onclick="importTracker()">📥 استيراد</button>
          </div>

          <p style="margin:12px 0 0;color:var(--muted);font-weight:750;line-height:1.8;font-size:13px">
            *المتابعة تُحفظ تلقائيًا على جهازك.
          </p>
        </div>

        <div class="card">
          <div class="pill">📝 ملاحظات المبادرة</div>
          <h3>توثيق سريع للملف</h3>
          <p>اكتبي ما تم إنجازه وملاحظات التحسين ثم اطبعي PDF.</p>
          <textarea id="notes" rows="8" placeholder="مثال: تم تنفيذ تدريب أسبوع 1... لوحظ تحسن في... خطة الأسبوع القادم..."></textarea>

          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn" onclick="saveNotes()">💾 حفظ</button>
            <button class="btn" onclick="loadNotes()">📌 استرجاع</button>
            <button class="btn primary" onclick="window.print()">🖨️ طباعة / PDF</button>
          </div>
        </div>
      </div>
    </section>

    <!-- اختبار -->
    <section id="p6" class="page" aria-label="اختبار">
      <div class="grid2">
        <div class="card">
          <div class="pill">🧠 اختبار سريع</div>
          <div class="q" id="quizBox">
            <div class="item" data-q="0">
              <b>1) الهدف الأساسي من المبادرة هو:</b>
              <div class="opts">
                <div class="opt" data-a="w">زيادة الواجبات فقط</div>
                <div class="opt" data-a="c">رفع نواتج التعلم عبر تدريب ومتابعة وتحفيز</div>
                <div class="opt" data-a="w">إلغاء الأنشطة الصفية</div>
              </div>
            </div>

            <div class="item" data-q="1">
              <b>2) أفضل طريقة للتحسين المستمر هي:</b>
              <div class="opts">
                <div class="opt" data-a="c">قياس قبلي/بعدي وتحليل النتائج وتعديل الخطة</div>
                <div class="opt" data-a="w">عدم التغيير إطلاقًا</div>
                <div class="opt" data-a="w">الاعتماد على الحفظ فقط</div>
              </div>
            </div>
          </div>

          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn primary" onclick="gradeQuiz()">✅ تصحيح</button>
            <button class="btn" onclick="resetQuiz()">🔁 إعادة</button>
          </div>

          <div id="quizResult" style="margin-top:10px;color:var(--muted);font-weight:950;"></div>
        </div>

        <div class="card">
          <div class="pill">🎯 تلميح للمعلمة</div>
          <h3>كيف تستخدمينه؟</h3>
          <p>
            • اجعلي الاختبار بعد كل تدريب أسبوعي<br>
            • خزّني النتائج في Google Sheet<br>
            • أضيفي سؤالين من مهارات صفك<br>
            • اربطيه برسالة لولي الأمر
          </p>
          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn" onclick="go('p7')">📜 انتقلي للشهادة</button>
            <button class="btn" onclick="go('p5')">✅ رجوع للمتابعة</button>
          </div>
        </div>
      </div>
    </section>

    <!-- شهادة -->
    <section id="p7" class="page" aria-label="شهادة">
      <div class="grid2">
        <div class="card">
          <div class="pill">📜 توليد شهادة</div>
          <p>اكتبي الاسم ثم اضغطي “تحديث” وبعدها “طباعة” للحصول على PDF.</p>

          <input id="studentName" type="text" placeholder="اسم الطالبة/الطالب" />
          <div style="height:10px"></div>
          <select id="certType">
            <option value="متقدم">شهادة متقدم</option>
            <option value="متميز">شهادة متميز</option>
            <option value="مثابر">شارة مثابر</option>
          </select>

          <div class="noPrint" style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
            <button class="btn" onclick="updateCert()">🔄 تحديث</button>
            <button class="btn primary" onclick="window.print()">🖨️ طباعة / PDF</button>
            <button class="btn" onclick="fillCertDemo()">✨ مثال</button>
          </div>
        </div>

        <div class="card" id="certPreview" style="background:rgba(255,255,255,.06)">
          <div class="pill">👁️ معاينة</div>
          <div style="text-align:center;padding:14px 10px">
            <div style="font-weight:950;font-size:20px;margin-bottom:6px">شهادة تقدير</div>
            <div style="color:var(--muted);font-weight:900">مبادرة نافس التفاعلية الرقمية</div>

            <div style="margin:16px 0;font-size:16px;font-weight:950" id="certLine">تُمنح هذه الشهادة لـ: —</div>
            <div style="color:var(--muted);font-weight:850">لنيله/لنيلها: <span id="certTypeLine">متقدم</span></div>

            <div style="margin-top:18px;display:flex;justify-content:space-between;gap:10px;color:var(--muted);font-weight:900">
              <div>إعداد: ماجدة الزهراني</div>
              <div id="certDate">التاريخ: —</div>
            </div>

            <div style="margin-top:10px;color:var(--muted);font-weight:850">
              المدرسة: ابتدائية 83 للطفولة المبكرة • القائدة: أمل عمر خلف الزايدي
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <footer>
    <div class="container" style="display:flex;flex-wrap:wrap;gap:10px;justify-content:space-between;align-items:center;">
      <div>© <span id="year"></span> إعداد: <b>ماجدة الزهراني</b></div>
      <div>قالب تفاعلي قابل للتعديل والطباعة</div>
    </div>
  </footer>

  <script>
    // ====== RES_LINKS (عدّلي الروابط هنا) ======
    const LINKS = {
      pdf:   "#", // ضعي رابط PDF هنا
      form:  "#", // ضعي رابط Google Form هنا
      sheet: "#", // ضعي رابط Google Sheet هنا
      video: "#"  // ضعي رابط فيديو هنا
    };

    const $ = (q, root=document) => root.querySelector(q);
    const $$ = (q, root=document) => Array.from(root.querySelectorAll(q));

    // Date
    const now = new Date();
    $("#year").textContent = now.getFullYear();
    $("#today").textContent = "📅 اليوم: " + now.toLocaleDateString("ar-SA", { weekday:"long", year:"numeric", month:"long", day:"numeric" });

    // Fill resource links
    $("#pdfLink").href   = LINKS.pdf;
    $("#formLink").href  = LINKS.form;
    $("#sheetLink").href = LINKS.sheet;
    $("#videoLink").href = LINKS.video;

    // Tabs/pages
    function go(id){
      $$(".page").forEach(p => p.classList.remove("active"));
      const page = document.getElementById(id);
      if(page) page.classList.add("active");

      $$(".tab").forEach(t => t.classList.remove("active"));
      const tab = $(`.tab[data-page="${id}"]`);
      if(tab) tab.classList.add("active");

      window.scrollTo({top:0, behavior:"smooth"});
    }
    $$(".tab").forEach(t=>{
      t.addEventListener("click", ()=> go(t.dataset.page));
    });
    function goTop(){ window.scrollTo({top:0, behavior:"smooth"}); }

    // Share
    async function sharePage(){
      const url = location.href;
      const text = "مبادرة نافس التفاعلية الرقمية | إعداد: ماجدة الزهراني";
      try{
        if(navigator.share) await navigator.share({title:document.title, text, url});
        else { await navigator.clipboard.writeText(url); alert("تم نسخ الرابط ✅"); }
      }catch(e){}
    }

    // Tracker (save automatically)
    const KEY = "nafs_tracker_majda_v2";
    const NOTE = "nafs_notes_majda_v2";

    function saveTracker(){
      const checks = $$("input[type=checkbox][data-task]").map(c=>c.checked);
      localStorage.setItem(KEY, JSON.stringify({checks, ts: Date.now()}));
    }
    function loadTracker(){
      try{
        const raw = localStorage.getItem(KEY);
        if(!raw) return;
        const data = JSON.parse(raw);
        const checks = $$("input[type=checkbox][data-task]");
        (data.checks||[]).forEach((v,i)=>{ if(checks[i]) checks[i].checked = !!v; });
      }catch(e){}
    }

    function compute(){
      const checks = $$("input[type=checkbox][data-task]");
      const done = checks.filter(c=>c.checked).length;
      const total = checks.length || 1;
      const pct = Math.round((done/total)*100);
      $("#done").textContent = done;
      $("#pct").textContent = pct + "%";
      $("#bar1").style.width = pct + "%";
      $("#bar2").style.width = pct + "%";
    }

    function resetTracker(){
      $$("input[type=checkbox][data-task]").forEach(c=>c.checked=false);
      saveTracker(); compute();
      alert("تم تصفير المتابعة ✅");
    }
    function fillDemo(){
      const c = $$("input[type=checkbox][data-task]");
      if(c[0]) c[0].checked=true;
      if(c[1]) c[1].checked=true;
      if(c[3]) c[3].checked=true;
      saveTracker(); compute();
      alert("تمت تعبئة مثال ✅");
    }
    function celebrate(){
      compute();
      const pct = parseInt($("#pct").textContent,10) || 0;
      if(pct >= 90) alert("🎉 إنجاز ممتاز جدًا — شغلك رائع يا أ. ماجدة!");
      else if(pct >= 70) alert("👏 تقدم رائع — باقي خطوات بسيطة للوصول للممتاز.");
      else alert("✨ بداية جميلة — كملي المتابعة وسترتفع النسبة بسرعة.");
    }

    // Export/Import
    function exportTracker(){
      const raw = localStorage.getItem(KEY) || "{}";
      const blob = new Blob([raw], {type:"application/json"});
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "nafs-tracker-majda.json";
      a.click();
      URL.revokeObjectURL(a.href);
    }
    function importTracker(){
      const inp = document.createElement("input");
      inp.type="file"; inp.accept="application/json";
      inp.onchange=()=>{
        const f = inp.files?.[0]; if(!f) return;
        const r = new FileReader();
        r.onload=()=>{
          try{
            localStorage.setItem(KEY, String(r.result||"{}"));
            loadTracker(); compute();
            alert("تم الاستيراد ✅");
          }catch(e){ alert("تعذر الاستيراد"); }
        };
        r.readAsText(f);
      };
      inp.click();
    }

    // Notes
    function saveNotes(){
      localStorage.setItem(NOTE, $("#notes").value || "");
      alert("تم حفظ الملاحظات ✅");
    }
    function loadNotes(){
      $("#notes").value = localStorage.getItem(NOTE) || "";
      alert("تم استرجاع الملاحظات ✅");
    }
    window.saveNotes = saveNotes;
    window.loadNotes = loadNotes;

    // Certificate
    function updateCert(){
      const name = ($("#studentName").value || "—").trim() || "—";
      const type = $("#certType").value;
      $("#certLine").textContent = "تُمنح هذه الشهادة لـ: " + name;
      $("#certTypeLine").textContent = type;
      $("#certDate").textContent = "التاريخ: " + new Date().toLocaleDateString("ar-SA");
    }
    function fillCertDemo(){
      $("#studentName").value = "الطالبة: ________";
      $("#certType").value = "متميز";
      updateCert();
    }
    window.updateCert = updateCert;
    window.fillCertDemo = fillCertDemo;

    // Quiz
    let quizState = [null, null];
    $$("#quizBox .item").forEach((item, qi)=>{
      $$(".opt", item).forEach(opt=>{
        opt.addEventListener("click", ()=>{
          $$(".opt", item).forEach(o=>o.classList.remove("correct","wrong"));
          const ok = opt.dataset.a === "c";
          opt.classList.add(ok ? "correct" : "wrong");
          quizState[qi] = ok;
          $("#quizResult").textContent = "";
        });
      });
    });
    function gradeQuiz(){
      const answered = quizState.filter(v=>v!==null).length;
      const correct = quizState.filter(v=>v===true).length;
      if(answered < quizState.length){
        $("#quizResult").textContent = "فضلاً أجيبي على جميع الأسئلة أولاً 🌸";
        return;
      }
      $("#quizResult").textContent = `نتيجتك: ${correct}/${quizState.length} ✅`;
    }
    function resetQuiz(){
      quizState = [null, null];
      $$("#quizBox .opt").forEach(o=>o.classList.remove("correct","wrong"));
      $("#quizResult").textContent = "";
    }
    window.gradeQuiz = gradeQuiz;
    window.resetQuiz = resetQuiz;

    // Init
    loadTracker();
    compute();
    $$("input[type=checkbox][data-task]").forEach(c=>{
      c.addEventListener("change", ()=>{ saveTracker(); compute(); });
    });
    loadNotes();
    updateCert();

    // expose
    window.go = go;
  </script>
</body>
</html>
