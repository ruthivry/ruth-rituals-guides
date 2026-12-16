# הנחיה לקלוד: נראות חדשה לדף המכירה THE RITUAL

אתה עובד על דף המכירה של THE RITUAL (ruth-the-ritual.vercel.app).
**המשימה: לשנות רק את הנראות.** אל תשנה אף מילה בטקסט, אל תשנה את סדר האזורים, הכפתורים, הקישורים, הקופה, התקנון או הנגישות. שינויי טקסט יגיעו בנפרד.

דוגמה עובדת מלאה, עם כל הטקסט של הדף הקיים בתוכה: `index.html` בתיקייה הזאת. תפתח אותה בטלפון ותגלול. המטרה: שהדף ייראה בדיוק כמוה.

## 1. רקע: תמונה של רות על כל המסך
- תמונה אחת של רות קבועה מאחורי כל הדף (`position:fixed`). רות תבחר ותחליף את התמונה בעצמה, תשאיר משתנה אחד לנתיב התמונה.
- למעלה התמונה מוצגת מלאה ברוחב המסך, בלי זום וחדה. מתחתיה אותה תמונה מוגדלת ומטושטשת, כהמשך רך.
- בגלילה התמונה מיטשטשת קצת (עד 6px) ומתכהה קצת. לא יותר, כדי שרות תישאר נראית מאחורי הכרטיסים.

```html
<div class="bg"></div><div class="full"></div><div class="shade"></div>
```
```css
html{background:#2a211c} /* לא לשים רקע על body, אחרת התמונה לא נראית */
.bg{position:fixed;inset:0;max-width:480px;margin:0 auto;z-index:-3;background:url(HERO.jpg) center bottom/cover;filter:blur(28px);transform:scale(1.15)}
.full{position:fixed;inset:0;max-width:480px;margin:0 auto;z-index:-2;background:url(HERO.jpg) center top/100% auto no-repeat;filter:blur(var(--blur));
  -webkit-mask-image:linear-gradient(180deg,#000 48%,transparent 62%);mask-image:linear-gradient(180deg,#000 48%,transparent 62%)}
.shade{position:fixed;inset:0;max-width:480px;margin:0 auto;z-index:-1;background:rgba(40,28,22,var(--dim))}
```
```js
function upd(){const y=scrollY,h=innerHeight;const k=Math.min(1,Math.max(0,(y-h*.15)/(h*.7)));
 document.documentElement.style.setProperty('--blur',(k*6).toFixed(1)+'px');
 document.documentElement.style.setProperty('--dim',(k*.18).toFixed(2));}
addEventListener('scroll',upd,{passive:true});upd();
```
במחשב: אותו דבר, עמודה ממורכזת ברוחב 480px (או להרחיב את התמונה לכל המסך, לשיקולך, בלי לשנות את התחושה).

## 2. כל אזור = כרטיס זכוכית שקוף
בלי רקעים צבעוניים, בלי בלוקים בצבע אחיד. כל region בדף עטוף בכרטיס:
```css
.glass{margin:0 18px 22px;padding:38px 26px;border-radius:22px;text-align:center;
  background:rgba(255,255,255,.10);border:1px solid rgba(255,255,255,.55);
  -webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px)}
.glass h2:after{content:"";display:block;width:40px;height:1px;background:rgba(255,255,255,.75);margin:16px auto 0}
```

## 3. טקסט: לבן, ברור, בולט
- כל הטקסט לבן, ממורכז. צל כפול כדי שיבלוט על התמונה: `text-shadow:0 1px 3px rgba(0,0,0,.45),0 0 18px rgba(0,0,0,.25)`
- עברית: Heebo. אנגלית: Montserrat. שניהם מ-Google Fonts.
- כותרת ראשית 28px משקל 300. כותרות אזור 27px משקל 300. טקסט רץ 17px **משקל 400**, `line-height:1.85`, רווח 12px בין פסקאות. שורות קטנות (הערות, מחיר אחרי השקה, הסכמה לתקנון) 13.5px.
- הלוגו למעלה: `THE RITUAL` ב-Montserrat 300, 24px, `letter-spacing:.45em`, ומתחתיו `BY RUTH IVRY` 11px, `letter-spacing:.35em`.
- משפט מפתח אחד בכל אזור (למשל "תקשיבי לי רגע. זה לא את. זה הבלגן.") מקבל עיצוב ציטוט: 20px משקל 300, קו לבן דק מעליו ומתחתיו.

## 4. כפתורים
כל הכפתורים זהים: שקופים, מסגרת לבנה דקה, מעוגלים.
```css
.btn{display:block;margin:0 auto;max-width:330px;text-align:center;color:#fff;font-size:17px;font-weight:500;
  background:rgba(255,255,255,.16);border:1px solid rgba(255,255,255,.75);border-radius:40px;padding:16px 24px;
  -webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px)}
```

## 5. פתיחה (hero)
גובה 88vh, בלי כרטיס. התמונה של רות היא הפתיחה. השאלה הקטנה, הכותרת, "רות עברי · 50.7 אלף..." והכפתור יושבים בתחתית, על הרקע המטושטש, עם הצללה רכה מאחוריהם:
```css
.hero{min-height:88vh;display:flex;flex-direction:column;justify-content:flex-end;text-align:center;padding:0 26px 60px;
  background:linear-gradient(180deg,transparent 45%,rgba(30,20,15,.35) 75%,transparent 100%)}
```
התמונה "10 פרקים מצולמים · 7 דפי מתכון" והרשימה (בלי לקנות עוד קרם...) עוברות לכרטיס הראשון מתחת לפתיחה.

## 6. שורה שזזה מתחת לפתיחה
"הדרך הטבעית שגמלה אותי מהמייקאפ · THE RITUAL" חוזרת וזזה לרוחב המסך, 20px, לבן.

## 7. רשימות
שורה לכל פריט, קו לבן דק ביניהן (`border-bottom:1px solid rgba(255,255,255,.3)`), טקסט מיושר לימין. ברשימת שבעת הערבים: תווית באנגלית משמאל (NIGHT 1...NIGHT 7) ב-Montserrat 11px, `letter-spacing:.2em`.

## 8. תמונות בתוך כרטיסים
פינות מעוגלות 16px, `object-fit:cover`. רות מחליפה את כל התמונות בעצמה.

## 9. מחיר
229 ₪ גדול: Montserrat 300, 54px, לבן.

## 10. מה לא לגעת בו
הטקסטים, הסדר, הכפתורים והקישורים, הקופה, התקנון, תפריט הנגישות והודעת השמירה. רק נראות.
