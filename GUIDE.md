# دليل تجهيز بروفايل GitHub

الملف `README.md` اللي جنب الدليل ده هو الـ README اللي هيظهر على بروفايلك.
عشان يظهر، لازم يبقى في repo **public** اسمه بالظبط زي الـ username بتاعك: `ibrahimsaeed2626`.

## ملفات الجرافيك (فولدر `assets/`)

كل الصور دي SVG معمولة خصيصاً للبروفايل ومستضافة جوه نفس الـ repo (يعني مش هتقع):

| الملف | الوظيفة |
| --- | --- |
| `assets/banner.svg` / `assets/banner-light.svg` | البانر الرئيسي — نسخة للثيم الداكن ونسخة للفاتح |
| `assets/section-*.svg` / `assets/section-*-light.svg` | عناوين الأقسام (About / Tools / Work / Stats / Connect) للثيمين |
| `assets/footer.svg` / `assets/footer-light.svg` | الفوتر للثيمين |

الـ README بيستخدم `<picture>` مع `prefers-color-scheme` عشان GitHub يبدّل الصور تلقائياً حسب ثيم الزائر (Dark / Light).

غيّر الألوان أو النصوص من داخل ملفات الـ SVG مباشرة لو حبيت:
- **الوضع الداكن**: أزرق `#58A6FF`، أخضر `#3FB950`، سماوي `#39C5CF`، خلفية `#0D1117`
- **الوضع الفاتح**: أزرق `#0969DA`، أخضر `#1A7F37`، خلفية `#FFFFFF`

### عناصر الجرافيك الخارجية المستخدمة

- **Typing SVG** (`readme-typing-svg.demolab.com`) — السطر المتحرك تحت البانر
- **Shields.io** — badges الأدوات والمهارات
- **github-profile-summary-cards** — كارت ملخص البروفايل + كارت الإحصائيات (متوافقين مع بعض في الستايل)
- **streak-stats** (`streak-stats.demolab.com`) — كارت الـ Streak

> ملحوظة: كارت **Top Languages** من `github-readme-stats` اتشال مؤقتاً لأنه كان بيرجع "No languages data" (مفيش غير fork واحد على الحساب). لما تنشر repos خاصة بيك، تقدر ترجّعه لو حبيت:
> `https://github-readme-stats.vercel.app/api/top-langs/?username=ibrahimsaeed2626&layout=compact&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&border_color=21262D`
>
> لو أي كارت خارجي مش ظاهر مؤقتاً، دي مشكلة سيرفر الخدمة المجانية وغالباً بترجع لوحدها.

---

## 1) نشر الـ Profile README

### الطريقة الأسهل (من جهازك بـ GitHub CLI)

```powershell
# من داخل فولدر github-profile
git init
git add README.md
git commit -m "Add GitHub profile README"
gh repo create ibrahimsaeed2626 --public --source=. --remote=origin --push
```

> `gh` متسجل دخول بالفعل على جهازك بحساب `ibrahimsaeed2626`.

### أو من الموقع

1. اعمل repo جديد اسمه `ibrahimsaeed2626` ونوعه **Public**.
2. فعّل خيار **Add a README file**.
3. استبدل محتواه بمحتوى `README.md` اللي هنا واعمل Commit.

---

## 2) إعدادات البروفايل (Settings → Public profile)

| الحقل | الاقتراح |
| --- | --- |
| **Name** | `Ibrahim Saeed` (أو الاسم الكامل اللي تحبه) |
| **Bio** | واحدة من الاقتراحات تحت |
| **Location** | بلدك/مدينتك (مثلاً `Egypt`) |
| **URL** | لينك LinkedIn أو أي بورتفوليو |
| **Social links** | LinkedIn — اختياري |

### اقتراحات Bio (الحد الأقصى 160 حرف)

1. `Cybersecurity enthusiast focused on web application pentesting | Documenting SQLi & OWASP Top 10 labs`
2. `Web application security learner · SQL Injection · Burp Suite & SQLMap · Clear, reproducible lab writeups`
3. `Pentesting learner | Web security writeups | DVWA & PortSwigger Web Security Academy`

### صورة البروفايل

- صورة شخصية واضحة أو لوجو/أفاتار بسيط، ومتستخدمش صور فيها بيانات شخصية.

---

## 3) الـ Repos

الـ repos المنشورة حالياً على الحساب:

| Repo | المحتوى |
| --- | --- |
| [`sqli-writeups`](https://github.com/ibrahimsaeed2626/sqli-writeups) | 3 writeups لمعامل PortSwigger SQL Injection + سكربت الاستخراج الأعمى (`scripts/blind-extract.js`) |
| [`dvwa-labs`](https://github.com/ibrahimsaeed2626/dvwa-labs) | تقرير DVWA Lab 5 — SQL Injection & Blind SQL Injection (Medium) |
| `ibrahimsaeed2626` | الـ Profile README + ملفات الجرافيك |
| `shifaa-project` | Fork لمشروع TypeScript |

**خطوات مهمة:**
1. **اعمل Pin** لأفضل 6 repos من البروفايل (زرار **Customize your pins**): pin `sqli-writeups` و `dvwa-labs` و `ibrahimsaeed2626`.
2. **ضيف الـ screenshots**: في ملفات التقارير فيه أماكن معلّمة بـ `<!-- TODO: add screenshot ... -->` — ضيف صورك تحت فولدر `docs/screenshots/` واربطها.
3. **خلي بالك من الخصوصية**: قبل رفع أي screenshots راجع إن مفيش إيميل شخصي، أسماء، أو tokens ظاهرة.

---

## 4) Snake Animation (محتاجة صلاحية `workflow`)

ملف الـ workflow جاهز في `.github/workflows/snake.yml` (بيولّد `snake.svg` و `snake-light.svg` على branch اسمه `output` كل يوم وعند كل push لـ `main`).

الـ token الحالي بتاع `gh` مش معاه صلاحية `workflow`، فشغّل:

```powershell
gh auth refresh -h github.com -s workflow,user
```

وبعدها من داخل فولدر `github-profile`:

```powershell
git add .github/workflows/snake.yml README.md
git commit -m "Add contribution snake animation"
git push
gh workflow run "Generate Snake Animation"
```

> الـ `user` scope كمان بيسمح بتحديث الـ Bio تلقائياً:
> `gh api user -X PATCH -f bio="Cybersecurity enthusiast focused on web application pentesting | Documenting SQLi & OWASP Top 10 labs"`

---

## 5) إضافات اختيارية لاحقاً

- **صور الـ screenshots** للتقارير (أكبر إضافة ممكنة).
- **حسابات TryHackMe / HackTheBox** — ضيف اللينكات في `Connect` لو عندك.
- **LinkedIn / Email** — شيل التعليق من البلوك الموجود في قسم `Connect` في `README.md`.
- **شهادات** (لو خلصت مسارات زي Google Cybersecurity أو eJPT) — ضيفها في قسم `Certifications`.
- **Top Languages card** — لما ينزل لك repos بلغات مختلفة، تقدر ترجّع الكارت من `github-readme-stats`.
