# بطيخة رنر – Watermelon Runner 🍉

لعبة جري ثلاثية الأبعاد ببطلة بطيخة مصرية لابسة كوتشي أحمر، بتجري من الحارة للأسطح للنفق للمطبخ. اجمع البذر وشرايح البطيخ ومتخبطش في حاجة!

A 3D endless runner starring an Egyptian watermelon in red sneakers, sprinting from the alley to the rooftops, through the green tunnel, and into the giant kitchen. Collect seeds and watermelon slices — and don't crash!

## 🎮 العب دلوقتي / Play now

**[▶️ العب بطيخة رنر أونلاين](https://watermelon-runner.vercel.app)** — من غير تحميل ولا تسجيل دخول، على الموبايل أو الكمبيوتر.

**[▶️ Play Watermelon Runner online](https://watermelon-runner.vercel.app)** — no download, no sign-in, on mobile or desktop.

## المميزات / Features

- 🏃‍♀️ جري لا نهائي بثلاث حارات مع سرعة بتزيد كل ما تتقدم / Three-lane endless running with speed that ramps up as you go
- 🍉 اجمع البذر وشرايح البطيخ لزيادة النقاط / Collect seeds and watermelon slices for points
- 📏 عداد نقاط ومسافة وبذر، وأفضل نتيجة في الجلسة / Score, distance, and seed counters, plus a session best
- 🔊 مؤثرات صوتية مع زر كتم / Sound effects with a mute button
- ⏸️ إيقاف مؤقت واستئناف وإعادة لعب / Pause, resume, and restart
- 📱 تشتغل على الموبايل والكمبيوتر / Works on mobile and desktop
- 📦 ملف HTML واحد مكتمل ذاتيًا، بدون أي ملفات خارجية / A single self-contained HTML file with no external assets

## المناطق / Zones

الطريق بيعدي على أربع مناطق مصرية، وكل منطقة ليها عوائقها:

1. **شوارع مصر** — ميكروباصات ومحلات وعربيات راكنة
2. **الأسطح وقت الغروب** — خزانات مية وغسيل ودشات
3. **النفق الأخضر** — البطيخة بتتدحرج هنا، خلي بالك من المواسير
4. **المطبخ الكبير** — طباخين وحلل وسكاكين عملاقة

The run passes through four Egyptian zones, each with its own obstacles: the streets of Egypt (microbuses, shops, parked cars), rooftops at sunset (water tanks, laundry, satellite dishes), the green tunnel (you roll here — watch the pipes), and the giant kitchen (chefs, pots, and giant knives).

## التحكم / Controls

| الحركة / Action | الكيبورد / Keyboard | اللمس / Touch |
|---|---|---|
| تبديل الحارة شمال/يمين / Switch lane left/right | `←` `→` أو `A` `D` | اسحب يمين/شمال / Swipe left/right |
| قفز / Jump | `↑` أو `W` أو `Space` | اسحب لفوق / Swipe up |
| انزلاق / Slide | `↓` أو `S` | اسحب لتحت / Swipe down |

فيه كمان أزرار على الشاشة للشمال واليمين والانزلاق والقفز. On-screen buttons for left, right, slide, and jump are also available.

## التقنيات / Tech

- [Three.js](https://threejs.org/) للرسوميات ثلاثية الأبعاد / for 3D graphics (مدمجة داخل الملف / bundled inline)
- HTML + CSS + JavaScript في ملف واحد `index.html` / in a single `index.html` file
- واجهة عربية RTL / Arabic RTL interface

## التشغيل محليًا / Run locally

مش محتاج تثبيت أي حاجة، افتح `index.html` في المتصفح على طول:

No installation needed — just open `index.html` in your browser:

```bash
git clone https://github.com/KareemM0hamed0/watermelon-runner.git
cd watermelon-runner
# افتح index.html في المتصفح / open index.html in your browser
```

أو شغّل سيرفر محلي بسيط / Or serve it locally:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## النشر على GitHub Pages / GitHub Pages

1. ارفع الريبو على GitHub / Push this repo to GitHub.
2. من الريبو: **Settings → Pages** / In the repo, go to **Settings → Pages**.
3. اختر **Deploy from a branch**، فرع `main`، مجلد `/ (root)`، وبعدين **Save** / Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. اللعبة هتبقى متاحة على / The game will be live at:
   `https://KareemM0hamed0.github.io/watermelon-runner/`

## المؤلف / Author

**Kareem Mohamed Fawzy** — [github.com/KareemM0hamed0](https://github.com/KareemM0hamed0)

## الترخيص / License

MIT — شوف ملف [LICENSE](LICENSE) / see the [LICENSE](LICENSE) file.
