# Fajr-Alarm[index.html](https://github.com/user-attachments/files/36297373/index.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#080F1E" />
  <title>فجر — منبه صلاة الفجر</title>
  <link rel="manifest" href="manifest.webmanifest" />
  <link rel="icon" href="icon.svg" type="image/svg+xml" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@500;600&family=IBM+Plex+Sans+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="styles.css" />
</head>
<body class="theme-navy">
  <div class="stage">
    <!-- Realistic Mobile Viewport Frame (collapses cleanly on actual phones) -->
    <main class="phone-shell" aria-label="تطبيق منبه صلاة الفجر">
      <!-- Top Phone Status Bar -->
      <header class="phone-statusbar">
        <span class="status-time tabular" id="statusBarClock">--:--</span>
        <div class="status-indicators">
          <span class="status-pill" id="permStatusChip" title="حالة أذونات التنبيه">
            <span class="dot"></span>
            <span id="permStatusLabel">جاري التحقق</span>
          </span>
        </div>
      </header>

      <!-- Scrollable App Viewport -->
      <div class="app-viewport" id="appViewport">
        <!-- Global Toast Notification -->
        <div class="toast" id="toast" role="status" aria-live="polite" hidden>
          <span class="toast-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
          </span>
          <span id="toastText"></span>
        </div>

        <!-- ==================== SCREEN 1: HOME ==================== -->
        <section class="screen is-active" id="screen-home" aria-labelledby="nav-home">
          <!-- Permission Alert Banner (shown when Notifications aren't granted) -->
          <div class="permission-banner" id="permissionBanner" hidden>
            <div class="permission-banner-body">
              <span class="icon-box warn" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path><line x1="12" y1="9" x2="12" y2="13"></line><line x1="12" y1="17" x2="12.01" y2="17"></line></svg>
              </span>
              <div>
                <strong>إذن الإشعارات غير مفعّل</strong>
                <p>فعّل الإشعارات لضمان وصول تنبيه الفجر في وقته.</p>
              </div>
            </div>
            <button type="button" class="btn-inline-gold" id="btnGrantPermBanner">تفعيل الإذن</button>
          </div>

          <!-- Location & Method Header -->
          <div class="home-header">
            <button type="button" class="location-pill" id="btnJumpLocation">
              <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
              <span id="homeCityName">القاهرة</span>
              <span class="sep">•</span>
              <span id="homeMethodShort">الهيئة المصرية</span>
            </button>
            <span class="date-label" id="homeDateText">--</span>
          </div>

          <!-- Differentiator: Astronomical Horizon Dawn Arc -->
          <div class="dawn-hero-card">
            <div class="dawn-arc-wrap" aria-hidden="true">
              <svg class="dawn-arc-svg" viewBox="0 0 320 128">
                <defs>
                  <linearGradient id="horizonGlow" x1="0" y1="0" x2="1" y2="0">
                    <stop offset="0%" stop-color="#E2B45A" stop-opacity="0.1" />
                    <stop offset="50%" stop-color="#E2B45A" stop-opacity="0.55" />
                    <stop offset="100%" stop-color="#E2B45A" stop-opacity="0.1" />
                  </linearGradient>
                  <radialGradient id="sunHalo" cx="50%" cy="50%" r="50%">
                    <stop offset="0%" stop-color="#E2B45A" stop-opacity="0.55" />
                    <stop offset="100%" stop-color="#E2B45A" stop-opacity="0" />
                  </radialGradient>
                </defs>
                <!-- Horizon Line -->
                <line x1="20" y1="88" x2="300" y2="88" stroke="url(#horizonGlow)" stroke-width="1.2" stroke-dasharray="4 4" />
                <text x="300" y="81" text-anchor="end" class="svg-caption">خط الأفق (الشروق)</text>
                <!-- Dawn Path Curve (smooth ascent from night below horizon through Fajr to sunrise) -->
                <path id="dawnCurveTrack" d="M 28 116 C 115 116, 175 104, 292 44" fill="none" stroke="rgba(148,174,219,0.20)" stroke-width="2" />
                <path id="dawnCurveActive" d="M 28 116 C 115 116, 175 104, 292 44" fill="none" stroke="#E2B45A" stroke-width="2.5" stroke-linecap="round" />
                <!-- Pre-Fajr Marker -->
                <circle id="preFajrMarker" cx="120" cy="108" r="4" fill="#0F1A30" stroke="#93A4C4" stroke-width="1.8" />
                <!-- Fajr Threshold Marker -->
                <circle id="fajrMarker" cx="176" cy="98" r="4.5" fill="#0F1A30" stroke="#E2B45A" stroke-width="2" />
                <!-- Current Sun Position -->
                <circle id="sunHaloEl" cx="95" cy="112" r="14" fill="url(#sunHalo)" />
                <circle id="sunDotEl" cx="95" cy="112" r="5" fill="#E2B45A" />
              </svg>
              <div class="arc-meta-row">
                <span>زاوية الفجر: <strong class="tabular" id="arcFajrAngle">-19.5°</strong></span>
                <span>الشمس الآن: <strong class="tabular" id="arcSunNow">--°</strong></span>
                <span>الشروق: <strong class="tabular" id="homeSunriseTime">--:--</strong></span>
              </div>
            </div>

            <div class="fajr-time-block">
              <span class="fajr-label" id="fajrDayLabel">صلاة الفجر اليوم</span>
              <div class="fajr-clock-row">
                <strong class="fajr-time tabular" id="homeFajrTime">--:--</strong>
                <span class="fajr-period" id="homeFajrPeriod">ص</span>
              </div>
              <div class="countdown-box">
                <span class="countdown-caption">المتبقي على الفجر</span>
                <span class="countdown-value tabular" id="homeCountdown">--:--:--</span>
              </div>
            </div>
          </div>

          <!-- Primary Alarm Toggle Card -->
          <div class="card alarm-master-card" id="alarmMasterCard">
            <div class="alarm-master-info">
              <div class="alarm-title-row">
                <span class="icon-circle" aria-hidden="true">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"></path><path d="M13.73 21a2 2 0 0 1-3.46 0"></path></svg>
                </span>
                <div>
                  <h2>منبه صلاة الفجر</h2>
                  <p id="alarmMasterSubtitle">مفعّل • يرن قبل الفجر بـ 15 دقيقة</p>
                </div>
              </div>
            </div>
            <label class="switch" aria-label="تفعيل منبه صلاة الفجر">
              <input type="checkbox" id="toggleMainAlarm" checked />
              <span class="switch-track"></span>
            </label>
          </div>

          <!-- Pre-Fajr Alert Adjustment Card -->
          <div class="card">
            <div class="card-head">
              <div>
                <h3>التنبيه المسبق قبل الفجر</h3>
                <p class="card-sub">موعد التنبيه المسبق: <strong class="tabular gold-text" id="homePreFajrTime">--:--</strong></p>
              </div>
              <div class="stepper">
                <button type="button" class="stepper-btn" id="btnPreMinus" aria-label="إنقاص 5 دقائق">−</button>
                <span class="stepper-val tabular" id="preFajrValLabel">15 د</span>
                <button type="button" class="stepper-btn" id="btnPrePlus" aria-label="زيادة 5 دقائق">+</button>
              </div>
            </div>
            <div class="preset-row" role="group" aria-label="خيارات التنبيه المسبق السريعة">
              <button type="button" class="preset-pill" data-pre="0">إيقاف</button>
              <button type="button" class="preset-pill" data-pre="10">10 د</button>
              <button type="button" class="preset-pill is-selected" data-pre="15">15 د</button>
              <button type="button" class="preset-pill" data-pre="20">20 د</button>
              <button type="button" class="preset-pill" data-pre="30">30 د</button>
            </div>
          </div>

          <!-- Quick Action Row -->
          <div class="quick-actions-grid">
            <button type="button" class="action-tile" id="btnQuickTestAudio">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon><path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path><path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path></svg>
              <span id="quickAudioText">تجربة الصوت</span>
            </button>
            <button type="button" class="action-tile is-gold" id="btnLaunchWakePreview">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
              <span>معاينة شاشة الاستيقاظ</span>
            </button>
          </div>

          <!-- Compact Next Prayer & Wake-Up Streak Strip -->
          <button type="button" class="card summary-strip-btn" id="btnJumpPrayers">
            <div class="summary-strip-item">
              <span class="summary-caption">الصلاة القادمة</span>
              <strong><span id="homeNextPrayerName">--</span> • <span class="tabular gold-text" id="homeNextPrayerTime">--:--</span></strong>
            </div>
            <div class="summary-strip-divider"></div>
            <div class="summary-strip-item">
              <span class="summary-caption">التزام الفجر</span>
              <strong class="teal-text" id="homeStreakBadge">0 أيام متتالية</strong>
            </div>
          </button>
        </section>

        <!-- ==================== SCREEN 2: PRAYERS & WAKE STATS ==================== -->
        <section class="screen" id="screen-prayers" aria-labelledby="nav-prayers">
          <div class="screen-head">
            <h1>مواقيت الصلاة وإحصائيات الفجر</h1>
            <p>أوقات الصلوات الخمس اليوم ومتابعة انتظامك على الفجر</p>
          </div>

          <!-- Next Prayer Banner -->
          <div class="card next-prayer-card">
            <div>
              <span class="summary-caption">الصلاة القادمة</span>
              <h2 class="next-prayer-name" id="prayersNextName">--</h2>
            </div>
            <div class="next-prayer-right">
              <strong class="next-prayer-time tabular" id="prayersNextTime">--:--</strong>
              <span class="next-prayer-left tabular" id="prayersNextCountdown">--:--:--</span>
            </div>
          </div>

          <!-- All Daily Prayers Grid -->
          <div class="card">
            <div class="card-head">
              <h3>مواقيت اليوم</h3>
              <span class="date-label" id="prayersCityLabel">القاهرة</span>
            </div>
            <div class="prayers-grid" id="dailyPrayersGrid"></div>
          </div>

          <!-- Fajr Wake-Up Statistics -->
          <div class="card">
            <div class="card-head">
              <h3>إحصائيات الاستيقاظ للفجر</h3>
              <button type="button" class="btn-text-muted" id="btnClearWakeStats">مسح السجل</button>
            </div>
            <div class="stats-kpi-grid">
              <div class="kpi-box">
                <strong class="tabular gold-text" id="statStreakDays">0</strong>
                <span>أيام متتالية</span>
              </div>
              <div class="kpi-box">
                <strong class="tabular" id="statTotalDays">0</strong>
                <span>إجمالي المسجّل</span>
              </div>
              <div class="kpi-box">
                <strong class="tabular teal-text" id="statWeekRate">0/7</strong>
                <span>آخر 7 أيام</span>
              </div>
            </div>
            <div class="week-strip" id="weekStripGrid"></div>
            <button type="button" class="btn-secondary-full" id="btnLogTodayWake">تسجيل استيقاظ فجر اليوم</button>
          </div>
        </section>

        <!-- ==================== SCREEN 2: ALARM & SOUND ==================== -->
        <section class="screen" id="screen-sound" aria-labelledby="nav-sound">
          <div class="screen-head">
            <h1>إعدادات المنبه والصوت</h1>
            <p>اختر نغمة هادئة وتدرّجًا صوتيًا مريحًا للاستيقاظ</p>
          </div>

          <!-- Tone Selector -->
          <div class="card">
            <h3 class="section-label">نغمة التنبيه</h3>
            <div class="tone-list" id="toneList">
              <div class="tone-item is-selected" data-tone="adhan">
                <button type="button" class="tone-select-area" data-select-tone="adhan">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>أذان هادئ</strong>
                    <span>نغمة مقام حجاز هادئة ومتزنة</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="adhan" aria-label="معاينة أذان هادئ">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="recitation">
                <button type="button" class="tone-select-area" data-select-tone="recitation">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>تلاوة هادئة</strong>
                    <span>ترديد صوتي خاشع بإيقاع مريح للسمع</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="recitation" aria-label="معاينة تلاوة هادئة">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="chime">
                <button type="button" class="tone-select-area" data-select-tone="chime">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>نغمة تنبيه تدريجية</strong>
                    <span>أجراس فجر ناعمة تتصاعد بلطف</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="chime" aria-label="معاينة نغمة تنبيه تدريجية">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="makkah_adhan">
                <button type="button" class="tone-select-area" data-select-tone="makkah_adhan">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>أذان الحرم الوقور</strong>
                    <span>نبرات عميقة هادئة بإيقاع صبا خاشع</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="makkah_adhan" aria-label="معاينة أذان الحرم الوقور">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="dawn_birds">
                <button type="button" class="tone-select-area" data-select-tone="dawn_birds">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>نسيم الفجر والطيور</strong>
                    <span>تغريد صباحي لطيف فوق هدوء الفجر</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="dawn_birds" aria-label="معاينة نسيم الفجر والطيور">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="soft_oud">
                <button type="button" class="tone-select-area" data-select-tone="soft_oud">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>وتر سحري هادئ</strong>
                    <span>عزف مقام راست دافئ ومريح للأذن</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="soft_oud" aria-label="معاينة وتر سحري هادئ">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="crystal_water">
                <button type="button" class="tone-select-area" data-select-tone="crystal_water">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>قطرات ماء ورنين</strong>
                    <span>أصداء مائية صافية لإيقاظ هادئ</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="crystal_water" aria-label="معاينة قطرات ماء ورنين">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <div class="tone-item" data-tone="firm_pulse">
                <button type="button" class="tone-select-area" data-select-tone="firm_pulse">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>نبض استيقاظ واضح</strong>
                    <span>إيقاع أوضح ومنتظم لأصحاب النوم الثقيل</span>
                  </div>
                </button>
                <button type="button" class="btn-preview-sm" data-preview-tone="firm_pulse" aria-label="معاينة نبض استيقاظ واضح">
                  <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                </button>
              </div>

              <!-- Custom Device Audio Option -->
              <div class="tone-item" data-tone="custom" id="customToneRow">
                <button type="button" class="tone-select-area" data-select-tone="custom">
                  <span class="radio-dot"></span>
                  <div class="tone-meta">
                    <strong>ملف صوتي من جهازك</strong>
                    <span id="customToneName">اختر ملف MP3 أو WAV أو OGG</span>
                  </div>
                </button>
                <div class="custom-tone-actions">
                  <input type="file" id="customAudioInput" accept="audio/*" hidden />
                  <button type="button" class="btn-inline-gold" id="btnPickCustomAudio">اختيار</button>
                  <button type="button" class="btn-preview-sm" data-preview-tone="custom" id="btnPreviewCustomAudio" aria-label="معاينة الصوت المخصص" hidden>
                    <svg class="play-icon" viewBox="0 0 24 24" fill="currentColor"><polygon points="6 4 20 12 6 20 6 4"></polygon></svg>
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- Volume & Gradual Rise -->
          <div class="card">
            <div class="card-head">
              <h3>مستوى الصوت الأقصى</h3>
              <span class="gold-text tabular" id="volumeValueLabel">75%</span>
            </div>
            <input type="range" id="volumeSlider" class="range-slider" min="20" max="100" step="5" value="75" aria-label="مستوى الصوت" />

            <div class="divider"></div>

            <div class="setting-row">
              <div>
                <strong>رفع الصوت تدريجياً</strong>
                <p>يبدأ الصوت خافتاً ثم يرتفع بسلاسة</p>
              </div>
              <label class="switch">
                <input type="checkbox" id="toggleGradual" checked />
                <span class="switch-track"></span>
              </label>
            </div>

            <div class="preset-row" id="rampDurationRow">
              <button type="button" class="preset-pill" data-ramp="15">15 ثانية</button>
              <button type="button" class="preset-pill is-selected" data-ramp="30">30 ثانية</button>
              <button type="button" class="preset-pill" data-ramp="60">60 ثانية</button>
            </div>

            <div class="ramp-test-box">
              <button type="button" class="btn-secondary-full" id="btnTestRamp">
                <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M2 18h2v-4H2v4zm4 0h2v-7H6v7zm4 0h2V8h-2v10zm4 0h2V5h-2v13zm4 0h2V2h-2v16z"></path></svg>
                <span id="btnTestRampLabel">اختبار التدرج الصوتي الآن</span>
              </button>
              <div class="ramp-meter" id="rampMeter" hidden>
                <div class="ramp-meter-head">
                  <span>مستوى الصوت الحالي أثناء التدرج</span>
                  <strong class="tabular gold-text" id="rampCurrentPct">10%</strong>
                </div>
                <div class="progress-bar">
                  <div class="progress-fill" id="rampProgressFill"></div>
                </div>
              </div>
            </div>
          </div>

          <!-- Snooze Options -->
          <div class="card">
            <div class="setting-row">
              <div>
                <strong>منع الغفوة وقت الفجر</strong>
                <p>إلغاء زر الغفوة تماماً لضمان عدم العودة للنوم</p>
              </div>
              <label class="switch">
                <input type="checkbox" id="toggleNoSnooze" />
                <span class="switch-track"></span>
              </label>
            </div>

            <div id="snoozeOptionsGroup">
              <div class="divider"></div>
              <h3 class="section-label">مدة الغفوة المسموحة</h3>
              <div class="preset-row">
                <button type="button" class="preset-pill is-selected" data-snooze="5">5 دقائق</button>
                <button type="button" class="preset-pill" data-snooze="10">10 دقائق</button>
                <button type="button" class="preset-pill" data-snooze="15">15 دقيقة</button>
              </div>
            </div>
          </div>
        </section>

        <!-- ==================== SCREEN 3: CHALLENGE ==================== -->
        <section class="screen" id="screen-challenge" aria-labelledby="nav-challenge">
          <div class="screen-head">
            <h1>تحدي إيقاف المنبه</h1>
            <p>وسيلة اختيارية للتأكد من استيقاظك الكامل قبل إيقاف الرنين</p>
          </div>

          <div class="card">
            <div class="setting-row">
              <div>
                <strong>تفعيل تحدي الإيقاف</strong>
                <p id="challengeStatusText">مفعّل • يتطلب إتمام التحدي لإغلاق المنبه</p>
              </div>
              <label class="switch">
                <input type="checkbox" id="toggleChallenge" checked />
                <span class="switch-track"></span>
              </label>
            </div>
          </div>

          <div class="challenge-options" id="challengeOptionsWrap">
            <div class="card challenge-card is-selected" data-challenge="math">
              <button type="button" class="challenge-card-btn" data-select-challenge="math">
                <span class="icon-circle" aria-hidden="true">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="2" width="16" height="20" rx="2"></rect><line x1="8" y1="6" x2="16" y2="6"></line><line x1="8" y1="10" x2="8.01" y2="10"></line><line x1="12" y1="10" x2="12.01" y2="10"></line><line x1="16" y1="10" x2="16.01" y2="10"></line><line x1="8" y1="14" x2="8.01" y2="14"></line><line x1="12" y1="14" x2="12.01" y2="14"></line><line x1="16" y1="14" x2="16.01" y2="14"></line><line x1="8" y1="18" x2="16" y2="18"></line></svg>
                </span>
                <div class="challenge-meta">
                  <strong>مسألة حسابية بسيطة</strong>
                  <span>جمع رقمين لتحفيز الانتباه دون إجهاد</span>
                </div>
                <span class="radio-dot"></span>
              </button>
              <div class="sub-choice-row" id="mathDifficultyRow">
                <span>المستوى:</span>
                <button type="button" class="preset-pill is-selected" data-diff="easy">سهل (رقم + رقم)</button>
                <button type="button" class="preset-pill" data-diff="medium">متوسط (رقمان + رقمين)</button>
              </div>
            </div>

            <div class="card challenge-card" data-challenge="hold">
              <button type="button" class="challenge-card-btn" data-select-challenge="hold">
                <span class="icon-circle" aria-hidden="true">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path><path d="M12 8v4l3 3"></path></svg>
                </span>
                <div class="challenge-meta">
                  <strong>ضغط مطوّل لمدة 3 ثوانٍ</strong>
                  <span>يمنع الإغلاق الخاطئ بضغطة سريعة أثناء النعاس</span>
                </div>
                <span class="radio-dot"></span>
              </button>
            </div>

            <div class="card challenge-card" data-challenge="shake">
              <button type="button" class="challenge-card-btn" data-select-challenge="shake">
                <span class="icon-circle" aria-hidden="true">
                  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="7" y="2" width="10" height="20" rx="2"></rect><line x1="12" y1="18" x2="12.01" y2="18"></line><path d="M3 8v8"></path><path d="M21 8v8"></path></svg>
                </span>
                <div class="challenge-meta">
                  <strong>هز الهاتف أو مسح رمز مخصص</strong>
                  <span>يتطلب حركة فعلية أو النهوض لمسح رمز الغرفة</span>
                </div>
                <span class="radio-dot"></span>
              </button>
            </div>
          </div>

          <button type="button" class="btn-primary-gold" id="btnTestChallengeNow">
            <svg class="icon-sm" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
            <span>اختبار التحدي وشاشة الرنين الآن</span>
          </button>
        </section>

        <!-- ==================== SCREEN 4: GENERAL SETTINGS ==================== -->
        <section class="screen" id="screen-settings" aria-labelledby="nav-settings">
          <div class="screen-head">
            <h1>الإعدادات العامة</h1>
            <p>ضبط الموقع الجغرافي وطريقة الحساب والمظهر الليلي</p>
          </div>

          <!-- City & GPS -->
          <div class="card">
            <div class="card-head">
              <h3>المدينة والموقع الجغرافي</h3>
              <button type="button" class="btn-inline-gold" id="btnDetectGps">
                <svg class="icon-xs" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="3 11 22 2 13 21 11 13 3 11"></polygon></svg>
                <span>تحديد تلقائي</span>
              </button>
            </div>
            <select id="citySelect" class="select-input" aria-label="اختيار المدينة"></select>
            <p class="hint-text" id="coordsDisplay">خط العرض: 30.04° • خط الطول: 31.24°</p>
          </div>

          <!-- Calculation Method & Asr Madhhab -->
          <div class="card">
            <h3 class="section-label">طريقة حساب مواقيت الصلاة</h3>
            <select id="methodSelect" class="select-input" aria-label="طريقة حساب المواقيت"></select>
            <p class="hint-text" id="methodDescription">زاوية الفجر 19.5° — المعتمد في مصر وعدد من الدول العربية</p>
            <div class="divider"></div>
            <h3 class="section-label">مذهب حساب صلاة العصر</h3>
            <select id="asrMadhhabSelect" class="select-input" aria-label="مذهب حساب العصر">
              <option value="shafi">الجمهور (الشافعي، المالكي، الحنبلي)</option>
              <option value="hanafi">المذهب الحنفي</option>
            </select>
          </div>

          <!-- Display & Eye Comfort -->
          <div class="card">
            <h3 class="section-label">المظهر والراحة البصرية</h3>
            <div class="theme-choice-grid">
              <button type="button" class="theme-card is-selected" data-theme="navy">
                <span class="swatch swatch-navy"></span>
                <strong>كحلي ليلي</strong>
                <span>متوازن ومريح للعين</span>
              </button>
              <button type="button" class="theme-card" data-theme="oled">
                <span class="swatch swatch-oled"></span>
                <strong>أسود OLED خافت</strong>
                <span>لإضاءة الغرف المظلمة</span>
              </button>
            </div>
            <div class="divider"></div>
            <div class="setting-row">
              <div>
                <strong>تخفيف السطوع بعد منتصف الليل</strong>
                <p>يخفض تباين الواجهة تلقائياً لتقليل إجهاد العين</p>
              </div>
              <label class="switch">
                <input type="checkbox" id="toggleNightDim" checked />
                <span class="switch-track"></span>
              </label>
            </div>
          </div>

          <!-- System Permissions Card -->
          <div class="card">
            <h3 class="section-label">حالة أذونات النظام</h3>
            <div class="perm-list">
              <div class="perm-row">
                <div>
                  <strong>إذن الإشعارات</strong>
                  <p id="permNotifDesc">جاري الفحص...</p>
                </div>
                <button type="button" class="btn-badge" id="btnRequestNotif">تفعيل</button>
              </div>
              <div class="divider"></div>
              <div class="perm-row">
                <div>
                  <strong>المنبهات الدقيقة في الخلفية</strong>
                  <p>مطلوب لعدم تأخر التنبيه في وضع السكون</p>
                </div>
                <button type="button" class="btn-badge is-ok" id="btnExactAlarmToggle">ممنوح</button>
              </div>
            </div>
          </div>
        </section>
      </div>

      <!-- Bottom Navigation Bar (5 Primary Destinations) -->
      <nav class="bottom-nav" aria-label="التنقل الرئيسي">
        <button type="button" class="nav-btn is-active" id="nav-home" data-target="home">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"></path></svg>
          <span>الرئيسية</span>
        </button>
        <button type="button" class="nav-btn" id="nav-prayers" data-target="prayers">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
          <span>المواقيت</span>
        </button>
        <button type="button" class="nav-btn" id="nav-sound" data-target="sound">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon><path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path></svg>
          <span>الصوت</span>
        </button>
        <button type="button" class="nav-btn" id="nav-challenge" data-target="challenge">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path><polyline points="9 12 11 14 15 10"></polyline></svg>
          <span>التحدي</span>
        </button>
        <button type="button" class="nav-btn" id="nav-settings" data-target="settings">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"></path></svg>
          <span>الإعدادات</span>
        </button>
      </nav>

      <!-- ==================== ACTIVE ALARM & CHALLENGE OVERLAY ==================== -->
      <div class="alarm-overlay" id="alarmOverlay" hidden role="dialog" aria-modal="true" aria-label="تنبيه صلاة الفجر النشط">
        <div class="alarm-overlay-top">
          <span class="ring-badge">
            <span class="pulse-dot"></span>
            <span id="overlayToneName">أذان هادئ</span>
          </span>
          <strong class="overlay-clock tabular" id="overlayFajrTime">05:09 ص</strong>
          <p class="overlay-title">حان وقت الاستيقاظ لصلاة الفجر</p>
        </div>

        <div class="alarm-overlay-body" id="overlayChallengeContainer">
          <!-- Dynamically populated based on challenge mode -->
        </div>

        <div class="alarm-overlay-footer" id="overlayFooter">
          <button type="button" class="btn-snooze" id="btnOverlaySnooze">غفوة 5 دقائق</button>
          <p class="snooze-disabled-note" id="snoozeDisabledNote" hidden>الغفوة معطّلة وقت الفجر بحسب إعداداتك</p>
        </div>
      </div>
    </main>
  </div>

  <script src="prayer.js"></script>
  <script src="audio.js"></script>
  <script src="app.js"></script>
</body>
</html>
