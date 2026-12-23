<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>מחשבון תפריט מותאם אלרגיות</title>
<meta name="claude:search" content="מחשבון תפריט מותאם אישית למטופלים עם אלרגיות, מותאם לנייד. בוחרים אלרגנים ומקבלים רשימת מוצרים מותרים לבוקר, צהרים וערב לפי טבלת האלרגנים של המטבח. אפשר לשלוח את התפריט למטבח בוואטסאפ או להעתיק אותו.">
<style>
:root{--ac:#0f766e;--ac2:#134e4a;--bg:#f2f6f5;--card:#fff;--ink:#1c2b2a;--mut:#64766f;--line:#d9e5e2;--warn:#9a3412;--ok:#166534}
*{box-sizing:border-box}
html,body{overflow-x:hidden}
body{margin:0;font-family:system-ui,-apple-system,Arial,sans-serif;background:var(--bg);color:var(--ink);font-size:16px;line-height:1.5;padding-bottom:110px}
header{background:linear-gradient(135deg,var(--ac2),var(--ac));color:#fff;padding:18px 16px 16px}
header h1{margin:0;font-size:1.2rem}
header p{margin:4px 0 0;font-size:.85rem;opacity:.9}
main{padding:12px;max-width:640px;margin:0 auto}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:14px;margin-bottom:12px}
h2{font-size:1rem;margin:0 0 10px}
.presets{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px}
.pill{min-height:40px;padding:6px 14px;border:1.5px solid var(--ac);border-radius:999px;background:#fff;color:var(--ac);font-weight:600;font-family:inherit;font-size:.9rem;cursor:pointer}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{position:relative}
.chip input,.seg input{position:absolute;opacity:0;pointer-events:none}
.chip span{display:inline-flex;align-items:center;min-height:44px;padding:8px 14px;border:1.5px solid var(--line);border-radius:999px;background:#fff;font-size:.95rem;cursor:pointer;user-select:none}
.chip input:checked + span{background:var(--ac);border-color:var(--ac);color:#fff;font-weight:600}
.chip input:focus-visible + span,.seg input:focus-visible + span{outline:3px solid #5eead4}
.seg{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.seg label{position:relative}
.seg span{display:flex;align-items:center;justify-content:center;min-height:48px;border:1.5px solid var(--line);border-radius:12px;font-weight:600;background:#fff}
.seg input:checked + span{background:var(--ac);color:#fff;border-color:var(--ac)}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:8px 0;flex-wrap:wrap}
.row + .row{border-top:1px dashed var(--line)}
input[type=number],input[type=tel],input[type=search],textarea{font:inherit;font-size:16px;padding:10px 12px;border:1.5px solid var(--line);border-radius:12px;background:#fff;width:100%}
input[type=number]{width:96px}
input[type=checkbox]{width:22px;height:22px;accent-color:var(--ac)}
.meal{border-top:1px solid var(--line);padding-top:10px;margin-top:10px}
.meal:first-child{border-top:0;margin-top:0;padding-top:0}
.meal h3{margin:0 0 6px;font-size:1rem;display:flex;justify-content:space-between;align-items:center;gap:8px}
.tag{font-size:.75rem;font-weight:600;padding:3px 9px;border-radius:999px;background:#ecfdf5;color:var(--ok)}
.tag.lunch{background:#fff1f2;color:#be123c}
ul{margin:0;padding-inline-start:20px}
li{margin:8px 0;font-size:1.05rem;overflow-wrap:anywhere;word-break:break-word}
.removed li{font-size:.9rem}
.special-list{list-style:none;padding:0}
.special{background:#fff7ed;border:1px solid #fed7aa;color:var(--warn);border-radius:12px;padding:10px 12px;font-weight:700;margin-bottom:8px}
.note{color:var(--mut);font-size:.85rem;margin:6px 0}
.warn{background:#fff7ed;border:1px solid #fed7aa;color:var(--warn);border-radius:12px;padding:10px 12px;font-size:.9rem;margin-bottom:12px}
details{margin-top:6px}
summary{cursor:pointer;font-weight:600;min-height:40px;display:flex;align-items:center;color:var(--ac)}
.removed{font-size:.85rem;color:var(--mut)}
.mapline{font-size:.9rem}
.mapline label{display:inline-flex;gap:4px;align-items:center;margin-inline-start:10px}
.bottom{position:fixed;bottom:0;left:0;right:0;background:#fff;border-top:1px solid var(--line);padding:10px 12px calc(10px + env(safe-area-inset-bottom));display:flex;gap:8px;box-shadow:0 -6px 16px rgba(0,0,0,.07)}
.btn{flex:1;display:flex;align-items:center;justify-content:center;min-height:50px;border-radius:14px;font-weight:700;font-size:1rem;text-decoration:none;border:0;cursor:pointer;background:var(--ac);color:#fff;font-family:inherit}
.btn.wa{background:#25d366;color:#052e16}
.btn.sec{background:#fff;color:var(--ac);border:1.5px solid var(--ac);flex:0 0 38%}
.red{color:#b91c1c;font-weight:600}
.orange{color:#c2410c;font-weight:600}
.tags{display:block;font-size:.75rem;line-height:1.4;margin-top:2px;color:var(--mut)}
.legend{font-size:.8rem;color:var(--mut);margin:0 0 8px}
.disclaim{font-size:.8rem;color:var(--mut);text-align:center;margin:8px 0 0}
</style>
</head>
<body>
<header>
  <h1>מחשבון תפריט מותאם אלרגיות</h1>
  <p>בחרו אלרגנים, בחרו ארוחה, ושלחו למטבח</p>
</header>

<main>
  <section class="card">
    <h2>1. אלרגנים של המטופל</h2>
    <div class="presets">
      <button type="button" class="pill" data-preset="milk-soy">חלב + סויה</button>
      <button type="button" class="pill" data-preset="nuts">כל האגוזים</button>
      <button type="button" class="pill" data-preset="none">ניקוי</button>
    </div>
    <div class="chips" id="chips"></div>
  </section>

  <section class="card">
    <h2>2. ארוחה לשליחה</h2>
    <div class="seg">
      <label><input type="radio" name="meal" id="m-all" value="הכל" checked><span>הכל</span></label>
      <label><input type="radio" name="meal" id="m-b" value="בוקר"><span>בוקר</span></label>
      <label><input type="radio" name="meal" id="m-l" value="צהרים"><span>צהרים</span></label>
      <label><input type="radio" name="meal" id="m-d" value="ערב"><span>ערב</span></label>
    </div>
  </section>

  <section class="card">
    <h2>התפריט המותאם</h2>
    <input type="search" id="q" placeholder="חיפוש מוצר…" style="margin-bottom:10px">
    <div id="warnBox"></div>
    <p class="legend"><span class="red">אדום</span> = מכיל · <span class="orange">כתום</span> = עלול להכיל</p>
    <div id="result"></div>
    <p class="disclaim">מבוסס על טבלת האלרגנים של המטבח. יש לאשר מול דיאטנית לפני שליחה.</p>
  </section>

  <details class="card">
    <summary>הגדרות מתקדמות: שיוך קטגוריות לארוחות ופרי וירקות</summary>
    <p class="note">סמנו לאילו ארוחות שייכת כל קטגוריה.</p>
    <div id="map"></div>

  </details>
</main>

<div class="bottom">
  <a class="btn wa" id="waLink" href="https://wa.me/" target="_blank" rel="noopener">שלח למטבח בוואטסאפ</a>
  <button class="btn sec" id="copy" type="button">העתק</button>
</div>

<script>
const DATA = {"allergens": ["אגוזים", "בוטנים", "פקאן", "לוז", "פיסטוק", "קשיו", "שקדים", "דגים", "גלוטן", "חלב ומוצריו", "סויה", "שומשום", "ביצים", "סלרי", "חרדל", "קוקוס", "סולפיטים"], "categories": [{"name": "מוצרי חלב ומעדנים כולל מוצרי סויה", "items": [{"name": "גבינה צהובה 28%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "גבינה לבנה 5%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "גבינה לבנה 0.5%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "קוטג' 5%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "גיל 3%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "חמאה תנובה", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "גבינת שמנת 25% נפוליאון", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "יופלה ביו תות/ אפרסק 3%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "מעדן תנובה מופחת קלוריות בטעם שוקולד 0%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "קרלו שוקולד 1.5%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "קרלו וניל 1.5%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "קרלו מיני בטעם שוקולד וקצפת 8.9%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "באדי תות 3%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "שמנת חמוצה 15%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "יוגורט ביו 3%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "שוקו בשקית 2%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "תאומים (גמדים של תנובה)", "al": {"דגים": "עלול להכיל", "חלב ומוצריו": "מכיל"}}, {"name": "שמנת עמידה להקצפה 38%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "משקה סויה the bridge", "al": {"סויה": "מכיל"}}, {"name": "משקה סויה תנובה", "al": {"שקדים": "עלול להכיל", "סויה": "מכיל"}}, {"name": "מעדן סויה אלפרו בטעם וניל", "al": {"אגוזים": "עלול להכיל", "סויה": "מכיל", "קוקוס": "עלול להכיל"}}, {"name": "מעדן סויה וניל של תנובה", "al": {"אגוזים": "עלול להכיל", "שקדים": "עלול להכיל", "סויה": "מכיל"}}, {"name": "מעדן סויה שוקולד של תנובה", "al": {"אגוזים": "עלול להכיל", "שקדים": "עלול להכיל", "סויה": "מכיל"}}]}, {"name": "ריבות, סלטים וממרחים", "items": [{"name": "ממרח בטעם דובדבן", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "גלוטן": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ממרח אוכמניות", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "גלוטן": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ממרח שזיפים", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "גלוטן": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ממרח בטעם תות שדה", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ריבת משמש ללא סוכר", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "גלוטן": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ריבת תות שדה ללא סוכר", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "גלוטן": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ממרח בטעם שוקולד של פוגל", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "ממרח חלבה של פוגל", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "מכיל"}}, {"name": "ממרח סילאן פוגל", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל", "ביצים": "עלול להכיל"}}, {"name": "טחינה של פוגל", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "מכיל", "ביצים": "עלול להכיל"}}, {"name": "קטשופ של HELLMANN'S", "al": {"סויה": "עלול להכיל", "שומשום": "עלול להכיל", "סולפיטים": "עלול להכיל"}}, {"name": "מיונז של lion", "al": {"גלוטן": "עלול להכיל", "סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "מכיל", "סלרי": "עלול להכיל", "חרדל": "מכיל"}}, {"name": "סלט טחינה של יד המלך", "al": {"שומשום": "מכיל", "ביצים": "עלול להכיל", "חרדל": "עלול להכיל"}}, {"name": "סלט חומוס של יד המלך", "al": {"שומשום": "מכיל", "ביצים": "עלול להכיל", "חרדל": "עלול להכיל"}}]}, {"name": "טונה ונקניקים", "items": [{"name": "נקניק אפוי לח טירת צבי", "al": {"סויה": "עלול להכיל", "סלרי": "עלול להכיל"}}, {"name": "טונה סטארקיסט במים", "al": {"דגים": "מכיל"}}, {"name": "טונה בשמן צמחי ויליפוד", "al": {"דגים": "מכיל", "סויה": "מכיל"}}, {"name": "טונה במי מלח ויליפוד", "al": {"דגים": "מכיל"}}]}, {"name": "לחמים ופריכיות", "items": [{"name": "פרכיות אורז B&D", "al": {"סויה": "עלול להכיל"}}, {"name": "לחמניה דגנית אגמי", "al": {"גלוטן": "מכיל", "סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "עלול להכיל", "חרדל": "עלול להכיל"}}, {"name": "לחם מלא דגנים קל אגמי", "al": {"סויה": "מכיל", "שומשום": "עלול להכיל"}}, {"name": "לחם שחור פרוס אחיד אגמי", "al": {"סויה": "עלול להכיל", "שומשום": "עלול להכיל"}}, {"name": "לחמניה מחיטה מלאה דגנית אגמי", "al": {"סויה": "מכיל", "ביצים": "עלול להכיל", "חרדל": "עלול להכיל"}}, {"name": "פיתות אגמי", "al": {"סויה": "עלול להכיל", "שומשום": "עלול להכיל", "ביצים": "עלול להכיל"}}, {"name": "לחמניות מיני ללא גלוטן של green", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "חלב ומוצריו": "עלול להכיל", "סויה": "מכיל", "שומשום": "מכיל", "ביצים": "מכיל"}}, {"name": "מאפה ג'בטה ללא גלוטן BARILI", "al": {"סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "עלול להכיל"}}]}, {"name": "חטיפים / שונות", "items": [{"name": "חטיף חלבה וניל", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "סויה": "מכיל", "שומשום": "מכיל", "קוקוס": "עלול להכיל"}}, {"name": "חטיף חלבה ללא תוספת סוכר", "al": {"אגוזים": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "מכיל", "קוקוס": "עלול להכיל"}}, {"name": "קורנפלקס תלמה", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "גלוטן": "מכיל", "חלב ומוצריו": "עלול להכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל", "קוקוס": "עלול להכיל"}}, {"name": "ברנפלקס תלמה", "al": {"אגוזים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "שקדים": "עלול להכיל", "גלוטן": "מכיל", "סויה": "עלול להכיל", "קוקוס": "עלול להכיל"}}, {"name": "בייגלה אסם", "al": {"גלוטן": "מכיל", "סויה": "מכיל", "שומשום": "עלול להכיל"}}, {"name": "עוגיות חיטה מלאה ללא תוספת סוכר \"מן\"", "al": {"גלוטן": "מכיל", "סויה": "מכיל", "שומשום": "עלול להכיל"}}, {"name": "ופל מצופה \"עדין\"", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "גלוטן": "מכיל", "חלב ומוצריו": "עלול להכיל", "סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "עלול להכיל", "קוקוס": "עלול להכיל"}}, {"name": "ופל מצופה \"מנעמים\"", "al": {"לוז": "עלול להכיל", "גלוטן": "מכיל", "סויה": "מכיל"}}, {"name": "פתי בר פרו פלוס", "al": {"גלוטן": "מכיל", "ביצים": "מכיל"}}, {"name": "מאפין בטעם וניל אחוה", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "גלוטן": "מכיל", "סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "מכיל", "קוקוס": "עלול להכיל"}}, {"name": "מאפין בטעם שוקולד אחוה", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "גלוטן": "מכיל", "סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "מכיל", "קוקוס": "עלול להכיל"}}, {"name": "מאפין בטעם שוקו-צ'יפס אחוה", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "עלול להכיל", "שקדים": "עלול להכיל", "גלוטן": "מכיל", "סויה": "מכיל", "שומשום": "עלול להכיל", "ביצים": "מכיל", "קוקוס": "עלול להכיל"}}, {"name": "גרנולה ללא תוספת סוכר פינאטס", "al": {"אגוזים": "עלול להכיל", "בוטנים": "עלול להכיל", "פקאן": "עלול להכיל", "לוז": "עלול להכיל", "פיסטוק": "עלול להכיל", "קשיו": "מכיל", "שקדים": "מכיל", "גלוטן": "מכיל", "סויה": "עלול להכיל", "שומשום": "עלול להכיל", "ביצים": "עלול להכיל"}}, {"name": "ג'לי פטל", "al": {"אגוזים": "עלול להכיל", "שקדים": "עלול להכיל", "סויה": "עלול להכיל"}}, {"name": "שלוקים כרמית", "al": {}}, {"name": "ג'לי דיאט בטעם לימון", "al": {}}, {"name": "רסק תפוחי עץ ללא תוספת סוכר", "al": {}}]}, {"name": "לא במלאי הקבוע, אך ניתן להזמין:", "items": [{"name": "יוגורט ביו 1.5%", "al": {"חלב ומוצריו": "מכיל"}}, {"name": "יופלה ביו דיאט 0% שומן עם פרי", "al": {"חלב ומוצריו": "מכיל"}}]}, {"name": "הוספות ידניות (לא מהאקסל)", "items": [{"name": "ביצה קשה", "al": {"ביצים": "מכיל"}}]}]};
const MEALS = ['בוקר', 'צהרים', 'ערב'];
const DEFAULT_MAP = {
  'מוצרי חלב ומעדנים כולל מוצרי סויה': ['בוקר', 'ערב'],
  'ריבות, סלטים וממרחים': ['בוקר', 'ערב'],
  'טונה ונקניקים': ['צהרים'],
  'לחמים ופריכיות': ['בוקר', 'צהרים', 'ערב'],
  'חטיפים / שונות': ['בוקר', 'צהרים', 'ערב'],
  'לא במלאי הקבוע, אך ניתן להזמין:': [],
  'הוספות ידניות (לא מהאקסל)': ['בוקר', 'ערב']
};

const PRESETS = {
  'milk-soy': ['חלב ומוצריו', 'סויה'],
  'nuts': ['אגוזים', 'פקאן', 'לוז', 'פיסטוק', 'קשיו', 'שקדים'],
  'none': []
};

const $ = id => document.getElementById(id);
const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let currentMsg = '';

function buildChips(){
  $('chips').innerHTML = [...DATA.allergens].sort((a, b) => a.localeCompare(b, 'he')).map(a =>
    `<label class="chip"><input type="checkbox" value="${esc(a)}"><span>${esc(a)}</span></label>`
  ).join('');
}

function buildMap(){
  $('map').innerHTML = DATA.categories.map((c, ci) => {
    const on = DEFAULT_MAP[c.name] || [];
    return `<div class="row mapline"><span style="flex:1 1 100%">${esc(c.name)}</span>${MEALS.map(m =>
      `<label><input type="checkbox" data-cat="${ci}" data-meal="${m}" ${on.includes(m) ? 'checked' : ''}>${m}</label>`
    ).join('')}</div>`;
  }).join('');
}

function applyPreset(key){
  const set = PRESETS[key] || [];
  document.querySelectorAll('#chips input').forEach(i => { i.checked = set.includes(i.value); });
  render();
}

function compute(){
  const sel = [...document.querySelectorAll('#chips input:checked')].map(i => i.value);
  const q = ($('q').value || '').trim().toLowerCase();
  const many = sel.length > 0;
  const mapOn = {};
  document.querySelectorAll('#map input').forEach(i => { mapOn[i.dataset.cat + '|' + i.dataset.meal] = i.checked; });
  const blockedBy = it => sel.filter(a => it.al[a]);

  const res = {};
  for (const meal of MEALS) {
    if (meal === 'צהרים' && many) { res[meal] = { special: true }; continue; }
    const ok = [], out = [];
    DATA.categories.forEach((c, ci) => {
      if (!mapOn[ci + '|' + meal]) return;
      c.items.forEach(it => {
        if (q && !it.name.toLowerCase().includes(q)) return;
        const b = blockedBy(it);
        (b.length ? out : ok).push({ name: it.name, b, al: it.al });
      });
    });
    res[meal] = { ok, out };
  }
  return { sel, many, res };
}

function tagsHtml(al){
  const e = Object.entries(al);
  if (!e.length) return '';
  return `<span class="tags">${e.map(([a, v]) => `<span class="${v === 'מכיל' ? 'red' : 'orange'}">${esc(a)}</span>`).join(', ')}</span>`;
}

function mealCard(meal, d, r){
  const tag = meal === 'צהרים' ? '<span class="tag lunch">בשרי</span>' : '<span class="tag">חלבי</span>';
  let body;
  if (d.special) {
    body = `<ul class="special-list"><li class="special">מנה סגורה ללא אלרגנים</li><li>ירקות שלמים</li><li>פרי</li></ul>`;
  } else {
    body = d.ok.length
      ? `<ul>${d.ok.map(i => `<li>${esc(i.name)}${tagsHtml(i.al)}</li>`).join('')}</ul>`
      : `<p class="note">אין מוצרים מתאימים</p>`;
    if (d.out.length) {
      body += `<details><summary>הוסרו (${d.out.length})</summary>
               <ul class="removed">${d.out.map(i => `<li>${esc(i.name)}${tagsHtml(i.al)}</li>`).join('')}</ul></details>`;
    }
  }
  return `<div class="meal"><h3>${meal} ${tag}</h3>${body}</div>`;
}

function buildMessage(r, show){
  const lines = [`*אלרגנים: ${r.sel.length ? r.sel.join(', ') : 'ללא'}*`];
  for (const meal of show) {
    const d = r.res[meal];
    lines.push('', `${meal}:`);
    if (d.special) {
      lines.push('- מנה סגורה ללא אלרגנים', '- ירקות שלמים', '- פרי');
    } else {
      lines.push(...(d.ok.length ? d.ok.map(i => `- ${i.name}`) : ['- אין מוצרים מתאימים']));
    }
  }
  return lines.join('\n');
}

function waUrl(text){
  // No number: WhatsApp opens its own contact picker, so the user chooses any contact from their phone.
  return `https://wa.me/?text=${encodeURIComponent(text)}`;
}

function render(){
  const r = compute();
  const sel = document.querySelector('input[name="meal"]:checked').value;
  const show = sel === 'הכל' ? MEALS : [sel];

  $('warnBox').innerHTML = r.many
    ? `<div class="warn">נבחר אלרגן אחד או יותר. בצהריים מוצגת מנה סגורה ללא אלרגנים, ירקות שלמים ופרי בלבד.</div>`
    : (r.sel.length === 0 ? `<div class="note">לא נבחרו אלרגנים, מוצג כל המלאי הזמין.</div>` : '');

  $('result').innerHTML = show.map(m => mealCard(m, r.res[m], r)).join('');

  currentMsg = buildMessage(r, show);
  $('waLink').href = waUrl(currentMsg);
}

$('copy').onclick = async () => {
  try {
    await navigator.clipboard.writeText(currentMsg);
    $('copy').textContent = 'הועתק ✓';
  } catch (e) {
    $('copy').textContent = 'ההעתקה נחסמה';
  }
  setTimeout(() => { $('copy').textContent = 'העתק'; }, 1500);
};

document.addEventListener('change', render);
document.addEventListener('input', render);
document.querySelectorAll('.pill[data-preset]').forEach(b => b.addEventListener('click', () => applyPreset(b.dataset.preset)));

buildChips();
buildMap();
render();
</script>

<script type="module">const h=self.claude?.hot,$=i=>document.getElementById(i),v=e=>/checkbox|radio/.test(e.type)?e.checked:e.value,was={},t={},L=new Promise(r=>addEventListener('DOMContentLoaded',r)).then(()=>document.querySelectorAll('input,textarea,select').forEach(e=>{if(/^[cr]|-o/.test(e.type)||!/[^a-z](file|select-m.*|pass(wd|words?|code|phrase|port)?|pwd|[a-z]*(secret|token)|(api|private)[\W_]*keys?|cc(n.*)?|(credit|debit)?card(n.*)?|cv[vc]|security[\W_]*(code|num.*)|ssn|iban|pin(code)?|t?otp|(account|routing)[\W_]*n(um(ber)?|o)|one-time)[^a-z]/i.test(['',e.type,e.id,e.name,e.autocomplete,e.ariaLabel,e.placeholder,e.labels?.[0]?.textContent,''].join().replace(/[A-Z]+/g,c=>' '+c)))was[e.id]=v(e)}));let n=0;for(const x of['keydown','pointerdown'])addEventListener(x,e=>e.isTrusted&&(n=0),true);addEventListener('input',e=>{t[e.target.id]=1;h?.snapshot(()=>({_:Object.keys(t).filter(i=>i in was&&$(i)).map(i=>[i,was[i],v($(i))]),n:n+1}))},true);h?.ready(async d=>{await L;if((n=d.n|0)<9)d._?.forEach(([i,a,b])=>{const e=$(i),c=e&&v(e);if(e&&was[i]===a&&c!==b)if(b===!!b)e.click();else if(e.value=b,e.value!==b)e.value=c;else for(const x of['input','change'])e.dispatchEvent(new Event(x,{bubbles:true}))})})</script>
</body>
</html>
