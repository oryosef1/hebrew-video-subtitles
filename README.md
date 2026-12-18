# עורך סרטונים עם כתוביות בעברית

כלי חינמי שרץ בדפדפן, **בטלפון אנדרואיד או במחשב** (כרום או אדג׳). בוחרים סרטון, ועוברים חמישה שלבים פשוטים:

1. **כתוביות**: נוצרות לבד ברגע שבוחרים סרטון. זיהוי הדיבור קורה במכשיר עצמו. מתקנים מילה בלחיצה, והכלי זוכר את התיקון לפעם הבאה. לחיצה על כתובית בתוך הסרטון פותחת אותה לעריכה.
2. **מראה**: ארבעה סגנונות מוכנים, גודל ומיקום.
3. **חיתוך**: השקט בהתחלה ובסוף נחתך אוטומטית. אפשר גם למחוק קטעים מהאמצע.
4. **מוזיקה**: 40 שירים חינמיים, 10 לכל אווירה (שמח, רגוע, מרגש, קצבי), או שיר משלך. המוזיקה יורדת לבד כשמדברים.
5. **שמירה**: מהירה (כמה שניות לסרטון של דקה), ואז שיתוף ישר לוואטסאפ או לגלריה. אפשר גם קובץ כתוביות SRT.

הסרטון לא נשלח לשום מקום. הכול קורה במכשיר.

## איך משתמשים
פותחים את הקישור של האתר בכרום (בטלפון או במחשב). בפעם הראשונה יורד "מוח" הזיהוי (כ־70 מ״ב), ואחר כך הוא שמור במכשיר.

## הערות
- אם הדפדפן לא תומך בשמירה המהירה, השמירה נעשית בזמן אמת, ואז צריך להשאיר את המסך דלוק.
- באייפון זה לא נבדק.

## קרדיטים
- זיהוי הדיבור: [zipformer2-66m-streaming-he](https://huggingface.co/ivrit-ai/zipformer2-66m-streaming-he) של Yakov Kolani ו־[ivrit.ai](https://www.ivrit.ai) (CC-BY-4.0), מורץ עם [onnxruntime-web](https://www.npmjs.com/package/onnxruntime-web). חישוב המאפיינים והפענוח בנויים לפי [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx).
- שמירת הווידאו: [Mediabunny](https://mediabunny.dev) (MPL-2.0).
- המוזיקה בתיקייה `music/` (40 שירים, 10 לכל אווירה): מתוך FreePD.com (נחלת הכלל, CC0), בין היתר של Kevin MacLeod, Alexander Nakarada, Rafael Krux, Bryan Teoh, Jason Shaw, Komiku, Brian Boyko ו־Orchestralis.

---

**English:** a single-file, in-browser Hebrew video editor for Android phones and computers, laid out as a five-step wizard. It does on-device Hebrew speech recognition with ivrit.ai's 66M streaming Zipformer2 (int8, onnxruntime-web; Kaldi-compatible fbank and greedy transducer decoding in JS, matching sherpa-onnx). Subtitles start automatically, corrections are remembered, tap-to-edit works on the preview, and there are style presets. Silence is auto-trimmed and cuts are supported. Built-in CC0 music by mood ducks under speech. Export uses WebCodecs via Mediabunny and runs faster than real time, falling back to canvas + MediaRecorder. Also: share sheet and SRT export.
