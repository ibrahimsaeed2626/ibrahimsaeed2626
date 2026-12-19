# دليل تجهيز بروفايل GitHub

الملف `README.md` اللي جنب الدليل ده هو الـ README اللي هيظهر على بروفايلك.
عشان يظهر، لازم يبقى في repo **public** اسمه بالظبط زي الـ username بتاعك: `ibrahimsaeed2626`.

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
