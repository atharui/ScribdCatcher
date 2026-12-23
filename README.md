# ScribdCatcher

## العربية

يحوّل ScribdCatcher الصفحات التي يعرضها قارئ Scribd إلى ملف PDF مرتّب. على ويندوز يمكنك معاينة مستند ومعالجة قائمة روابط بالتتابع. وعلى أندرويد يمكنك حفظ مستند من الجوال، ثم فتحه أو مشاركته.

| النظام | الإصدار | التنزيل |
|---|---|---|
| ويندوز x64 | 1.0.33 | [تنزيل برنامج ويندوز ZIP][windows] |
| أندرويد | 1.0.59 | [تنزيل تطبيق أندرويد APK][android] |

### ما الجديد في أندرويد 1.0.59؟

- أصلحنا زر **View on Scribd** داخل المعاينة. بعد لصق رابط المستند، تقدر تفتحه مباشرة قبل اختيار مجلد الحفظ أو بدء الالتقاط.
- أضفنا زر **عرض على Scribd** تحت المعاينة. يظهر فور إدخال رابط مستند صالح، حتى أثناء تحميل المعاينة.
- إذا غيّرت الرابط، يفتح الزر المستند الجديد. وإذا تعذّر فتحه، تظهر رسالة تطلب التأكد من تفعيل المتصفح.

[جميع الإصدارات السابقة](https://github.com/atharui/ScribdCatcher/releases)

### مزايا التصدير

- **على النظامين** يُحفظ الملف باسم المستند في Scribd، ثم اسم البرنامج، مثل `عنوان الكتاب - ScribdCatcher.pdf`. إذا تعذّرت قراءة العنوان، يستخدم البرنامج اسم الرابط أو رقم المستند.
- **الضغط والحفظ** بعد الالتقاط يمكنك اختيار «متوازن» (الافتراضي) لتقليل الحجم، أو «بلا فقد» للاحتفاظ بتفاصيل اللقطة. تعرض الواجهة تقدم التجميع ثم مرحلة الحفظ والتحقق. يعتمد الحجم على أبعاد الصور التي التقطها كل جهاز.
- **ويندوز** يحاول تمرير الصفحة لالتقاط الجزء الذي حجبه شريط عائم. إذا بقي محجوبًا، تظهر رسالة تحدد الصفحة. للمتابعة من الصفحات المكتملة في التصدير الكامل، استخدم الرابط والمجلد وطريقة التصدير والدقّة نفسها.
- **أندرويد** يعالج نافذة تفضيلات ملفات الارتباط قبل حفظ اللقطة، ويعرض مجلد الحفظ بعد اختياره. يُظهر إشعار التقدّم أثناء استمرار المهمة في الخلفية عند تفعيل إشعارات التطبيق.
- **آخر صفحة على أندرويد** في التصدير إلى ملف واحد، إذا تعذّر التقاط الصفحة الأخيرة بعد إعادة المحاولة، يستطيع التطبيق حفظ الصفحات المكتملة في ملف موسوم «جزئي» مع نطاق الصفحات.

### تثبيت نسخة ويندوز

تحتاج إلى ويندوز x64، واتصال بالإنترنت، ومساحة للصفحات المؤقتة وملف PDF النهائي. ثبّت الأدوات التالية مرة واحدة.

| المتطلب | طريقة التجهيز |
|---|---|
| Windows PowerShell | افتح قائمة ابدأ وابحث عن **Windows PowerShell**. يستخدم البرنامج النسخة المرفقة بويندوز. [دليل Microsoft][powershell] |
| Google Chrome | نزّل مثبّت ويندوز وشغّله وأكمل التثبيت. يستخدم البرنامج Chrome لعرض الصفحات. [تنزيل Chrome][chrome] |
| Node.js 20 أو أحدث | اختر إصدار **LTS** المدعوم حاليًا، ثم **Windows Installer (.msi)** بمعمارية **x64**. اترك خيار الإضافة إلى PATH مفعّلًا. [تنزيل Node.js][node] |
| uv | إذا كان WinGet متاحًا، افتح PowerShell ونفّذ `winget install --id=astral-sh.uv -e`. ويمكنك استخدام مثبّت Windows الموجود في [دليل uv الرسمي][uv]. |

1. بعد التثبيت افتح **نافذة PowerShell جديدة** ونفّذ الأمرين أدناه. المفترض أن يظهر رقم إصدار لكل أداة.

   ```powershell
   node --version
   uv --version
   ```

2. نزّل [برنامج ويندوز][windows]، ثم انقر بزر الفأرة الأيمن على ملف ZIP واختر **استخراج الكل**. اختر مجلدًا تملك صلاحية الكتابة فيه، مثل مجلد داخل التنزيلات.
3. افتح المجلد المستخرج وشغّل **ScribdCatcher.exe** من بجانب مجلد `Assets`. عند أول تصدير تجهّز أداة uv تلقائيًا بيئة [Python 3.12][python] ومكتبتي [PyMuPDF][pymupdf] و[Pillow][pillow].
4. الصق رابطًا أو عدة روابط، كل رابط في سطر. اختر مجلد الحفظ وطريقة التصدير والدقة. اضغط **معاينة المستند المحدد** لعرض أول ثلاث صفحات، أو **بدء التصدير** لحفظ PDF مستقل لكل رابط. تُحفظ سجلات التقدّم والأخطاء في مجلد `Logs` داخل مجلد الحفظ.

يحفظ **الالتقاط المرئي** الصفحة كصورة. تحاول طريقتا **الطباعة** و**SVG** الاحتفاظ بالنص وعناصر الصفحة عندما يسمح تخطيطها بذلك. تزيد الدقة الأعلى حجم الصفحات المصوّرة.

### تثبيت نسخة أندرويد

تعلن الحزمة حدًا أدنى **Android 5.0 (API 21)**. يحتاج التطبيق إلى WebView مفعّل واتصال بالإنترنت ومساحة للحفظ. يختلف توفر تحديثات WebView بحسب الجهاز، ولم يُختبر التطبيق على كل إصدار معلن. [Android System WebView على Google Play][webview]

1. افتح [ملف APK][android] من الجوال. عند ظهور طلب إذن التثبيت، افتح **الإعدادات** من الرسالة وفعّل **السماح من هذا المصدر** للمتصفح أو مدير الملفات الذي فتح APK، ثم ارجع واضغط **تثبيت**. [دليل Google لتثبيت التطبيقات][android-help]
2. ثبّت ملف APK فوق إصدارك الحالي من سلسلة **1.0.55 إلى 1.0.58**. إذا كنت تستخدم **1.0.54**، يُثبّت الإصدار الجديد كتطبيق مستقل بسبب اختلاف التوقيع. اختر مجلد الحفظ عند أول تشغيل.
3. الصق رابط المستند، اختر طريقة التصدير واضغط **بدء الالتقاط**. يقرأ التطبيق عدد الصفحات تلقائيًا. إذا غاب العدد، يتابع الصفحات المرقمة التي تظهر في العارض وقد يحفظ ملفًا جزئيًا إذا تأخرت الصفحة التالية. يمكنك أيضًا لصق رابط HTTPS مباشر لملف PDF وحفظ الأصل.
4. للحصول على ملف واحد اترك خيار التقسيم مغلقًا. إذا انقطع هذا التصدير، افتح التطبيق واضغط **استئناف**. وللحفظ على أجزاء، فعّل خيار **حفظ كل 12 صفحة في ملف PDF مستقل**. بعد الانتهاء يمكنك فتح الناتج أو مشاركته.

## English

ScribdCatcher exports pages displayed in the Scribd reader to an ordered PDF. On Windows you can preview a document and process a list of links. On Android you can save a document, then open or share it from your phone.

| Platform | Version | Download |
|---|---|---|
| Windows x64 | 1.0.33 | [Download Windows ZIP][windows] |
| Android | 1.0.59 | [Download Android APK][android] |

### What's new in Android 1.0.59?

- Fixed **View on Scribd** inside the preview. You can open the pasted document before choosing a save folder or starting capture.
- Added a **View on Scribd** button below the preview. It appears as soon as you enter a valid document link, even while the preview loads.
- Replacing the link now opens the newly selected document. If Android cannot open it, a message prompts you to check that a browser is enabled.

[Release history](https://github.com/atharui/ScribdCatcher/releases)

### Export features

- **Both platforms** now name the output `Document title - ScribdCatcher.pdf`. If the title is unavailable, the app uses the URL name or document ID.
- **Compression and saving** run after capture. Choose Balanced (default) for smaller files or Lossless to retain capture detail. The interface shows assembly progress followed by saving and verification. Output size depends on the dimensions captured on each device.
- **Windows** repositions the page when a floating control covers part of it. A persistent obstruction reports the page number. To resume a full export, use the same link, destination, export method and capture scale.
- **Android** handles cookie preferences before saving a capture, displays the selected destination and reports progress in a notification while the task continues in the background and notifications are enabled.
- **Last-page recovery on Android** can save the completed pages of a single-file export if the last page remains unavailable after retries. The filename identifies the partial result and its page range.

### Install on Windows

Use x64 Windows with internet access and enough disk space for temporary pages and the final PDF. Set up these tools once.

| Requirement | Setup |
|---|---|
| Windows PowerShell | Search for **Windows PowerShell** in Start. The app uses the version included with Windows. [Microsoft guide][powershell] |
| Google Chrome | Download and run the Windows installer. The app uses Chrome to display pages. [Download Chrome][chrome] |
| Node.js 20 or later | Select a currently supported **LTS** release and the **Windows x64 Installer (.msi)**. Keep the option to add Node.js to PATH enabled. [Download Node.js][node] |
| uv | With WinGet, run `winget install --id=astral-sh.uv -e` in PowerShell. The [official uv installation guide][uv] also provides a Windows installer. |

1. Open a **new PowerShell window** and check that both commands print a version.

   ```powershell
   node --version
   uv --version
   ```

2. Download the [Windows ZIP][windows], right-click it and select **Extract All**. Choose a writable folder, such as a subfolder of Downloads.
3. Open the extracted folder and run **ScribdCatcher.exe** beside the `Assets` folder. On the first export, uv automatically prepares [Python 3.12][python], [PyMuPDF][pymupdf] and [Pillow][pillow].
4. Paste one document link per line and choose the destination, export method and resolution. Use **Preview selected document** to see up to three pages, or **Start export** to save one PDF per link. Progress and errors are recorded in the `Logs` subfolder of the destination.

**Visible capture** saves pages as images. **Print** and **SVG** try to preserve text and page elements when the layout allows. Higher resolutions increase the size of image-based pages.

### Install on Android

The APK declares **Android 5.0 (API 21)** as its minimum. Enable WebView, connect to the internet and allow space for the export. Available WebView updates depend on the device. Device testing has not covered every declared Android version. [Android System WebView on Google Play][webview]

1. Open the [APK download][android] on your phone. If prompted, open **Settings**, enable **Allow from this source** for the browser or file manager that opened the APK, then go back and tap **Install**. [Google's installation guide][android-help]
2. Install the APK over **1.0.55 through 1.0.58**. If you use **1.0.54**, the new version installs alongside it because the signing identity changed. Select a destination folder on first use.
3. Paste a document link, select the export method and start capture. The app detects the page count. When the viewer omits the total, it follows the numbered pages as they appear and may save a partial file if the next page times out. You can also paste a direct HTTPS PDF link to save the original.
4. Leave split output off for a single PDF. If that export is interrupted, reopen the app and tap **Resume**. To save separate files, enable **Long documents** to write up to 12 pages per part. Open or share the result after saving.

[windows]: https://github.com/atharui/ScribdCatcher/raw/refs/heads/main/downloads/ScribdCatcher-Windows-1.0.33.zip
[android]: https://github.com/atharui/ScribdCatcher/releases/download/android-1.0.59/ScribdCatcher-Android-1.0.59.apk
[powershell]: https://learn.microsoft.com/en-us/powershell/scripting/what-is-windows-powershell
[chrome]: https://www.google.com/chrome/
[node]: https://nodejs.org/en/download
[uv]: https://docs.astral.sh/uv/getting-started/installation/
[python]: https://docs.python.org/3.12/
[pymupdf]: https://pypi.org/project/PyMuPDF/
[pillow]: https://pypi.org/project/Pillow/
[webview]: https://play.google.com/store/apps/details?id=com.google.android.webview
[android-help]: https://support.google.com/android/answer/9457058
