# עורך סרטונים עם כתוביות בעברית

כלי חינמי שרץ בדפדפן (כרום או אדג׳ במחשב):

- **כתוביות אוטומטיות בעברית**: זיהוי דיבור עם המודל של [ivrit.ai](https://huggingface.co/ivrit-ai/whisper-large-v3-turbo-onnx), ואפשר לתקן כל מילה ותזמון
- **חיתוך**: התחלה, סוף ומחיקת קטעים מהאמצע
- **מוזיקת רקע**: עוצמה נפרדת למוזיקה ולקול, חזרה על השיר והנמכה בסוף
- **שמירה**: סרטון גמור עם הכתוביות בתוכו, או קובץ כתוביות SRT

הסרטון לא נשלח לשום מקום. הכול קורה במחשב.

## איך משתמשים
1. מורידים את הקובץ `video-subtitles.html` (בעמוד הקובץ: כפתור ההורדה, "Download raw file").
2. פותחים אותו בלחיצה כפולה בכרום או באדג׳.
3. בפעם הראשונה שיוצרים כתוביות יורד מודל הזיהוי (כ־760 מ״ב). אחר כך הוא נשמר בדפדפן.

## הערות
- מיועד למחשב. בטלפון זה לא יעבוד טוב.
- זיהוי הדיבור מהיר במחשב עם כרטיס גרפי (WebGPU), ואיטי יותר בלעדיו.
- השמירה לוקחת את אורך הסרטון (היא מתבצעת בזמן אמת).

---

**English:** a single-file, in-browser Hebrew video editor: automatic Hebrew subtitles (Whisper large-v3-turbo fine-tuned by ivrit.ai, run with transformers.js), trimming and cuts, background music, and export with burned-in subtitles (canvas + MediaRecorder) or as SRT. Open `video-subtitles.html` in Chrome or Edge.
