<div align="center">
<img src="assets/logo.png" width="112" alt="Tactix Studio"/>
<h1>Tactix Studio</h1>
<p><strong>شاهد المباراة. وضّح الفكرة. شارك التحليل.</strong></p>
<p>Windows 10 / 11 · x64 · 1.3.3</p>
<p><a href="https://github.com/Refaatx147/tactix-studio-releases/releases/latest"><strong>تنزيل أحدث إصدار</strong></a> · <a href="#english">English ↓</a></p>
</div>

<div dir="rtl">

## الجديد في 1.3.3

تحسين التتبع والتحكم في الرسومات ووضوح مساحة العمل. [تفاصيل التحديث بالصور](release-notes/1.3.3.md).

</div>

![واجهة التحليل بالعربي](assets/editor-1.3.3-ar.webp)

<div dir="rtl">

| التحسين | هتستخدمه إزاي؟ |
|---|---|
| **تتبع بخطوة واحدة** | أضف علامة للاعب، واضغط «تتبّع من هنا» بجوارها. يبدأ التتبع مقفولًا، والبرنامج يختار المعالجة تلقائيًا. |
| **نتيجة واضحة** | شريط تقدم وإلغاء متاح. المسار الكامل تبدأ معاينته بعد ثانيتين؛ «متابعة العمل» تبقيك في التحرير. |
| **هوية اللاعب أولًا** | تُحفظ المدة المؤكدة وتظهر النقطة المحتاجة للتصحيح، بدل إكمال مسار غير مؤكد على لاعب آخر. |
| **تحرير مباشر** | انقر مرتين لتعديل النص. مقابض الإطار تغيّر حجم الرسمة، وزر حذف صغير قرب العنصر المحدد مع دعم التراجع. |
| **أسهم وأشكال أوضح** | رأس وجسم السهم الممتلئ متصلان، مع تحكم مباشر في الطول والسمك. |
| **مساحة أهدأ** | أدوات أصغر، تمرير رفيع، وعينة لون واحدة تفتح الخصائص. الخط الزمني يظل متاحًا أثناء إعادة توزيع المساحة. |

## التتبع، خطوة بخطوة

</div>

![شرح خطوات واجهة التتبع](assets/tracking-flow-1.3.3-ar.webp)

<div dir="rtl">

*عرض توضيحي للواجهة على مثال مرسوم؛ ليس تسجيلًا لمعالجة ذكاء اصطناعي فعلية ولا يمثل زمنها.*

1. ضع الحلقة أو الإضاءة أو علامة اللاعب عند اللاعب المطلوب. التوصيلات تستطيع ربط عدة لاعبين.
2. اضغط **«تتبّع من هنا»** واضبط المدة والاتجاه عند الحاجة.
3. انتظر شريط التقدم. الحالات غير الواضحة تُراجع تلقائيًا؛ لا تختار موديلًا.
4. المسار الكامل يُعرض بعد ثانيتين، أو اختر **«متابعة العمل»**. النتيجة الجزئية تظل مفتوحة؛ صحّح النقطة المذكورة للمتابعة.

**كشف اللاعبين** يبحث عن مواضعهم في إطار واحد. **التتبع** يتابع هوية اللاعب المحدد عبر فترة زمنية. الأسهم والنصوص والمناطق الثابتة تُعرض حسب توقيتها دون احتياج لتتبع لاعب.

### أرقام فعلية من الاختبار

فيديو 1080p/30fps، بمعالج i7-9850H، مع إعداد عرض الفيديو الطبيعي واستدلال Native CPU:

| طلب التتبع | وقت المعالجة | النتيجة |
|---|---:|---|
| لاعب واحد، 11–16 ثانية | 35.5 ثانية | الخمس ثواني كاملة |
| لاعبان، 11–16 ثانية | 49.9 ثانية | حُفظ المسار حتى 15.40؛ النقطة الثانية تحتاج تصحيحًا |

هذه حالات اختبار محددة. الزمن والدقة يختلفان حسب الجهاز والمشهد وتداخل اللاعبين. وصول المعالجة إلى 100% لا يعني وحده أن كل المدة تم تتبعها بنجاح.

![Confirmed tracking coverage](assets/tracking-coverage-1.3.3.svg)

## التنزيل والتحديث

- **أول تثبيت:** نزّل **Tactix-Studio-Setup-1.3.3.exe** فقط من [صفحة الإصدار](https://github.com/Refaatx147/tactix-studio-releases/releases/tag/v1.3.3).
- **نسخة مثبتة تدعم التحديثات:** أيقونة التحديثات ← تحقق ← حمّل ← احفظ مشروعك ← أعد التشغيل وأكمل المعالج في نفس المجلد. **لا تحذف النسخة القديمة أولًا.**
- **نسخة محمولة أو قديمة مثل 1.1.1-beta.2:** شغّل Setup يدويًا مرة واحدة، ثم استخدم التحديثات داخل البرنامج لاحقًا.
- **latest.yml وblockmap:** ملفات لمدير التحديثات؛ المستخدم يحتاج Setup فقط.

المثبّت حوالي **236.2 MB**، وملفات التطبيق بعد فكها حوالي **724 MB**. اترك مساحة إضافية للمشروعات والتصدير والتحديث. المثبّت غير موقّع رقميًا حاليًا. التنزيل لا يحتاج حساب GitHub.

## من فيديو قصير لمباراة كاملة

**فيديو واحد:** افتحه وابدأ التحليل مباشرة. «قص الفيديو» يدعم سحب البداية والنهاية أو إدخال التوقيت، ثم اعتماد الجزء أو حفظ نسخة منفصلة دون تغيير الأصل.

**مباراة طويلة:** استخدم مكتبة اللقطات لحفظ أجزاء قصيرة، لكل منها رسوماتها. ارجع للفيديو الكامل أو لأي لقطة عند الحاجة. ملء الشاشة أسفل يمين الفيديو، والخروج بـEsc.

**حفظ المشروع** يحفظ التحليل مع الإشارة للفيديو الأصلي. **تصدير MP4** ينشئ فيديو بالرسومات. احتفظ بالمشروع ومصدر الفيديو معًا.

[تفاصيل 1.3.3](release-notes/1.3.3.md) · [الإصدارات السابقة](https://github.com/Refaatx147/tactix-studio-releases/releases)

</div>

---

<a id="english"></a>

## English

**Tactix Studio 1.3.3 — Windows 10/11 x64.** Tactical video analysis, drawings and optional player tracking.

![English editor](assets/editor-1.3.3-en.webp)

- **One Track action:** place a player marker and use the nearby action. Tracking starts off; processing and refinement are chosen automatically.
- **Visible progress:** cancel anytime. Fully covered results preview after two seconds; Continue editing keeps the editor paused. Partial results remain open for review.
- **Identity protection:** uncertain group points are named and the confirmed range is retained.
- **Direct editing:** double-click text, resize with handles, and delete through the small contextual action. Solid arrows have connected heads and shafts.
- **Compact workspace:** slimmer scrolling, one toolbar color swatch opening the inspector, and preserved timeline space during resizing.

![Illustrative tracking workflow](assets/tracking-flow-1.3.3-en.webp)

*Illustrative UI walkthrough on a drawn example, not recorded AI inference or a speed demonstration.*

Detection finds players in one frame; tracking follows selected identities over time. Static arrows, text and zones use their display timing without player tracking. Native CPU inference and automatic YOLO26s refinement work locally, without an external inference service or a model-choice step.

Local 1080p/30fps tests on an i7-9850H with normal video acceleration: an individual 11–16 s request took **35.5 s** and completed; the two-player request took **49.9 s** and safely saved through **15.40 s**, with point 2 requiring correction. Speed and coverage vary by device and scene.

**New users:** download **Tactix-Studio-Setup-1.3.3.exe** from [the release](https://github.com/Refaatx147/tactix-studio-releases/releases/tag/v1.3.3). **Installed updater-enabled copies:** check, download, save the project, restart and complete the assisted wizard in the existing folder. Do not uninstall first. Portable and very old copies need manual Setup once. Keep project files and source videos.

Setup is approximately **236.2 MB**; unpacked app files are approximately **724 MB**. Allow extra working space. The installer is currently unsigned. No GitHub account is required. latest.yml and .blockmap are updater assets.

Analyze one video directly, save a trimmed copy, or organize a long match into clips with separate drawings. Save a project to continue editing; export MP4 to share rendered analysis. [Full release notes](release-notes/1.3.3.md).
