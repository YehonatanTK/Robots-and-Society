---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Assistant:wght@300;400;600;700&display=swap');

  section {
    direction: rtl;
    text-align: right;
    font-family: 'Assistant', 'Segoe UI', Arial, sans-serif;
    font-size: 26px;
    color: #3D4451;
    background-color: #F7F8FA;
    padding: 52px 64px;
  }

  h1 {
    font-size: 1.85em;
    color: #1A2540;
    margin-bottom: 0.3em;
    line-height: 1.2;
  }

  h2 {
    font-size: 1.25em;
    color: #F5A623;
    margin-top: 0;
    margin-bottom: 0.6em;
    font-weight: 600;
  }

  h3 {
    font-size: 1.05em;
    color: #1A2540;
    margin-bottom: 0.3em;
    font-weight: 700;
  }

  ul {
    padding-right: 1.4em;
    padding-left: 0;
    margin: 0.3em 0;
  }

  li {
    margin-bottom: 0.35em;
    line-height: 1.5;
  }

  strong {
    color: #1A2540;
  }

  blockquote {
    border-right: 5px solid #2AB7B0;
    border-left: none;
    padding: 12px 20px;
    margin: 0.8em 0;
    background: rgba(42, 183, 176, 0.08);
    border-radius: 0 10px 10px 0;
    font-style: italic;
    color: #1A2540;
    font-size: 0.95em;
  }

  section::after {
    content: attr(data-marpit-pagination);
    position: absolute;
    bottom: 18px;
    left: 36px;
    font-size: 14px;
    color: #8B929E;
  }

  .dark-slide {
    background-color: #111318 !important;
    color: #FFFFFF;
  }

  .dark-slide h1,
  .dark-slide h2,
  .dark-slide h3 {
    color: #F5A623;
  }

  .dark-slide blockquote {
    background: rgba(42, 183, 176, 0.15);
    color: #FBCA6B;
  }

  .card {
    background: rgba(255, 255, 255, 0.93);
    color: #3D4451;
    padding: 20px 24px;
    border-radius: 14px;
    box-shadow: 0 10px 28px rgba(0, 0, 0, 0.12);
    margin-bottom: 14px;
  }

  .card-teal {
    background: rgba(255, 255, 255, 0.93);
    color: #3D4451;
    padding: 18px 22px;
    border-radius: 14px;
    border-top: 4px solid #2AB7B0;
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.10);
  }

  .card-orange {
    background: rgba(255, 255, 255, 0.93);
    color: #3D4451;
    padding: 18px 22px;
    border-radius: 14px;
    border-top: 4px solid #F5A623;
    box-shadow: 0 8px 22px rgba(0, 0, 0, 0.10);
  }

  .card-dark {
    background: rgba(17, 19, 24, 0.82);
    color: #FFFFFF;
    padding: 22px 28px;
    border-radius: 16px;
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.35);
  }

  .card-dark h3 {
    color: #F5A623;
  }

  .text-panel {
    background: rgba(17, 19, 24, 0.80);
    color: #FFFFFF;
    padding: 26px 32px;
    border-radius: 18px;
    max-width: 55%;
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.35);
  }

  .text-panel h1 { color: #FBCA6B; }
  .text-panel h2 { color: #2AB7B0; }

  .hero-panel {
    background: linear-gradient(135deg, rgba(17, 19, 24, 0.94), rgba(26, 37, 64, 0.82));
    color: #FFFFFF;
    padding: 32px 40px;
    border-radius: 20px;
    max-width: 60%;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.40);
  }

  .hero-panel h1 { color: #FBCA6B; font-size: 2em; }
  .hero-panel h2 { color: #2AB7B0; font-size: 1.1em; }

  .hero-panel strong,
  .text-panel strong,
  .card-dark strong,
  .dark-slide strong {
    color: #FBCA6B;
  }

  .hero-panel blockquote,
  .text-panel blockquote,
  .card-dark blockquote {
    color: #FFFFFF;
  }

  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 24px;
    margin-top: 16px;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 18px;
    margin-top: 14px;
  }

  .tag {
    display: inline-block;
    background: #1A2540;
    color: #FBCA6B;
    padding: 4px 14px;
    border-radius: 20px;
    font-size: 0.75em;
    font-weight: 700;
    margin-left: 6px;
    margin-bottom: 4px;
  }

  .tag-teal { background: #2AB7B0; color: #111318; }
  .tag-orange { background: #F5A623; color: #111318; }

  .light-panel {
    background: rgba(255, 255, 255, 0.92);
    color: #1A2540;
    padding: 22px 28px;
    border-radius: 14px;
    box-shadow: 0 10px 28px rgba(0, 0, 0, 0.14);
  }

  .stat-box {
    text-align: center;
    background: #1A2540;
    color: #FFFFFF;
    padding: 18px 14px;
    border-radius: 14px;
  }

  .stat-box .num {
    font-size: 2.2em;
    font-weight: 700;
    color: #FBCA6B;
    display: block;
    line-height: 1.1;
  }

  .stat-box .label {
    font-size: 0.72em;
    color: #8B929E;
    margin-top: 4px;
  }

  .axis-pill {
    background: #1A2540;
    color: #FFFFFF;
    padding: 10px 20px;
    border-radius: 30px;
    font-size: 0.88em;
    font-weight: 600;
    border: 2px solid #2AB7B0;
  }

  .axis-pill.orange {
    border-color: #F5A623;
    color: #FBCA6B;
  }

  .source-ref {
    font-size: 0.65em;
    color: #8B929E;
    font-style: italic;
    margin-top: 6px;
  }

  footer {
    position: absolute;
    bottom: 18px;
    left: 36px;
    font-size: 13px;
    color: #8B929E;
  }
---

<!-- שקף 1: פתיחה -->

![bg brightness:0.68](./images/robot_sidewalk_city.png)

<div class="hero-panel">

# המשלוח הבא יגיע בלי שליח?

## משלוחים אוטונומיים לצרכן הסופי

**יעיל, זול וירוק, אבל באיזה מחיר חברתי?**

<br>

<span style="font-size:0.78em; color:#8B929E;"> רובוטים ותחבורה | אוטומציה של תהליכי שילוח  </span>

</div>

<!--
הערות דובר:
פתחו בשאלה כדי ליצור עניין מיידי. הרעיון הוא לא להציג את הטכנולוגיה כפתרון קסם, אלא לעורר את הדילמה מהתחלה. הדגישו שהמצגת תבחן גם את הצד המבטיח וגם את המחיר החברתי. המעבר: "כדי להבין את הדילמה, בואו נתחיל עם הבסיס."
-->

---

<!-- שקף 2: רקע -->

## מהו משלוח אוטונומי לצרכן הסופי?

**Last-Mile Delivery**: השלב האחרון בשרשרת האספקה, ממחסן או ממרכז חלוקה אל הלקוח.

<div class="grid-3">

<div class="card-teal">
<h3>🤖 רובוטי מדרכה</h3>
<p style="font-size:0.85em;">כלי רכב קטנים הנוסעים על מדרכות, מתאימים לאזורים עירוניים ולמרחקים קצרים.</p>
<p class="source-ref">Alverhed et al., 2024</p>
</div>

<div class="card-teal">
<h3>🚁 רחפני שילוח</h3>
<p style="font-size:0.85em;">מתאימים למשלוחים מהירים ולאזורים מרוחקים, עוקפים פקקים ומקצרים את זמן האספקה.</p>
<p class="source-ref">Raghunatha et al., 2023</p>
</div>

<div class="card-teal">
<h3>🚐 רכבי משלוח אוטונומיים</h3>
<p style="font-size:0.85em;">רכבים קטנים ובינוניים בעלי ניווט עצמאי, המתאימים ללוגיסטיקה של נפחים גדולים.</p>
<p class="source-ref">Engesser et al., 2023</p>
</div>

</div>

<br>

<div style="background:#ECEEF2; padding:14px 20px; border-radius:10px; font-size:0.82em; color:#3D4451;">
💡 ה-Last Mile הוא אחד השלבים היקרים והמורכבים ביותר בשרשרת האספקה, ולכן השלב המועדף לאוטומציה <span class="source-ref">&nbsp;&nbsp;(Engesser et al., 2023)</span>
</div>

<!--
הערות דובר:
ה-Last Mile הוא לא רק הקילומטרים האחרונים, הוא גם הקטע היקר והמורכב ביותר לוגיסטית. זה המקום שבו האינטראקציה עם הציבור, הרחובות, הבניינים והאנשים הכי אינטנסיבית. המעבר: "כעת נראה מה הספרות המחקרית אומרת על שלושת הכיוונים האלה."
-->

---

<!-- שקף 3: סקירת מחקרים -->

![bg brightness:0.78](./images/medical_drone.png)

<div style="width:52%; margin-left:40px; margin-right:auto; padding-top:0;">

## סקירת מחקרים עדכניים

<div style="width:100%; margin:0;">

<div class="card" style="margin-bottom:8px; padding:14px 22px;">
<h3>🤖 רובוטי מדרכה &nbsp;<span class="source-ref">Alverhed et al., 2024</span></h3>
<p style="font-size:0.78em; line-height:1.35; margin:0;">מתאימים לקמפוסים ושכונות מתוכננות. מגבלות עיקריות: מדרכות חסומות, צפיפות הולכי רגל ותנאי מזג אוויר. ביצועים טובים כשהמסלול ידוע וחוזרני.</p>
</div>

<div class="card" style="margin-bottom:8px; padding:14px 22px;">
<h3>✈️ רחפני שילוח &nbsp;<span class="source-ref">Raghunatha et al., 2023</span></h3>
<p style="font-size:0.78em; line-height:1.35; margin:0;">עוקפים פקקים ומתאימים לאזורים מרוחקים. מוגבלים על ידי מזג אוויר, רגולציה, משקל מרבי וחששות בטיחות וקבלה ציבורית.</p>
</div>

<div class="card" style="padding:14px 22px;">
<h3>🏥 משלוחים רפואיים &nbsp;<span class="source-ref">Campbell et al., 2024</span></h3>
<p style="font-size:0.78em; line-height:1.35; margin:0;">יישום מוביל הכולל תרופות, מנות דם וציוד חירום. הספרות מבחינה בין משלוחים דחופים למשלוחים שאינם דחופים, שמטרתם חיזוק עמידות שרשרת האספקה.</p>
</div>

</div>

</div>

<!--
הערות דובר:
לפני שנציג את הזרמים, מילה על המתודולוגיה: סקרנו מאגרי מידע אקדמיים מובילים והתמקדנו במאמרי ליבה מהשנים 2023-2024 שבוחנים במקביל את ההיבטים התפעוליים והחברתיים.
הציגו את שלושת הזרמים. הדגישו שכל טכנולוגיה מתאימה לתרחיש שונה. המעבר: "מתוך הרקע והספרות, ננסח את שאלת המחקר שלנו."
-->

---

<!-- שקף 4: שאלת המחקר -->

<div style="max-width:100%; text-align:center; padding-top:10px;">

<h1 style="color:#1A2540; font-size:1.6em; margin-bottom:0.4em;">שאלת המחקר</h1>

<div style="background:#1A2540; color:#FFFFFF; padding:24px 36px; border-radius:20px; margin:0 auto; max-width:88%; box-shadow:0 16px 40px rgba(0,0,0,0.18);">
<p style="font-size:1.05em; line-height:1.7; margin:0;">
עד כמה משלוחים אוטונומיים תורמים ל<strong style="color:#5EE3DB;">יעילות</strong>, לחיסכון ב<strong style="color:#5EE3DB;">עלויות</strong> ול<strong style="color:#5EE3DB;">קיימות</strong> של משלוחים לצרכן הסופי לעומת שליחים אנושיים, ומהן ה<strong style="color:#F5A623;">השלכות האתיות</strong> וה<strong style="color:#F5A623;">תעסוקתיות</strong>?
</p>
</div>

<div class="grid-2" style="max-width:88%; margin:24px auto 0 auto; text-align:right;">

  <div style="background: rgba(42, 183, 176, 0.05); padding: 16px 20px; border-radius: 12px; border-right: 4px solid #2AB7B0; box-shadow: 0 4px 12px rgba(0,0,0,0.02);">
    <h4 style="color: #1A2540; margin: 0 0 12px 0; font-size: 0.85em; font-weight: 700;">⚙️ היבטים תפעוליים וסביבתיים</h4>
    <div style="display: flex; gap: 8px; flex-wrap: wrap;">
      <span class="axis-pill" style="margin:0; font-size:0.78em; padding:8px 16px;">⚡ יעילות</span>
      <span class="axis-pill" style="margin:0; font-size:0.78em; padding:8px 16px;">💰 עלות</span>
      <span class="axis-pill" style="margin:0; font-size:0.78em; padding:8px 16px;">🌿 קיימות</span>
    </div>
  </div>

  <div style="background: rgba(245, 166, 35, 0.05); padding: 16px 20px; border-radius: 12px; border-right: 4px solid #F5A623; box-shadow: 0 4px 12px rgba(0,0,0,0.02);">
    <h4 style="color: #F5A623; margin: 0 0 12px 0; font-size: 0.85em; font-weight: 700;">👥 השלכות חברתיות ואנושיות</h4>
    <div style="display: flex; gap: 8px; flex-wrap: wrap;">
      <span class="axis-pill orange" style="margin:0; font-size:0.78em; padding:8px 16px;">⚖️ אתיקה</span>
      <span class="axis-pill orange" style="margin:0; font-size:0.78em; padding:8px 16px;">👷 תעסוקה</span>
    </div>
  </div>

</div>

</div>

<!--
הערות דובר:
הקריאו את שאלת המחקר בקול ועצרו רגע. הדגישו את ההפרדה בין שתי הקבוצות: מצד אחד, שלושה צירים תפעוליים וסביבתיים הניתנים למדידה, ומצד שני, שתי השלכות אנושיות שקשות יותר לכימות אך קריטיות לא פחות. המצגת תעקוב אחר ההפרדה הזו לכל אורכה. המעבר: "בואו נצלול לממצאים."
-->

---

<!-- שקף 5: ממצאים — היבטים תפעוליים וסביבתיים -->

![bg brightness:0.75](./images/robot_sidewalk_person.png)

## ממצאים: איפה זה עובד ואיפה לא?

<div class="grid-2" style="width:98%; margin:20px auto 0 auto;">
<div class="card-teal" style="position:relative; padding-bottom:65px;">
<h3 style="color:#2AB7B0;">✅ עובד טוב</h3>
<ul style="font-size:0.82em;">
<li>קמפוסים ושכונות מתוכננות</li>
<li>אזורים עם תשתית מתאימה ורגולציה ברורה</li>
<li>משלוחים רפואיים דחופים</li>
<li>מקרים שבהם זמן האספקה קריטי</li>
<li>מסלולים ידועים וחוזרניים</li>
</ul>
<p class="source-ref" style="position:absolute; bottom:10px; left:5px; right:5px; text-align:center; margin:0;">
Alverhed et al., 2024;&nbsp; Campbell et al., 2024;&nbsp;
Raghunatha et al., 2023
</p>
</div>

<div class="card-orange" style="position:relative; padding-bottom:65px;">
<h3 style="color:#E8690A;">⚠️ עובד פחות טוב</h3>
<ul style="font-size:0.82em;">
<li>מדרכות צפופות, חסומות או בלתי נגישות</li>
<li>סביבות עם צפיפות הולכי רגל גבוהה</li>
<li>קבלה ציבורית נמוכה, מזג אוויר קשה או רגולציה חסרה</li>
<li>משלוחים כבדים או רב-יעדיים</li>
</ul>
<p class="source-ref" style="position:absolute; bottom:10px; left:5px; right:5px; text-align:center; margin:0;">
Alverhed et al., 2024;&nbsp; Raghunatha et al., 2023;&nbsp;
Engesser et al., 2023
</p>
</div>

</div>

<div style="background:#ECEEF2; padding:12px 18px; border-radius:10px; font-size:0.8em; margin-top:14px;">
📌 הצלחת הפריסה תלויה בהתאמה בין הטכנולוגיה, התשתית, הרגולציה וקבלת הציבור <span class="source-ref">(Alverhed et al., 2024; Engesser et al., 2023)</span>
</div>

<!--
הערות דובר:
הדגישו שאין פתרון אחד שמתאים לכולם. הצלחת הפריסה תלויה בהתאמה בין הטכנולוגיה, התשתית, הרגולציה וקבלת הציבור. המעבר: "מעבר לשאלה 'היכן זה עובד', יש שאלה כלכלית וסביבתית: האם זה באמת יעיל ומשתלם?"
-->

---

<!-- שקף 6: יעילות, עלות וקיימות -->

## יעילות, עלות וקיימות: תמונה מאוזנת

<div class="grid-2">

<div style="background:#F7F8FA; border:2px solid #2AB7B0; padding:18px 22px 65px 22px; border-radius:14px; position:relative;">
<h3 style="color:#1A2540; margin-bottom:10px;">💚 פוטנציאל</h3>
<ul style="font-size:0.82em;">
<li>זמינות תפעולית 24/7 ללא עייפות</li>
<li>הפחתת התלות בכוח אדם והיענות למחסור בשליחים</li>
<li>הפעלה חשמלית מפחיתה פליטות ביחס לרכבי דיזל</li>
<li>עקיפת פקקים וקיצור זמני אספקה בתרחישים מתאימים</li>
</ul>
<p class="source-ref" style="position:absolute; bottom:10px; left:5px; right:5px; text-align:center; margin:0;">Raghunatha et al., 2023; Engesser et al., 2023</p>
</div>

<div style="background:#F7F8FA; border:2px solid #E8690A; padding:18px 22px 65px 22px; border-radius:14px; position:relative;">
<h3 style="color:#1A2540; margin-bottom:10px;">🔴 מגבלות ועלויות נסתרות</h3>
<ul style="font-size:0.82em;">
<li>השקעת הקמה ותשתית גבוהה</li>
<li>תחזוקה ופיקוח מרחוק מוסיפים עלויות תפעול</li>
<li>רגולציה לא ודאית מגדילה סיכון</li>
<li>ייצור סוללות וצריכת חשמל מוסיפים טביעת רגל סביבתית</li>
<li>היתרון הסביבתי מצטמצם משמעותית בהשוואה לרכבים חשמליים</li>
</ul>
<p class="source-ref" style="position:absolute; bottom:10px; left:5px; right:5px; text-align:center; margin:0;">Raghunatha et al., 2023; Engesser et al., 2023; Alverhed et al., 2024</p>
</div>

</div>

<blockquote>
היתרון הכלכלי והסביבתי אינו אוטומטי. הוא תלוי בתרחיש, באזור, בתשתית ובקנה המידה.
</blockquote>

<!--
הערות דובר:
הנקודה המרכזית: היתרון הכלכלי והסביבתי אינו אוטומטי. מבחינה סביבתית, Raghunatha et al. מראים שההשוואה חייבת לכלול את הרכב המוחלף. 
מבחינה כלכלית – השורה התחתונה היא שבטווח הקצר העלויות גבוהות בגלל התשתית והפיתוח, אך במודל הפעלה בקנה מידה רחב (Scale), העלות השולית למשלוח צפויה לרדת דרמטית לעומת שליח אנושי.
המעבר: "עד עכשיו דיברנו על מספרים. מה עם ההשפעה האנושית?"
-->

---

<!-- שקף 7: השלכות אתיות ותעסוקתיות -->

## השלכות אתיות ותעסוקתיות

<div class="grid-2">

<div>

<div class="card" style="margin-bottom:12px;">
<h3 style="font-size:0.9em;">⚖️ אחריות משפטית</h3>
<p style="font-size:0.8em; margin:0;">מי אחראי בתאונה? החברה, היצרן, או המפעיל מרחוק? המסגרת המשפטית עדיין אינה ברורה.</p>
</div>

<div class="card" style="margin-bottom:12px;">
<h3 style="font-size:0.9em;">📷 פרטיות ומעקב</h3>
<p style="font-size:0.8em; margin:0;">איסוף מתמיד של תמונות, מיקום והתנהגות במרחב הציבורי מעורר שאלות של הסכמה ופרטיות.</p>
</div>

<div class="card">
<h3 style="font-size:0.9em;">♿ נגישות ומרחב ציבורי</h3>
<p style="font-size:0.8em; margin:0;">אנשים עם מוגבלויות מדווחים על תחושת ״תחרות״ על מרחב המדרכה וחסימת תשתיות חיוניות <span class="source-ref">(Han et al., 2024)</span>.</p>
</div>

</div>

<div>

<div style="background:#1A2540; color:#FFFFFF; padding:22px 24px; border-radius:16px; height:100%; box-sizing:border-box;">
<h3 style="color:#F5A623; margin-top:0;">👷 תעסוקה: תמונה כפולה</h3>
<p style="font-size:0.82em; margin-bottom:10px;"><strong style="color:#FBCA6B;">תפקידים בסיכון:</strong><br>שליחים ברגל, נהגי משלוחים</p>
<p style="font-size:0.82em; margin-bottom:10px;"><strong style="color:#2AB7B0;">תפקידים בצמיחה:</strong><br>מפעילי צי, טכנאים, בקרי מערכות</p>
<p class="source-ref" style="margin-top:0; margin-bottom:12px; color:#8B929E;">(WEF Future of Jobs Report, 2023)</p>
<blockquote style="border-color:#F5A623; font-size:0.8em; margin-top:12px; background:rgba(245,166,35,0.16); color:#FFFFFF;">
העובדים שייפגעו מהאוטומציה אינם בהכרח אלה שיוכלו לעבור לתפקידים הטכניים החדשים.
</blockquote>
</div>

</div>

</div>

<!--
הערות דובר:
שימו לב לנקודת הנגישות - הממצא של Han et al. הוא חזק: ב-2019 בפיטסבורג תועד רובוט שחסם גישה לרמפה של כיסאות גלגלים. חברות לרוב מטפלות בזה רק בדיעבד. 
בנושא התעסוקה: דו"ח הפורום הכלכלי העולמי מראה את פער הכישורים - העובדים הפשוטים שיאבדו עבודה לא יוכלו להפוך בקלות לבקרי רובוטיקה, מה שמחייב פתרון מדיניות. המעבר: "לאור כל הממצאים, מה עמדתנו?"
-->

---

<!-- שקף 8: עמדת הקבוצה -->

![bg brightness:0.70](./images/logistics_hub.png)

<div class="hero-panel">

## עמדת הקבוצה

> משלוחים אוטונומיים הם פתרון מבטיח, אך אינם תחליף מלא לשליחים אנושיים בעתיד הקרוב. יש להטמיע אותם במודל **היברידי, הדרגתי ומפוקח**.

<div style="margin-top:20px; font-size:0.8em; line-height:1.45;">

**ארבע המלצות מרכזיות:**

🔹 **שילוב הדרגתי:** פריסה ראשונית באזורים מוגדרים עם פיקוח אנושי  
🔹 **הסברה ציבורית:** פרסום ברשתות, בדפוס ובשילוט להפחתת חיכוך במרחב הציבורי  
🔹 **רגולציה ברורה:** אחריות, ביטוח, פרטיות ומגבלות שטח  
🔹 **הגנה תעסוקתית:** הסבות מקצועיות לשליחים שייפגעו

</div>

</div>

<!--
הערות דובר:
העמדה אינה "בעד" או "נגד", אלא בעד אימוץ אחראי. המודל ההיברידי: רובוטים יבצעו מסלולים פשוטים וחוזרניים, שליחים אנושיים ימשיכו לטפל במקרים מורכבים, בבניינים ובאינטראקציה עם לקוחות. הכנסת רובוטים למרחב הציבורי חייבת ללוות בהסברה ובפרסום ציבורי, כדי להכין את הציבור ולהפחית חיכוך.
-->

---

<!-- שקף 9: סיום -->

![bg brightness:0.65](./images/human_centered_autonomous_delivery.png)

<div class="hero-panel">

<h2 style="color:#2AB7B0; font-size:0.95em; margin-bottom:6px;">לסיכום</h2>

<h1 style="color:#FBCA6B; font-size:1.75em; line-height:1.3; margin-bottom:18px;">
השאלה אינה אם הטכנולוגיה תגיע, אלא כיצד נעצב אותה כך שתשרת את החברה כולה.
</h1>

<p style="color:#FFFFFF; font-size:0.88em; line-height:1.6; margin-bottom:20px;">
טכנולוגיה מוצלחת אינה נמדדת רק במהירות ובעלות, אלא גם בבטיחות, הוגנות ונגישות.
</p>

<div style="display:flex; gap:14px; flex-wrap:wrap;">
<span style="background:#2AB7B0; color:#111318; padding:7px 18px; border-radius:24px; font-size:0.76em; font-weight:700;">שילוב הדרגתי</span>
<span style="background:#F5A623; color:#111318; padding:7px 18px; border-radius:24px; font-size:0.76em; font-weight:700;">רגולציה אחראית</span>
<span style="background:rgba(255,255,255,0.2); color:#FFFFFF; padding:7px 18px; border-radius:24px; font-size:0.76em; font-weight:700;">הגנה תעסוקתית</span>
<span style="background:rgba(255,255,255,0.12); color:#FBCA6B; padding:7px 18px; border-radius:24px; font-size:0.76em; font-weight:700; border:1px solid #FBCA6B;">הסברה ציבורית</span>
</div>

</div>

<!--
הערות דובר:
סיימו בצורה רגועה ואסרטיבית. התמונה מאחור מסכמת הכל: אנשים ורובוטים, כולל אדם בכיסא גלגלים, חיים יחד במרחב הציבורי. אפשר לפתוח לשאלות: "מה אתם חושבים? האם הייתם רוצים לראות רובוט מדרכה בשכונה שלכם?"
-->

---

<!-- שקף 10: מקורות -->

## מקורות

<div style="font-size:0.75em; line-height:1.8; color:#3D4451;">

1.&nbsp;&nbsp; **Alverhed, E. et al. (2024).** *Autonomous last-mile delivery robots: a literature review*

2.&nbsp;&nbsp; **Engesser, V. et al. (2023).** *Autonomous Delivery Solutions for Last-Mile Logistics Operations*

3.&nbsp;&nbsp; **Raghunatha, A. et al. (2023).** *Critical assessment of emissions, costs, and time for last-mile goods delivery by drones versus trucks*

4.&nbsp;&nbsp; **Campbell, H.A. et al. (2024).** *Emerging Research Topics in Drone Healthcare Delivery*

5.&nbsp;&nbsp; **Han, H.Z. et al. (2024).** *Co-design Accessible Public Robots*

6.&nbsp;&nbsp; **World Economic Forum (2023).** *The Future of Jobs Report 2023* (השפעת אוטומציה על שוק העבודה ופערי כישורים.)

</div>

<div style="margin-top:18px; background:#ECEEF2; padding:11px 18px; border-radius:10px; font-size:0.74em; color:#8B929E;">
📋 כל המקורות אקדמיים ועדכניים (פורסמו בשנים 2023–2024) ועברו ביקורת עמיתים, למעט דו"ח ה-WEF המהווה פרסום רשמי.
</div>

<!--
הערות דובר:
שקף גיבוי לסוף. לא צריך להציג אותו בפירוט. "אם יש שאלות מפורטות, שמחים לשתף את רשימת המקורות המלאה."
-->