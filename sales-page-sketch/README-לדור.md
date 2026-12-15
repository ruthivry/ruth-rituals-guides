# THE RITUAL - נראות חדשה לדף המכירה (הוראות לדור)

**מה משנים:** רק את הנראות. הטקסטים, הסדר, הכפתורים והקישורים נשארים בדיוק כמו בדף היום.
**חוץ מדבר אחד בטקסט:** בכותרת הראשית להוריד את "עם מסכות שתכיני במטבח שלך".

דוגמה עובדת מלאה: `index.html` בתיקייה הזאת (פותחים בטלפון וגוללים).

## 1. רקע: תמונה של רות על כל המסך, מיטשטשת בגלילה
- תמונה אחת של רות קבועה מאחורי כל הדף (`position:fixed`). רות תחליף את התמונה בעצמה.
- למעלה: התמונה מלאה ברוחב המסך, בלי זום וחדה.
- מתחת לתמונה: אותה תמונה מוגדלת ומטושטשת, כהמשך רך.
- ככל שגוללים, התמונה נהיית מטושטשת (עד 16px) וקצת כהה יותר.

```html
<div class="bg"></div><div class="full"></div>
```
```css
.bg{position:fixed;inset:0;max-width:480px;margin:0 auto;z-index:-3;
  background:url(img/hero.jpg) center bottom/cover;filter:blur(28px);transform:scale(1.15)}
.full{position:fixed;inset:0;max-width:480px;margin:0 auto;z-index:-2;
  background:url(img/hero.jpg) center top/100% auto no-repeat;filter:blur(var(--blur));
  -webkit-mask-image:linear-gradient(180deg,#000 48%,transparent 62%);
          mask-image:linear-gradient(180deg,#000 48%,transparent 62%)}
.shade{position:fixed;inset:0;max-width:480px;margin:0 auto;z-index:-1;background:rgba(40,28,22,var(--dim))}
html{background:#2a211c} /* ל-body לא לשים רקע, אחרת התמונה לא תיראה */
```
```js
function upd(){const y=scrollY,h=innerHeight;const k=Math.min(1,Math.max(0,(y-h*.15)/(h*.7)));
 document.documentElement.style.setProperty('--blur',(k*16).toFixed(1)+'px');
 document.documentElement.style.setProperty('--dim',(k*.28).toFixed(2));}
addEventListener('scroll',upd,{passive:true});upd();
```

## 2. כל אזור = כרטיס זכוכית שקוף
בלי רקעים צבעוניים. כל אזור בדף עטוף ב-`.glass`.
```css
.glass{margin:0 18px 22px;padding:38px 26px;border-radius:22px;text-align:center;
  background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.5);
  -webkit-backdrop-filter:blur(4px);backdrop-filter:blur(4px)}
```

## 3. טקסט
- כל הטקסט לבן, ממורכז, עם צל רך: `text-shadow:0 1px 14px rgba(0,0,0,.35)`
- עברית: **Heebo** במשקל 300 (דק). אנגלית: **Montserrat** 300. שניהם מ-Google Fonts.
- הלוגו למעלה: `THE RITUAL` ב-Montserrat 300, 24px, `letter-spacing:.45em`, ומתחתיו `BY RUTH IVRY` ב-11px, `letter-spacing:.35em`.
- כותרת ראשית 28px, כותרות אזור 26px, טקסט 17px, `line-height:1.8`.
- תוויות באנגלית ליד רשימות (VIDEO, PDF, NIGHT 1, GIFT 1): Montserrat 12px, `letter-spacing:.2em`.

## 4. כפתור
אותו כפתור בכל הדף: שקוף, מסגרת לבנה דקה, מעוגל.
```css
.btn{display:block;margin:0 auto;max-width:330px;text-align:center;color:#fff;font-size:17px;font-weight:500;
  background:rgba(255,255,255,.16);border:1px solid rgba(255,255,255,.75);border-radius:40px;padding:16px 24px;
  -webkit-backdrop-filter:blur(6px);backdrop-filter:blur(6px)}
```

## 5. פתיחה (hero)
גובה 88vh. הכותרת, שורת המשנה והכפתור בתחתית, על הרקע המטושטש. מתחתם "גללי למטה" קטן.
```css
.hero{min-height:88vh;display:flex;flex-direction:column;justify-content:flex-end;text-align:center;padding:0 26px 60px;
  background:linear-gradient(180deg,transparent 45%,rgba(30,20,15,.35) 75%,transparent 100%)}
```

## 6. שורה שזזה מתחת לפתיחה
"הדרך הטבעית שגמלה אותי מהמייקאפ · THE RITUAL" חוזר, זז לרוחב המסך, 20px.

## 7. רשימות (מה בפנים / השבוע / מתנות)
שורה לכל פריט, קו לבן דק ביניהן, הטקסט מימין והתווית באנגלית משמאל.
```css
li{display:flex;justify-content:space-between;padding:13px 0;border-bottom:1px solid rgba(255,255,255,.28)}
```

## 8. מחיר
297 ₪ מחוק קטן, ומתחתיו 229 ₪ גדול (Montserrat 300, 54px).

## 9. תמונות בתוך האזורים
פינות מעוגלות 16px, גובה 300px, `object-fit:cover`. רות מחליפה את התמונות בעצמה.

## 10. ההודעות מהעוקבות
צילומי המסך בכרטיס לבן (`rgba(255,255,255,.9)`), פינות 14px, ומעליהם 5 כוכבים ורודים `#f4c9c4`.
