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

  .text-panel h1 {
    color: #FBCA6B;
  }

  .text-panel h2 {
    color: #2AB7B0;
  }

  .hero-panel {
    background: linear-gradient(135deg, rgba(17, 19, 24, 0.94), rgba(26, 37, 64, 0.82));
    color: #FFFFFF;
    padding: 32px 40px;
    border-radius: 20px;
    max-width: 60%;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.40);
  }

  .hero-panel h1 {
    color: #FBCA6B;
    font-size: 2em;
  }

  .hero-panel h2 {
    color: #2AB7B0;
    font-size: 1.1em;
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

  .tag-teal {
    background: #2AB7B0;
    color: #111318;
  }

  .tag-orange {
    background: #F5A623;
    color: #111318;
  }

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

  .research-axis {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 18px;
    justify-content: flex-start;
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

  
---

<!-- שקף 1: פתיחה -->

![bg brightness:0.38](./images/robot_sidewalk_city.png)

<div class="hero-panel">

# המשלוח הבא יגיע בלי שליח?

## משלוחים אוטונומיים לצרכן הסופי

**יעיל, זול וירוק, אבל באיזה מחיר חברתי?**

<br>

<span style="font-size:0.78em; color:#8B929E;">קורס רובוטים וחברה | יוני 2026</span>

</div>

<!--
הערות דובר:
פתחו בשאלה זו כדי ליצור עניין מיידי. הרעיון הוא לא להציג את הטכנולוגיה כפתרון קסם, אלא לעורר את הדילמה מהתחלה. הדגישו שהמצגת תבחן גם את הצד המבטיח וגם את המחיר החברתי. המעבר לשקף הבא: "כדי להבין את הדילמה, בואו נתחיל עם הבסיס, מהו בעצם משלוח אוטונומי?"
-->

---

<!-- שקף 2: רקע -->

## מהו משלוח אוטונומי לצרכן הסופי?

**Last-Mile Delivery**: השלב האחרון בשרשרת האספקה, ממחסן או מרכז חלוקה אל הלקוח עצמו.

<div class="grid-3">

<div class="card-teal">
<h3>🤖 רובוטי מדרכה</h3>
<p style="font-size:0.85em;">כלי רכב קטנים הנוסעים על מדרכות, מתאימים לאזורים עירוניים ולמרחקים קצרים.</p>
<p class="source-ref">Alverhed et al., 2024</p>
</div>

<div class="card-teal">
<h3>🚁 רחפני שילוח</h3>
<p style="font-size:0.85em;">מתאימים למשלוחים מהירים ולאזורים מרוחקים, עוקפים פקקים ומקצרים זמן משמעותית.</p>
<p class="source-ref">Stolaroff et al., 2023</p>
</div>

<div class="card-teal">
<h3>🚐 רכבי משלוח אוטונומיים</h3>
<p style="font-size:0.85em;">רכבים קטנים ובינוניים עם ניווט עצמאי, לוגיסטיקה של נפחים גדולים יותר.</p>
<p class="source-ref">ADSL Review, 2023</p>
</div>

</div>

<br>

<div style="background:#ECEEF2; padding:14px 20px; border-radius:10px; font-size:0.82em; color:#3D4451;">
💡 הספרות מצביעה על כך שה-Last Mile אחראי לכ-53% מעלות המשלוח הכוללת, ולכן הוא היעד המרכזי לאוטומציה <span class="source-ref">(ADSL Review, 2023)</span>
</div>

<!--
הערות דובר:
הסבירו שה-Last Mile הוא לא רק הקילומטרים האחרונים, הוא גם הקטע היקר והמורכב ביותר לוגיסטית. זה המקום שבו האינטראקציה עם הציבור, הרחובות, הבניינים והאנשים הכי אינטנסיבית. המעבר לשקף הבא: "ועכשיו לשאלה שמנחה את כל המחקר שלנו."
-->

---

<!-- שקף 3: שאלת המחקר -->

<div style="max-width:100%; text-align:center; padding-top:10px;">

<h1 style="color:#1A2540; font-size:1.6em; margin-bottom:0.4em;">שאלת המחקר</h1>

<div style="background:#1A2540; color:#FFFFFF; padding:24px 36px; border-radius:20px; margin:0 auto; max-width:88%; box-shadow:0 16px 40px rgba(0,0,0,0.18);">
<p style="font-size:1.05em; line-height:1.7; margin:0;">
עד כמה משלוחים אוטונומיים משפרים את <strong style="color:#5EE3DB;">היעילות</strong>, ה<strong style="color:#5EE3DB;">עלות</strong> וה<strong style="color:#5EE3DB;">קיימות</strong> של משלוחים לצרכן הסופי לעומת שליחים אנושיים, ומהן ה<strong style="color:#F5A623;">השלכות האתיות</strong> וה<strong style="color:#F5A623;">תעסוקתיות</strong>?
</p>
</div>

<!-- שימוש בגריד הקיים להפרדה ברורה בין שני עולמות התוכן -->
<div class="grid-2" style="max-width:88%; margin:24px auto 0 auto; text-align:right;">

  <!-- עמודה 1: היבטים תפעוליים וסביבתיים -->
  <div style="background: rgba(42, 183, 176, 0.05); padding: 16px 20px; border-radius: 12px; border-right: 4px solid #2AB7B0; box-shadow: 0 4px 12px rgba(0,0,0,0.02);">
    <h4 style="color: #1A2540; margin: 0 0 12px 0; font-size: 0.85em; font-weight: 700;">⚙️ היבטים תפעוליים וסביבתיים</h4>
    <div style="display: flex; gap: 8px; flex-wrap: wrap;">
      <span class="axis-pill" style="margin:0; font-size:0.78em; padding:8px 16px;">⚡ יעילות</span>
      <span class="axis-pill" style="margin:0; font-size:0.78em; padding:8px 16px;">💰 עלות</span>
      <span class="axis-pill" style="margin:0; font-size:0.78em; padding:8px 16px;">🌿 קיימות</span>
    </div>
  </div>

  <!-- עמודה 2: היבטים חברתיים ואתיים -->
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
הקריאו את שאלת המחקר בקול ועצרו רגע. הדגישו שחמשת הצירים קשורים אחד לשני, כשאנחנו מנסים לשפר יעילות ועלות, צצות שאלות של קיימות, אתיקה ותעסוקה. המצגת מנסה לאזן בין כל חמישה. המעבר: "בואו נראה מה הספרות המחקרית אומרת."
-->

---

<!-- שקף 4: סקירת מחקרים -->

![bg right:42% brightness:0.82](./images/logistics_hub.png)

## סקירת מחקרים עדכניים

<div class="card" style="margin-bottom:12px;">
<h3>🤖 רובוטי מדרכה &nbsp;<span class="source-ref">Alverhed et al., 2024</span></h3>
<p style="font-size:0.83em; margin:0;">מתאימים לקמפוסים ושכונות מתוכננות. מגבלות: מדרכות חסומות, הולכי רגל, גשם. ביצועים טובים כשהמסלול ידוע וחוזרני.</p>
</div>

<div class="card" style="margin-bottom:12px;">
<h3>✈️ רחפני שילוח &nbsp;<span class="source-ref">Stolaroff et al., 2023</span></h3>
<p style="font-size:0.83em; margin:0;">עוקפים פקקים ומתאימים לאזורים מרוחקים. מגבלות: מזג אוויר, רגולציה, משקל עד 2 ק"ג, רעש וחשש בטיחותי.</p>
</div>

<div class="card">
<h3>🏥 משלוחים רפואיים &nbsp;<span class="source-ref">Kneeskern et al., 2024</span></h3>
<p style="font-size:0.83em; margin:0;">מקרה בוחן מרכזי: תרופות, מנות דם, ציוד חירום. הערך הרפואי מצדיק את המורכבות. רחפנים פועלים כבר בדרפור, רואנדה ובוטסואנה.</p>
</div>

<!--
הערות דובר:
כאן הציגו את שלושת הזרמים העיקריים של המחקר. הדגישו שכל טכנולוגיה מתאימה לתרחיש שונה. רחפנים לא מחליפים רובוטי מדרכה ולהיפך, זה שוק מגוון. שאלו בקול: "אז מתי כל אחד מהם עובד?" והמשיכו לשקף הבא.
-->

---

<!-- שקף 5: ממצאים משולבים, איפה זה עובד -->

![bg right:40% brightness:0.85](./images/robot_sidewalk_person.png)

## ממצאים: איפה זה עובד ואיפה לא?

<div class="grid-2">

<div class="card-teal">
<h3 style="color:#2AB7B0;">✅ עובד טוב</h3>
<ul style="font-size:0.82em;">
<li>קמפוסים ושכונות מתוכננות</li>
<li>אזורים כפריים ומרוחקים</li>
<li>משלוחים רפואיים דחופים</li>
<li>נפח הזמנות גבוה וחוזרני</li>
<li>מסלולים ידועים ורצפי שטח</li>
</ul>
</div>

<div class="card-orange">
<h3 style="color:#E8690A;">⚠️ עובד פחות טוב</h3>
<ul style="font-size:0.82em;">
<li>רחובות צפופים ומדרכות חסומות</li>
<li>בניינים עם מדרגות או מנעולים</li>
<li>מזג אוויר קיצוני</li>
<li>משלוחים כבדים או מורכבים</li>
<li>אזורים ללא רגולציה ברורה</li>
</ul>
</div>

</div>

<div style="background:#ECEEF2; padding:12px 18px; border-radius:10px; font-size:0.8em; margin-top:14px;">
📌 סקירת 62 מקורות מצאה שרוב הניסויים המוצלחים בוצעו בסביבות מבוקרות ומוגדרות מראש <span class="source-ref">(ADSL Review, 2023)</span>
</div>

<!--
הערות דובר:
זהו שקף ממצאים מרכזי. הדגישו שאין פתרון אחד שמתאים לכולם. המחקר מראה שכשל טכנולוגי נובע לרוב לא מהרובוט עצמו אלא מסביבת הפריסה שלא הותאמה. המעבר: "מעבר לשאלה 'היכן זה עובד', יש שאלה כלכלית: האם זה שווה את ההשקעה?"
-->

---

<!-- שקף 6: יעילות, עלות וקיימות -->

## יעילות, עלות וקיימות: תמונה מאוזנת

<div class="grid-2">

<div style="background:#F7F8FA; border:2px solid #2AB7B0; padding:18px 22px; border-radius:14px;">
<h3 style="color:#1A2540; margin-bottom:10px;">💚 פוטנציאל</h3>
<ul style="font-size:0.82em;">
<li>זמינות 24/7 ללא עייפות</li>
<li>הפחתת עלויות עבודה בטווח הארוך</li>
<li>רחפן חשמלי: פחות CO₂ מרכב בנפח משלוחים גבוה</li>
<li>עקיפת פקקים, חיסכון בזמן</li>
</ul>
<p class="source-ref">Stolaroff et al., 2023</p>
</div>

<div style="background:#F7F8FA; border:2px solid #E8690A; padding:18px 22px; border-radius:14px;">
<h3 style="color:#1A2540; margin-bottom:10px;">🔴 מגבלות ועלויות נסתרות</h3>
<ul style="font-size:0.82em;">
<li>השקעת הקמה גבוהה מאוד</li>
<li>תחזוקה, ביטוח, פיקוח מרחוק</li>
<li>ייצור וטעינת סוללות: עלות סביבתית נוספת</li>
<li>רגולציה לא ודאית מגדילה סיכון</li>
</ul>
<p class="source-ref">ADSL Review, 2023</p>
</div>

</div>

<blockquote>
היתרון הכלכלי והסביבתי אינו אוטומטי. הוא תלוי בתרחיש, באזור, בתשתית ובקנה המידה.
</blockquote>

<!--
הערות דובר:
הנקודה המרכזית כאן היא שרחפן חשמלי הוא אכן ירוק יותר מרכב בנזין, אבל רק כאשר מדובר בנפח משלוחים שמצדיק את עלות ייצור הסוללה. המחקר של Stolaroff מ-2023 מראה שהשוואת פליטות חייבת לכלול את שלב הייצור, לא רק הנסיעה. המעבר: "אבל עד עכשיו דיברנו רק על מספרים. מה עם ההשפעה האנושית?"
-->

---

<!-- שקף 7: השלכות אתיות ותעסוקתיות -->

## השלכות אתיות ותעסוקתיות

<div class="grid-2">

<div>

<div class="card" style="margin-bottom:12px;">
<h3 style="font-size:0.9em;">⚖️ אחריות משפטית</h3>
<p style="font-size:0.8em; margin:0;">מי אחראי בתאונה? החברה המפעילה, היצרן, המפעיל מרחוק? המסגרת המשפטית עדיין לא ברורה ברוב המדינות.</p>
</div>

<div class="card" style="margin-bottom:12px;">
<h3 style="font-size:0.9em;">📷 פרטיות ומעקב</h3>
<p style="font-size:0.8em; margin:0;">רובוטים ורחפנים אוספים תמונות, נתוני מיקום ומידע על התנהגות בציבור ללא הסכמה מפורשת.</p>
</div>

<div class="card">
<h3 style="font-size:0.9em;">♿ נגישות ומרחב ציבורי</h3>
<p style="font-size:0.8em; margin:0;">רובוטי מדרכה עלולים לחסום נתיבים לאנשים עם מוגבלות, קשישים ועגלות ילדים <span class="source-ref">(Co-design Accessible Public Robots, 2024)</span>.</p>
</div>

</div>

<div>

<div style="background:#1A2540; color:#FFFFFF; padding:22px 24px; border-radius:16px; height:100%; box-sizing:border-box;">
<h3 style="color:#F5A623; margin-top:0;">👷 תעסוקה: תמונה כפולה</h3>
<p style="font-size:0.82em; margin-bottom:10px;"><strong style="color:#FBCA6B;">תפקידים שעלולים לפחות:</strong><br>שליחים ברגל, נהגי משלוחים</p>
<p style="font-size:0.82em; margin-bottom:10px;"><strong style="color:#2AB7B0;">תפקידים שעשויים לצמוח:</strong><br>מפעילי צי, טכנאי תחזוקה, בקרי מערכות</p>
<blockquote style="border-color:#F5A623; font-size:0.8em; margin-top:12px; background:rgba(255, 157, 0, 0.55);">
העובדים שיפגעו מהאוטומציה אינם בהכרח אלה שיוכלו לעבור לתפקידים הטכניים החדשים.
</blockquote>
</div>

</div>

</div>

<!--
הערות דובר:
חשוב להדגיש שאין כאן "רשימת שלילות" של הטכנולוגיה, אלא דילמות אמיתיות שחברה צריכה להתמודד איתן. ציינו את מחקר 2024 על עיצוב נגיש של רובוטים, שמראה שיש מחקרים שמנסים לפתור את בעיית הנגישות. המעבר: "אז לאחר בחינה של כל הנתונים, מה עמדתנו?"
-->

---

<!-- שקף 8: עמדת הקבוצה -->

![bg brightness:0.50](./images/medical_drone.png)

<div class="hero-panel">

## עמדת הקבוצה

> משלוחים אוטונומיים הם פתרון מבטיח, אך אינם תחליף מלא לשליחים אנושיים בעתיד הקרוב. יש להטמיע אותם במודל **היברידי, הדרגתי ומפוקח**.

<div style="margin-top:20px; font-size:0.85em;">

**שלוש המלצות מרכזיות:**

🔹 **שילוב הדרגתי:** פריסה ראשונה באזורים מוגדרים עם פיקוח אנושי  
🔹 **רגולציה ברורה:** אחריות, ביטוח, פרטיות ומגבלות שטח  
🔹 **הגנה תעסוקתית:** הסבות מקצועיות לשליחים שייפגעו

</div>

</div>

<!--
הערות דובר:
הדגישו שהעמדה שלנו אינה "בעד" או "נגד" הטכנולוגיה, אלא בעד אימוץ אחראי. המודל ההיברידי פירושו ששליח אנושי ורובוט יכולים לפעול יחד, כל אחד היכן שהוא יעיל יותר. הזכירו שמקרה הרחפנים הרפואיים ברואנדה מוכיח שכשיש רגולציה ברורה, הטכנולוגיה משגשגת ומציל חיים.
-->

---

<!-- שקף 9: סיום -->

![bg brightness:0.92](./images/human_centered_autonomous_delivery.png)

<div class="hero-panel">

<h2 style="color:#2AB7B0; font-size:0.95em; margin-bottom:6px;">לסיכום</h2>

<h1 style="color:#FBCA6B; font-size:1.9em; line-height:1.3; margin-bottom:24px;">
השאלה אינה אם הטכנולוגיה תגיע, אלא כיצד נעצב אותה כך שתשרת את החברה כולה.
</h1>

<p style="color:#FFFFFF; font-size:0.9em; line-height:1.7; max-width:72%;">
טכנולוגיה מוצלחת אינה נמדדת רק במהירות ובעלות, אלא גם בבטיחות, הוגנות ונגישות.
</p>

<div style="display:flex; gap:16px; margin-top:32px; flex-wrap:wrap;">
<span style="background:#2AB7B0; color:#111318; padding:8px 20px; border-radius:24px; font-size:0.78em; font-weight:700;">יעילות בשירות הציבור</span>
<span style="background:#F5A623; color:#111318; padding:8px 20px; border-radius:24px; font-size:0.78em; font-weight:700;">רגולציה אחראית</span>
<span style="background:#3D4451; color:#FFFFFF; padding:8px 20px; border-radius:24px; font-size:0.78em; font-weight:700;">מודל היברידי</span>
<span style="background:#1A2540; color:#FBCA6B; padding:8px 20px; border-radius:24px; font-size:0.78em; font-weight:700; border:1px solid #FBCA6B;">הגנה תעסוקתית</span>
</div>

</div>

<!--
הערות דובר:
סיימו בצורה רגועה ואסרטיבית. הציגו את המסר כשאלה פתוחה לדיון, לא כמסקנה חתוכה. אפשר לפתוח לשאלות מהקהל עם: "מה אתם חושבים? האם הייתם רוצים לראות רובוט מדרכה בשכונה שלכם?" זה מזמין שיחה אמיתית.
-->

---

<!-- שקף 10: מקורות -->

## מקורות

<div style="font-size:0.78em; line-height:1.9; color:#3D4451;">

1.  **Autonomous last-mile delivery robots: a literature review.** *Alverhed, A. et al.* <br> בסיס לניתוח רובוטי מדרכה, חסמים ורגולציה.

2. **Autonomous Delivery Solutions for Last-Mile Logistics Operations: A Literature Review and Research Agenda** <br> סקירה כוללת של 62 מקורות על פתרונות אוטונומיים.

3. **Critical assessment of emissions, costs, and time for last-mile goods delivery by drones versus trucks.** *Stolaroff, J.K. et al.* <br> השוואת פליטות, עלות וזמן בין רחפנים לרכבים.

4. **Emerging Research Topics in Drone Healthcare Delivery.** *Kneeskern, E. et al.*  <br> מקרי בוחן של משלוחים רפואיים ורחפנים.

5. **Co-design Accessible Public Robots** <br> עיצוב רובוטים נגישים, השפעה על הולכי רגל ואנשים עם מוגבלות.

</div>

<div style="margin-top:20px; background:#ECEEF2; padding:12px 18px; border-radius:10px; font-size:0.74em; color:#8B929E;">
📋 כל המקורות אקדמיים, פורסמו בשנים 2023–2024, ועברו ביקורת עמיתים.
</div>

<!--
הערות דובר:
שקף זה הוא גיבוי לסוף. לא צריך להציג אותו בפירוט, אלא להראות שהמצגת מבוססת על מחקר אמיתי. אפשר לומר: "אם יש שאלות מפורטות, שמחים לשתף את רשימת המקורות המלאה."
-->
