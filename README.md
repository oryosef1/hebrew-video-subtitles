# עורך סרטונים עם כתוביות בעברית

כלי חינמי שרץ בדפדפן, **בטלפון אנדרואיד או במחשב** (כרום או אדג׳):

- **כתוביות אוטומטיות בעברית**: זיהוי דיבור במכשיר עצמו, ואפשר לתקן כל מילה ותזמון
- **חיתוך**: התחלה, סוף ומחיקת קטעים מהאמצע
- **מוזיקת רקע**: עוצמה נפרדת למוזיקה ולקול, חזרה על השיר והנמכה בסוף
- **שמירה ושיתוף**: סרטון גמור עם הכתוביות בתוכו (אפשר לשתף ישר לוואטסאפ), או קובץ כתוביות SRT

הסרטון לא נשלח לשום מקום. הכול קורה במכשיר.

## איך משתמשים
פותחים את הקישור של האתר בכרום (בטלפון או במחשב). בפעם הראשונה שיוצרים כתוביות יורד "מוח" הזיהוי (כ־70 מ״ב), ואחר כך הוא שמור במכשיר.

אפשר גם להוריד את `index.html` ולפתוח אותו בלחיצה כפולה במחשב.

## הערות
- השמירה לוקחת את אורך הסרטון (היא מתבצעת בזמן אמת). בזמן השמירה צריך להשאיר את המסך דלוק.
- באייפון זה לא נבדק ולא צפוי לעבוד טוב.

## קרדיטים
זיהוי הדיבור: [zipformer2-66m-streaming-he](https://huggingface.co/ivrit-ai/zipformer2-66m-streaming-he) של Yakov Kolani ו־[ivrit.ai](https://www.ivrit.ai) (CC-BY-4.0), מורץ עם [onnxruntime-web](https://www.npmjs.com/package/onnxruntime-web). חישוב המאפיינים והפענוח בנויים לפי [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).

---

**English:** a single-file, in-browser Hebrew video editor that works on Android phones and computers: on-device Hebrew speech recognition (ivrit.ai's 66M streaming Zipformer2, int8, run with onnxruntime-web; Kaldi-compatible fbank and greedy transducer decoding implemented in JS, matching sherpa-onnx), trimming and cuts, background music, and export with burned-in subtitles (canvas + MediaRecorder), share sheet, or SRT.
