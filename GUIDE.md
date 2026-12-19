# دليل تجهيز بروفايل GitHub

الملف `README.md` اللي جنب الدليل ده هو الـ README اللي هيظهر على بروفايلك.
عشان يظهر، لازم يبقى في repo **public** اسمه بالظبط زي الـ username بتاعك: `ibrahimsaeed2626`.

## ملفات الجرافيك (فولدر `assets/`)

كل الصور دي SVG معمولة خصيصاً للبروفايل ومستضافة جوه نفس الـ repo (يعني مش هتقع):

| الملف | الوظيفة |
| --- | --- |
| `assets/banner.svg` | البانر الرئيسي (الاسم + الشيلد + الدور) |
| `assets/section-*.svg` | عناوين الأقسام (About / Tools / Work / Stats / Connect) |
| `assets/footer.svg` | الفوتر |

غيّر الألوان أو النصوص من داخل ملفات الـ SVG مباشرة لو حبيت (الألوان الأساسية: `#58A6FF` أزرق، `#3FB950` أخضر، `#39C5CF` سماوي، والخلفية `#0D1117`).

### عناصر الجرافيك الخارجية المستخدمة

- **Typing SVG** (`readme-typing-svg.demolab.com`) — السطر المتحرك تحت البانر
- **Shields.io** —badges الأدوات والمهارات
- **github-readme-stats** — كارت الإحصائيات واللغات
- **streak-stats** — كارت الـ Streak
- **github-profile-summary-cards** — كارت ملخص البروفايل (المساهمات)

> لو أي كارت خارجي مش ظاهر مؤقتاً، دي مشكلة سيرفر الخدمة المجانية وغالباً بترجع لوحدها. كروت الـ Vercel المجانية أحياناً بتدي 402 لو الخدمة اتوقفت — ساعتها امسح الكارت ده أو استبدله.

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

## 3) الـ Repos: ترتيب مهم

1. **متسيبهوش فاضي**: عندك حالياً fork واحد بس (`shifaa-project`). ارفع شغلك الحقيقي كـ repos.
2. **حوّل التقارير اللي عندك لـ repos منظمة** (خطوة تالية مقترحة):
   - `sqli-writeups` — تقرير PortSwigger SQL Injection Labs (Markdown + screenshots)
   - `dvwa-labs` — تقرير DVWA Lab 5 (SQL Injection & Blind SQLi - Medium)
3. **لكل repo**:
   - README واضح: الهدف، البيئة، الخطوات، النتيجة، والـ Remediation
   - Description قصير + Topics زي: `cybersecurity`, `sql-injection`, `penetration-testing`, `dvwa`, `portswigger`, `owasp`
4. **اعمل Pin** لأفضل 6 repos من البروفايل (Customize your pins).
5. **خلي بالك من الخصوصية**: قبل رفع أي screenshots أو تقارير، راجع إن مفيش إيميل شخصي، أسماء، أو tokens ظاهرة.

---

## 4) بعد ما الـ repos تتنشر

عدّل قسم `Featured Work` في `README.md` وحوّله لينكات حقيقية، مثلاً:

```markdown
## Security Writeups

| Writeup | Topics |
| --- | --- |
| [SQL Injection — PortSwigger Web Security Academy](https://github.com/ibrahimsaeed2626/sqli-writeups) | WHERE-clause, UNION-based, Blind (boolean & error) |
| [DVWA — SQL Injection & Blind SQL Injection (Medium)](https://github.com/ibrahimsaeed2626/dvwa-labs) | Burp Suite, SQLMap, remediation |
```

## 5) إضافات اختيارية لاحقاً

- **GitHub Stats cards** (github-readme-stats) — سيبها لما يبقى عندك commits و repos كفاية.
- **حسابات TryHackMe / HackTheBox** — ضيف اللينكات في `Connect` لو عندك.
- **شهادات** (لو خلصت مسارات زي Google Cybersecurity أو eJPT) — ضيفها في قسم `Certifications`.
