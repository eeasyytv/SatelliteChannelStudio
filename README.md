# SatelliteChannelStudio

**العربية** · [English](#english)

برنامج ويندوز لتحرير ملف قنوات الرسيفر (db15S): تفتح ملف القنوات، تشوف الأقمار والترددات والقنوات في جدول واحد، وتعدّل وتنضّف وترتّب، وتحفظ نسخة جديدة بالصيغة اللي صندوقك بيقراها.

Windows app for editing satellite receiver channel files (db15S): open a channel file, see satellites, transponders and channels in one table, edit, clean and sort them, then save a new copy in the format your box reads.

- **الإصدار / Version:** 2.0.12
- **النظام / Platform:** Windows فقط (Windows only) — لا يوجد إصدار لماك أو لينكس.
- **التثبيت / Install:** فك الضغط وشغّل الـ exe. مفيش تثبيت ومفيش ملفات على النظام.
- **فيديو البرنامج:** [شاهد البرنامج شغال على يوتيوب](https://youtu.be/jiDxuV06iDE)
- **Program video:** [watch the program running on YouTube](https://youtu.be/jiDxuV06iDE)

## التحميل

أحدث إصدار دايمًا هنا: [صفحة الإصدارات](https://github.com/eeasyytv/SatelliteChannelStudio/releases/latest)

- **v2.0.12:** `1-SatelliteChannelStudio-win-v2.0.12-7ca46fa4.zip` — 1,894,922 بايت (1.81 ميجا)، من قسم Assets في صفحة الإصدار. جواه `SatelliteChannelStudio-win_x64.exe` و`resources.neu`.
- **SHA-256:** `222de013e238d083ba3ccd78e3feae104e2e07105da7b640f79962750de0e334`
- **MD5:** `7ca46fa4d9b4a44a7ebdc20658873bdb`
- البرنامج حزمة مجمّعة في الملفين اللي فوق (Neutralino).

> ⚠️ **الـ exe غير موقّع (unsigned).** أول تشغيل ممكن Windows SmartScreen يظهر تحذير «Windows protected your PC». دوس **More info** ثم **Run anyway**. ده بيحصل مع أي برنامج ويندوز مش موقّع بشهادة توقيع مدفوعة، ومش معناه إن الملف فيه مشكلة.
>
> The exe is unsigned. On first run Windows SmartScreen may show "Windows protected your PC". Click **More info** → **Run anyway**.

---

## الفيتشرز

### 1. فتح الملف وحفظ نسخة جديدة
- بيفتح ملفات قنوات **db15S** مباشرة، وبيقرا الأقمار والترددات والقنوات كلها في الجدول.
- **حفظ نسخة جديدة** بست صيغ: `own.bin` و `36x36x92` و `36x36x100` و `36x32x88` و `36x32x92` و `sdx.json`.
- **تصدير كل الصيغ مرة واحدة:** تختار فولدر مرة واحدة، وكل صيغة تطلع في ملف لوحدها بلاحقة ثابتة (ومعاها مجلد `enigma2`)، فمستحيل ملفين يقعوا على بعض.
- النافذة بتوريك كل ملف هيتكتب وإيه اللي هيتخطى وليه **قبل** ما تكتب أي حاجة.
- مفيش استبدال لملف موجود غير لما تعلّم «استبدال الملفات الموجودة»، والملف الأصلي مرفوض إنه يبقى هدف الحفظ.

### 2. جدول القنوات: فلاتر وبحث وأعمدة
- جدول واحد لكل القنوات، فيه القمر والتردد والاستقطاب ومعدل الترميز والـ **SID**، وكل الأعمدة قابلة للترتيب.
- بحث فوري في الأسماء، وفلاتر على التردد والقمر، وتحديد نطاق شغل (كل الأقمار أو المحدد أو التاب الحالي).
- عمود الاسم الطويل بيتقصّر بنقط والاسم الكامل يظهر في التولتيب، فالصفوف مش بتتكسر.
- ترتيب بالتردد أو بالقمر، وزرار **«ترتيب الملف»** بيرجّع القنوات لترتيب الملف الأصلي بالحرف (بيظهر بس لما الجدول يبقى مش على ترتيب الملف).

### 3. إضافة وتعديل ونسخ ونقل
- **إضافة** قناة جديدة، **تعديل** أي قناة، **حذف**، **نسخ** قناة، و**نقل إلى قمر آخر** (بيتغيّر القمر والتردد جوه الريكورد نفسه).
- **أعلى / أسفل** لتحريك القناة خطوة، و**ترتيب** القنوات بالطريقة اللي تحبها، و**تطبيق الترتيب على الملف** كخطوة أخيرة.
- الشريط مرتّب بمنطق الشغل: إضافة، تعديل، ترتيب، أعلى، أسفل، نقل إلى قمر، نسخ، تنظيف، حذف، استيراد وتصدير.

### 4. حذف التكرار بمعايير مستقلة
- خمس خانات كل واحدة لوحدها: **الاسم**، **التردد**، **معدل الترميز (Symbol Rate)**، **القمر**، **SID**. اللي تعلّمه لازم يتطابق، وأي خلطة شغالة.
- **فرق مسموح** في التردد (0–10، الافتراضي 5) وفي معدل الترميز (0–500، الافتراضي 100)، والفرق بيتحسب فوق وتحت. صفر في الاتنين = مطابقة بالظبط.
- التردد معناه التردد + الاستقطاب + معدل الترميز، لأن 11747 H مش زي 11747 V. والقمر معناه سجل القمر نفسه، فقمرين على نفس الموقع بيفضلوا اتنين.
- **عداد حي** قبل التطبيق: كام مجموعة متكررة وكام قناة هتتشال، وتقدر تفتح كل مجموعة وتشوفها.
- **اختيار النسخة اللي تفضل** في كل مجموعة: أقدم، أحدث، أو يدوي بنفسك.
- **اختيار ذكي** بيفضّل HD على SD، و**تفضيل لغة** (عربي أو إنجليزي).
- ترتيب الأولويات: اختيارك اليدوي، بعده الاختيار الذكي، بعده تفضيل اللغة، وأخيرًا الأقدم أو الأحدث.
- سجل التنفيذ بيقول رقم الريكورد واسم القناة والقمر والتردد.

### 5. تنظيف وتحويل الأسماء
- **تحويل بين العربي والإنجليزي** بجدول أسماء مراجَع جوه البرنامج: «حوّل لإنجليزي» أو «حوّل لعربي»، مع **معاينة قبل التنفيذ**.
- الجدول شغال من غير أي ملفات جانبية. أي سطر تضيفه أو تعدّله بيتخزن في ملف صغير جنب البرنامج، وسطورك هي اللي تكسب، فالتحديثات مش بتمسح شغلك.
- الاسم اللي مش في جدول الاتجاه المختار بيفضل زي ما هو وبيتعلّم **للمراجعة** بدل ما يتخمّن.
- **تنظيف التطويل** (الكشيدة القديمة) بيتشال من الليستة كلها.
- **إضافة كشيدة:** بتحط كشيدة بين كل حرفين متصلين عشان الاسم يبان أوضح على شاشة الرسيفر، والحرف الأول بيتوصل بالكشيدة مش واقف لوحده. الاسم اللي يعدّي حد خانة الاسم (42 حرف) بياخد علامة مراجعة من غير كشيدة.

### 6. تصدير بمؤشر واضح
- أثناء التصدير: اللوجو بيلف، والنص بيقول «جاري التصدير: صيغة 3 من 7» مع نسبة ووقت، والأزرار بتتعطّل لحد ما يخلص، فالواجهة مش بتتجمّد ومفيش ضغط مكرر.

### 7. استيراد ودمج وتحويل بين الصيغ
- **استيراد MStar** و**دمج ملف آخر** في الملف المفتوح (لكل واحد مدخل واحد في «استيراد/تصدير»).

---

<a id="english"></a>
# English

SatelliteChannelStudio is a Windows app for editing satellite receiver channel files (db15S): open a channel file, see satellites, transponders and channels in one table, edit, clean and sort them, then save a new copy in the format your box reads.

- **Version:** 2.0.12
- **Platform:** Windows 10 and 11 only. There is no macOS or Linux build.
- **Install:** unzip the file and run the exe. No installer, and no files written to the system.
- **Program video:** [watch the program running on YouTube](https://youtu.be/jiDxuV06iDE)

## Download

The latest release is always here: [releases page](https://github.com/eeasyytv/SatelliteChannelStudio/releases/latest)

- **v2.0.12:** `1-SatelliteChannelStudio-win-v2.0.12-7ca46fa4.zip` — 1,894,922 bytes (1.81 MB), from the Assets section of the release page.
- **SHA-256:** `222de013e238d083ba3ccd78e3feae104e2e07105da7b640f79962750de0e334`
- **MD5:** `7ca46fa4d9b4a44a7ebdc20658873bdb`
- It contains two files: `SatelliteChannelStudio-win_x64.exe` and `resources.neu`.
- Other releases: [releases page](https://github.com/eeasyytv/SatelliteChannelStudio/releases)

## How to run

1. Unzip the file into a folder on your machine.
2. Keep `resources.neu` next to `SatelliteChannelStudio-win_x64.exe`; the app loads its interface from that file.
3. Run `SatelliteChannelStudio-win_x64.exe`. Nothing gets installed, and nothing is written to the system.
4. The app opens on a start screen; when loading finishes, press the **Enter the app** button.
5. On the first run Windows SmartScreen may warn you because the exe is not code-signed. If it does: **More info**, then **Run anyway**.

> ⚠️ **The exe is unsigned.** That warning appears with any Windows program that has no paid signing certificate, and it does not mean the file has a problem.

## New in 2.0.12

- **5,800-channel cap on the Starnet profile:** a file with more than 5,800 channels stops on that profile and opens a trim dialog to pick what goes before you carry on; "export all formats" is refused above the ceiling, and the app's own save format is left alone by the cap.
- **Zoom control restored:** zoom works again in steps of 70%, 100%, 125% and 150%, with fixed-size controls.
- **Stale-source guard:** the build refuses to run when a stale `.src` differs from `index.html`.

## Features

### 1. Open a file, save a new copy
- Opens **db15S** channel files directly, and reads every satellite, transponder and channel into the table.
- **Save a new copy** in six formats: `own.bin`, `36x36x92`, `36x36x100`, `36x32x88`, `36x32x92` and `sdx.json`.
- **Export all formats at once:** pick a folder once, and every format lands in its own file with a fixed suffix (plus an `enigma2` folder), so two files can never collide.
- The window shows every file it will write, what it will skip and why, **before** it writes anything.
- An existing file is never replaced unless you tick "replace existing files", and the original file is refused as a save target.

### 2. Channel table: filters, search, columns
- One table for all channels, with satellite, frequency, polarity, symbol rate and **SID**, and every column sorts.
- Instant search over names, filters on frequency and satellite, and a work scope (all satellites, the selected ones, or the current tab).
- A long name is shortened with an ellipsis and the full name shows in the tooltip, so rows never wrap.
- Sort by frequency or satellite, and the **"file order"** button puts the channels back in the original file order (it appears only when the table is not in file order).

### 3. Add, edit, copy, move
- **Add** a channel, **edit** any channel, **delete**, **copy** a channel, and **move to another satellite** (the satellite and the frequency change inside the record itself).
- **Up / down** to move a channel one step, **sort** the channels the way you want, and **apply the order to the file** as a last step.
- The toolbar follows the work order: add, edit, sort, up, down, move to satellite, copy, clean, delete, import and export.
- **Undo and redo** in one click.

### 4. Duplicate removal with independent criteria
- Five separate boxes: **name**, **frequency**, **symbol rate**, **satellite**, **SID**. Whatever you tick has to match, and any mix works.
- **Allowed difference** on frequency (0-10, default 5) and on symbol rate (0-500, default 100), counted both up and down. Zero on both means an exact match.
- Frequency means frequency + polarity + symbol rate, because 11747 H is not 11747 V. Satellite means the satellite record itself, so two satellites on the same position stay two.
- A **live counter** before you apply: how many duplicate groups and how many channels will go, and you can open each group and look at it.
- **Pick the copy that stays** in each group: oldest, newest, or manual.
- **Smart pick** prefers HD over SD, plus a **language preference** (Arabic or English).
- Priority order: your manual pick, then the smart pick, then the language preference, and last the oldest or newest.
- The run log states the record number, the channel name, the satellite and the frequency.

### 5. Name cleaning and conversion
- **Convert between Arabic and English** with a reviewed name table inside the app: "convert to English" or "convert to Arabic", with a **preview before applying**.
- The table needs no side files. Any line you add or edit is stored in a small file next to the app, and your lines win, so updates do not wipe your work.
- A name that is not in the chosen direction's table stays as it is and is flagged **for review** instead of being guessed.
- **Tatweel cleanup** removes the old kashida from the whole list.
- **Add kashida:** puts a kashida between every two joined letters so the name reads better on the receiver screen, and the first letter joins the kashida instead of standing alone. A name that goes over the name field limit (42 characters) gets a review flag instead of a kashida.

### 6. Export with a clear progress indicator
- During export the logo spins, the text says "exporting: format 3 of 7" with a percentage and a time, and the buttons stay disabled until it finishes, so the interface never freezes and a second click cannot happen.

### 7. Import and merge
- **MStar import** and **merge another file** into the open file (one entry each under "import/export").
