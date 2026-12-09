# Satellite Channel Studio

**العربية** · [English](#english)

برنامج ويندوز لتحرير ملف قنوات الرسيفر (db15S): تفتح ملف القنوات، تشوف الأقمار والترددات والقنوات في جدول واحد، وتعدّل وتنضّف وترتّب، وتحفظ نسخة جديدة بالصيغة اللي صندوقك بيقراها.

Windows app for editing satellite receiver channel files (db15S): open a channel file, see satellites, transponders and channels in one table, edit, clean and sort them, then save a new copy in the format your box reads.

- **الإصدار / Version:** 2.0.2
- **النظام / Platform:** Windows فقط (Windows only) — لا يوجد إصدار لماك أو لينكس.
- **التثبيت / Install:** فك الضغط وشغّل الـ exe. مفيش تثبيت ومفيش ملفات على النظام.

## التحميل

- **v2.0.2:** [SatelliteChannelStudio-win-v2.0.2.zip](https://github.com/eeasyytv/satellite-channel-studio/releases/download/v2.0.2/1-SatelliteChannelStudio-win-v2.0.2-c10b392b.zip) — جواه ملفين: `SatelliteChannelStudio-win_x64.exe` و`resources.neu`.
- **SHA-256:** `3cdb8db72ece7e22dc7deb661651586294889f251b145069b2a3b16f0d0bc3ba`
- الكود متجمّع ومشوّش (code is bundled and obfuscated).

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
- **تحويل** بين الصيغ، عشان تستورد ملف من نوع وتصدّره لنوع تاني.

### 8. تراجع وواجهة عربي/إنجليزي
- **تراجع** عن التعديلات.
- **اختصارات الكيبورد:** أسهم الكيبورد بتتنقل في جدول القنوات صف لفوق وتحت، شاشة كاملة، وأول وآخر صف. **Enter** بينفّذ تأكيد الحذف، و**Esc** بيلغي في كل النوافذ.
- **واجهة عربي وإنجليزي** كاملة، وكل النوافذ المفتوحة بتتبع زرار اللغة: الشروط والنطاق والمجموعة المفتوحة واختيار النسخة وقائمة التصدير والفولدر وعلامة الاستبدال والملخص ونافذة النقل. نافذة القناة/القمر بتفضل بلغتها لحد ما تقفلها، عشان النص اللي انت كاتبه فيها ميتسمحش.

---

<a id="english"></a>
# English

Satellite Channel Studio is a Windows app for editing satellite receiver channel files (db15S). It reads the satellites, transponders and channels into one table so you can edit, clean, sort and save a new copy in the format your receiver reads.

- **Version:** 2.0.2
- **Platform:** Windows only. No macOS or Linux build.
- **Install:** unzip and run the exe. No installer, nothing written to the system.

## Download

- **v2.0.2:** [SatelliteChannelStudio-win-v2.0.2.zip](https://github.com/eeasyytv/satellite-channel-studio/releases/download/v2.0.2/1-SatelliteChannelStudio-win-v2.0.2-c10b392b.zip) contains `SatelliteChannelStudio-win_x64.exe` and `resources.neu`.
- **SHA-256:** `3cdb8db72ece7e22dc7deb661651586294889f251b145069b2a3b16f0d0bc3ba`
- The code is bundled and obfuscated.

> ⚠️ **The exe is unsigned.** On first run Windows SmartScreen may show "Windows protected your PC". Click **More info** → **Run anyway**. This happens with any Windows app without a paid code-signing certificate; it does not mean the file is faulty.

## Features

### 1. Open a file, save a new copy
- Opens **db15S** channel files directly and loads every satellite, transponder and channel into the table.
- **Save as a new copy** in six formats: `own.bin`, `36x36x92`, `36x36x100`, `36x32x88`, `36x32x92`, `sdx.json`.
- **Export all formats at once:** pick one folder and every format is written to its own file with a fixed suffix (plus an `enigma2` folder), so two outputs can never collide.
- The dialog lists every file that will be written, what will be skipped and why, **before** anything is written.
- Existing files are never replaced unless you tick "replace existing files", and the source file can never be the save target.

### 2. Channel table: filters, search, columns
- One table for every channel, with satellite, frequency, polarity, symbol rate and **SID**; every column is sortable.
- Live search over names, frequency and satellite filters, and a work scope (all satellites, the selected ones, or the current tab).
- Long names are truncated with an ellipsis and shown in full in a tooltip, so rows stay readable.
- Sort by frequency or satellite, and a **"file order"** button that puts the channels back in the original file order (it appears only while the table is not in file order).

### 3. Add, edit, copy, move
- **Add** a channel, **edit** any channel, **delete**, **copy** a channel, and **move to another satellite** (changes the satellite and frequency inside the record itself).
- **Up / down** to move a channel one step, **sort** channels the way you want, and **apply the order to the file** as the last step.
- The toolbar follows the workflow: add, edit, sort, up, down, move to satellite, copy, clean, delete, import and export.

### 4. Duplicate removal with independent criteria
- Five separate checkboxes: **name**, **frequency**, **symbol rate**, **satellite**, **SID**. Whatever you tick has to match, and any combination works.
- **Tolerance** on frequency (0–10, default 5) and on symbol rate (0–500, default 100), applied in both directions. Zero in both means an exact match.
- Frequency means frequency + polarity + symbol rate, because 11747 H is not 11747 V. Satellite means the satellite record itself, so two satellites on the same orbital position stay two.
- **Live counters** before you apply: how many duplicate groups and how many channels will be removed, and you can open each group and inspect it.
- **Pick which copy to keep** per group: oldest, newest, or manual.
- **Smart pick** prefers HD over SD, plus a **language preference** (Arabic or English).
- Priority order: your manual pick, then smart pick, then language preference, then oldest or newest.
- The run log shows the record number, channel name, satellite and frequency.

### 5. Name cleaning and conversion
- **Convert between Arabic and English** using a reviewed name table built into the app: "convert to English" or "convert to Arabic", with a **preview before applying**.
- The table needs no side files. Any row you add or edit is stored in a small file next to the app, and your rows win, so updates never overwrite your work.
- A name that is not in the chosen direction's table is left as it is and **flagged for review** instead of being guessed.
- **Tatweel cleanup** removes existing kashida from the whole list.
- **Add kashida** inserts kashida between every pair of joined letters so the name reads better on a receiver's display, with the first letter joined to the kashida rather than left alone. A name that exceeds the 42-character name field gets a review mark instead.

### 6. Export with a clear progress indicator
- During export the logo spins, the text reads "Exporting: format 3 of 7" with a percentage and time, and the buttons are disabled until it finishes, so the window does not freeze and nothing is clicked twice.

### 7. Import, merge, format conversion
- **MStar import** and **merge another file** into the open file (one entry each under Import/Export).
- **Format conversion**, so a file imported as one type can be saved as another.

### 8. Undo and Arabic/English UI
- **Undo** for edits.
- **Keyboard shortcuts:** the arrow keys move through the channel table a row at a time, a full screen, or to the first and last row. **Enter** confirms a delete, and **Esc** cancels in every dialog.
- **Full Arabic and English interface**, and open dialogs follow the language button: criteria and scope, the open group, copy selection, the export list and folder, the replace flag, the summary and the move dialog. The channel/satellite dialog stays in its language until you close it, so text you typed there is not lost.
