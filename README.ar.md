<p><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>العربية</b> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a></p>

<div dir="rtl">

<div align="center">

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest"><img src="assets/banner.svg" width="100%" alt="حاسبة push fold في Pushfold: يد K9 من نفس النوع من مقعد الـ cutoff مع 5.4 بلايند كبير في مرحلة الفقاعة بثلاثة مراكز مدفوعة، والجواب SHOVE"></a>

<h1 dir="rtl">Pushfold — حاسبة Push Fold مجانية لـ Windows وmacOS وLinux</h1>

Pushfold حاسبة push/fold وICM مجانية ومفتوحة المصدر لـ Windows وmacOS وLinux، تخبرك هل تدفع بكل رقائقك (shove) أم تنسحب (fold) بحسب يدك وأحجام الرقائق (stacks) وهيكل الجوائز.

اكتب الموقف. تحصل على كلمة واحدة، **SHOVE** أو **FOLD**، ومعها النطاق (range) كاملًا على شبكة 13×13. إنها **حاسبة push fold** و**حاسبة ICM** وأداة **Nash push/fold** لمرحلة **فقاعة SNG** ولعب البطولات بستاك قصير، من دون أي رقم لم تطلبه.

[![أحدث إصدار من Pushfold](https://img.shields.io/github/v/release/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=ff4438&label=release)](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest)
[![إجمالي تنزيلات Pushfold](https://img.shields.io/github/downloads/CyanMillerSaw/poker-pushfold/total?style=flat-square&labelColor=141517&color=222327&label=downloads)](https://github.com/CyanMillerSaw/poker-pushfold/releases)
[![نجوم Pushfold على GitHub](https://img.shields.io/github/stars/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=222327)](https://github.com/CyanMillerSaw/poker-pushfold/stargazers)
[![رخصة MIT](https://img.shields.io/badge/license-MIT-222327?style=flat-square&labelColor=141517)](LICENSE)
![Windows وmacOS وLinux](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-222327?style=flat-square&labelColor=141517)
![نموذج ICM: Malmuth-Harville](https://img.shields.io/badge/ICM-Malmuth--Harville-222327?style=flat-square&labelColor=141517)
![18+، أداة دراسة](https://img.shields.io/badge/18%2B-study%20tool-222327?style=flat-square&labelColor=141517)
[![دردشة مجتمع Pushfold](https://img.shields.io/badge/chat-Discord-222327?style=flat-square&labelColor=141517)](https://github.com/DISCORD_INVITE)

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Windows-ff4438?style=for-the-badge&labelColor=141517" width="178" alt="تنزيل حاسبة push fold ‏Pushfold لـ Windows"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-macOS-ff4438?style=for-the-badge&labelColor=141517" width="164" alt="تنزيل حاسبة push fold ‏Pushfold لـ macOS"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Linux-ff4438?style=for-the-badge&labelColor=141517" width="156" alt="تنزيل حاسبة push fold ‏Pushfold لـ Linux"></a>

<img src="assets/gifs/shove-or-fold-calculator.gif" width="92%" alt="حاسبة shove أو fold في Pushfold: أربع أيدٍ من مقعد الـ cutoff بستاك 5.4 بلايند كبير تقلب الجواب بين SHOVE وFOLD">

</div>

<a id="at-a-glance"></a>
## نظرة سريعة

| | |
|---|---|
| **ما هو** | حاسبة push/fold وICM لسطح المكتب: تُدخل يدك والستاكات والبلايندز وهيكل الجوائز، فتحصل على SHOVE / FOLD (أو CALL / FOLD) والنطاق |
| **السعر والرخصة** | مجاني ومفتوح المصدر برخصة MIT. لا إعلانات، لا حساب، لا نسخة مدفوعة |
| **الأنظمة** | Windows 10 / 11 (x64)، وmacOS 12+ (Apple Silicon وIntel)، وLinux x64 (AppImage و.deb) |
| **النموذج** | نموذج الرقائق المستقل ICM (Malmuth-Harville) لحصة الجوائز؛ وتوازن push/fold للنطاقات |
| **حدود النموذج** | إما all-in أو fold فقط؛ لاعب واحد على الأكثر يجاري (call)؛ يد واحدة في كل مرة. التفاصيل في [النموذج وحدوده](#model) |
| **حجم الطاولة** | من 2 إلى 9 لاعبين، والستاكات بالبلايند الكبير أو بالرقائق، مع ante اختياري |
| **بياناتك** | المواقف المحفوظة في ملف محلي واحد. لا سحابة، لا تتبّع (telemetry)، يعمل دون إنترنت |
| **ما لا يفعله أبدًا** | قراءة برنامج بوكر، أو النظر إلى الشاشة، أو استيراد يد جارية، أو تقديم نصيحة أثناء يد بأموال حقيقية |

<a id="contents"></a>
## المحتويات

- [كيف تقرأ الجواب](#read)
- [ثلاثة مواقف محلولة](#spots)
- [الـ ICM في خمسة أسطر](#icm)
- [النموذج وحدوده](#model)
- [ما الذي يغيّر النطاق](#changes)
- [الجوائز والمواقف المحفوظة والإعدادات](#screens)
- [لقطات الشاشة](#screenshots)
- [التنزيل والتثبيت](#download)
- [البدء السريع](#quick-start)
- [Pushfold مقارنةً بحاسبات أخرى](#compare)
- [لمن هو](#use-cases)
- [الأسئلة الشائعة](#faq)
- [خارطة الطريق](#roadmap) · [التقنيات المستخدمة](#built-with) · [المساهمة](#contributing) · [الرخصة وإخلاء المسؤولية](#licence)

<a id="read"></a>
## كيف تقرأ الجواب

تنقسم النافذة إلى نصفين.

- **اليسار: الموقف.** ورقتاك، واللاعبون بترتيب الدور مع ستاكاتهم، والبلايندز، وهيكل الجوائز. كل ذلك تكتبه أو تختاره بنفسك.
- **اليمين: الجواب.** كتلة واحدة، SHOVE بالأحمر أو FOLD بالرمادي، مع جملة تشرح السبب. تحتها شبكة 13×13: الخانات الحمراء هي الأيدي التي تدفع all-in (أو تجاري) في هذا الموقف، ويدك داخل إطار أبيض، والرقم الكبير هو نسبة النطاق من مجموع الأيدي الابتدائية البالغ 1,326 يدًا.

الأزواج على القطر، والأيدي من نفس النوع (suited) فوقه، والأيدي من نوعين مختلفين (offsuit) تحته. إذا كانت خانة يدك حمراء فالجواب SHOVE. هذا هو دليل الشاشة الرئيسية كله.

<a id="spots"></a>
## ثلاثة مواقف محلولة

المواقف الثلاثة مأخوذة من لقطات الشاشة وملفات GIF في هذا المستودع ومن نموذج التصميم في [`design/model/`](design/model/spots.js). حصة الجوائز (prize equity) معروضة كنسبة من مجموع الجوائز.

> **النطاقات أدناه توضيحية.** مصدرها نموذج صغير بُني لرسم التصاميم (equity بطريقة Monte Carlo، وfictitious play على 169 فئة من الأيدي). قد يختلف المحرك الذي سيصدر بيد أو يدين عند حافة النطاق. راجع [Verify before publishing](design/DESIGN.md#verify-before-publishing).

### الموقف 1 — K♠ 9♠ من مقعد الـ cutoff في مرحلة الفقاعة

<img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="نتيجة حاسبة push fold في Pushfold: K9 من نفس النوع من مقعد الـ cutoff مع 5.4 بلايند كبير، والجواب SHOVE ونطاق دفع بنسبة 24%">

| المدخلات | |
|---|---|
| اللاعبون بالترتيب | CO **أنت 5.4 bb** · BTN 8.5 bb · SB 5.3 bb · BB 3.4 bb |
| البلايندز | 200/400، بلا ante |
| الجوائز | 50/30/20 (بقي 4، وتُدفع جوائز لـ 3: الفقاعة) |
| اليد | K♠ 9♠ |

| النتيجة | |
|---|---|
| الجواب | **SHOVE** |
| نطاق الدفع | 24% من الأيدي (316 تركيبة): 33+, A2s+, K9s+, Q9s+, J9s+, T9s, A7o+, A5o, A4o, KTo+, QJo |
| حصة الجوائز عند fold | 26.60% من مجموع الجوائز |
| حصة الجوائز عند shove | 26.68% من مجموع الجوائز |

تقع K9s على الحافة السفلى للنطاق: الدفع بكل الرقائق يساوي أقل من عُشر نقطة مئوية من مجموع الجوائز زيادةً على الانسحاب. الفرق ضئيل، لكن الجواب SHOVE.

### الموقف 2 — الطاولة نفسها، J♥ 10♦

<img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="حاسبة push fold تجيب FOLD ليد J10 من نوعين مختلفين من مقعد الـ cutoff في فقاعة SNG في Pushfold">

| المدخلات | |
|---|---|
| الموقف | نفس الموقف 1 |
| اليد | J♥ 10♦ |

| النتيجة | |
|---|---|
| الجواب | **FOLD** |
| نطاق الدفع | دون تغيير، 24%. يد JTo خارجه |
| الدفع ناقص الانسحاب | −0.05% من مجموع الجوائز |
| ما الذي يغيّره | مع 6.9 bb في مقعد الـ cutoff (والباقي كما هو) يتسع النطاق إلى 31% وتصبح JTo يد SHOVE |

<img src="assets/gifs/push-fold-range-by-stack-size.gif" width="92%" alt="نطاق push fold بحسب حجم الستاك في Pushfold: يرتفع ستاك الـ cutoff من 5.4 إلى 7.4 بلايند كبير، فيتسع نطاق الدفع من 24% إلى 34% وتنقلب J10 من FOLD إلى SHOVE">

### الموقف 3 — مواجهة all-in في البلايند الكبير

<img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="حاسبة ICM للمجاراة أو الانسحاب في الفقاعة في Pushfold: AJ من نوعين مختلفين في البلايند الكبير أمام all-in من البلايند الصغير، والجواب CALL ونطاق مجاراة بنسبة 10%">

| المدخلات | |
|---|---|
| اللاعبون بالترتيب | CO 3.0 bb ينسحب · BTN 6.3 bb ينسحب · SB 7.4 bb **all-in** · BB **أنت 5.8 bb** |
| البلايندز | 200/400، بلا ante |
| الجوائز | 50/30/20 |
| اليد | A♦ J♣ |

| النتيجة | |
|---|---|
| الجواب | **CALL** |
| نطاق المجاراة | 10% من الأيدي (138 تركيبة): 66+, A8s+, KTs+, ATo+ |
| حصة الجوائز عند fold | 23.67% من مجموع الجوائز |
| حصة الجوائز عند call | 24.36% من مجموع الجوائز |

ما زال على الطاولة ستاك من 3 bb، لذلك فإن الخروج هنا مكلف جدًا: البلايند الكبير يجاري 10% فقط أمام بلايند صغير يدفع all-in بأي ورقتين. وفي الموقف نفسه مع **الفائز يأخذ كل شيء** يتسع نطاق المجاراة إلى 56%. هذا الفرق هو بالضبط ما وُجد الـ ICM من أجله.

<a id="icm"></a>
## الـ ICM في خمسة أسطر

1. الرقائق ليست مالًا. في البطولة، قيمة ستاكك تعتمد على هيكل الجوائز.
2. يمنح **نموذج الرقائق المستقل (Independent Chip Model)** كل لاعب احتمالًا لإنهاء البطولة في كل مركز مدفوع، انطلاقًا من الستاكات وحدها.
3. **Malmuth-Harville:** احتمال أن تحلّ أولًا هو حصتك من الرقائق؛ وللمركز الثاني تُخرج الفائز وتأخذ حصتك مما تبقى، على كل الفائزين الممكنين؛ وهكذا.
4. حصتك من الجوائز هي مجموع *احتمال كل مركز × جائزة ذلك المركز*.
5. يقارن Pushfold حصة الجوائز عند الانسحاب بحصة الجوائز عند الدفع (أو المجاراة) ويعرض الأكبر.

**مثال.** مجموع جوائز $1,000 موزّع 50/30/20، وثلاثة لاعبين لديهم 5,000 / 3,000 / 2,000 رقاقة. صاحب أكبر ستاك يملك 50% من الرقائق لكن حصته من الجوائز **$383.93** فقط؛ والآخران يملكان **$327.50** و**$288.57**. صاحب الستاك القصير يملك 20% من الرقائق و29% من المال. لهذا يستطيع الستاك القصير أن ينسحب بأيدٍ تبدو دفعًا سهلًا إذا حسبتها بالرقائق وحدها.

<a id="model"></a>
## النموذج وحدوده

| يفترض Pushfold | ماذا يعني ذلك لك |
|---|---|
| كل لاعب لا يستطيع إلا الدفع all-in أو الانسحاب | صحيح للستاكات القصيرة (نحو 15 bb فأقل)؛ وخاطئ للعب العميق مع الرفع والـ limp |
| **تقريب المجاري الواحد (single-caller approximation):** حين يجاري لاعب واحد، ينسحب كل من بعده | قريب جدًا في الواقع، لأن المجاراة الثانية لـ all-in نادرة؛ والقدور (البوت) بثلاثة لاعبين غير ممثلة في النموذج |
| الخصوم يلعبون نطاقات التوازن | اللاعبون الحقيقيون يجارون بتشدد أو بتساهل زائد. الجواب خط أساس، لا قراءة لشخص بعينه |
| يد واحدة في كل مرة | البلايندز والمواقع في اليد التالية غير ممثلة (لا محاكاة لـ "future game") |
| حذف الأوراق (card removal) بين اليدين المتواجهتين | ورقتاك تغيّران ما يمكن أن يحمله المجاري؛ وهذا محسوب |
| الأيدي المختلطة تُعرض كـ fold | اليد التي يلعبها التوازن في بعض الأحيان فقط تكسب القدر نفسه في الحالتين؛ لذا تُرسم بالرمادي |

إذا احتجت إلى نماذج أعمق (محاكاة future game، أو قدور متعددة اللاعبين، أو تعديلات استغلالية)، فالأدوات المدفوعة في [المقارنة](#compare) تقدّم أكثر. يبقى Pushfold جوابًا سريعًا وبسيطًا للحالة الشائعة.

<a id="changes"></a>
## ما الذي يغيّر النطاق

الطاولة نفسها كما في الموقف 1، ويد K♠ 9♠ في مقعد الـ cutoff، ولا يتغير إلا هيكل الجوائز:

| الجوائز | نطاق الدفع | K9s |
|---|---|---|
| الفائز يأخذ كل شيء (100) | 31% | SHOVE |
| 65/35 | 27% | SHOVE |
| نمط 18 لاعبًا 40/30/20/10 | 26% | SHOVE |
| 50/30/20 (الفقاعة) | 24% | SHOVE، بالكاد |

<img src="assets/gifs/icm-payout-structure-range.gif" width="92%" alt="هيكل جوائز ICM يغيّر نطاق push fold في Pushfold: الفائز يأخذ كل شيء ثم 65/35 ثم 50/30/20 تضيّق نطاق الـ cutoff من 31% إلى 24%">

الطاولة نفسها، ولا يتغير إلا ستاكك (والباقي كما هو، 50/30/20):

| ستاكك | 5.4 bb | 5.9 bb | 6.4 bb | 6.9 bb | 7.4 bb | 7.9 bb | 8.4 bb |
|---|---|---|---|---|---|---|---|
| نطاق الدفع | 24% | 26% | 28% | 31% | 34% | 37% | 40% |
| J♥ 10♦ | FOLD | FOLD | FOLD | SHOVE | SHOVE | SHOVE | SHOVE |

<a id="screens"></a>
## الجوائز والمواقف المحفوظة والإعدادات

- **الجوائز.** إعدادات جاهزة: الفائز يأخذ كل شيء، وsit & go بستة لاعبين 65/35، وsit & go بتسعة لاعبين 50/30/20، وsit & go بثمانية عشر لاعبًا 40/30/20/10، وبطولة تأهيلية (satellite) بمقاعد متساوية، وهيكلك الخاص بما يصل إلى 9 مراكز مدفوعة، يُكتب بالنسب المئوية أو بالمبالغ.
- **المواقف المحفوظة.** يحفظ Ctrl+S الموقف المعروض في ملف محلي. صفِّ حسب الجواب، أو افتح موقفًا من جديد، أو استخدم *Copy as text* (نسخ كنص) لمنشور في منتدى أو لمدربك.
- **الإعدادات.** الستاكات بالبلايند الكبير أو بالرقائق، ومن يدفع الـ ante، وأوراق بأربعة ألوان أو بلونين، وهيكل الجوائز الافتراضي، والتحقق من التحديثات مرة يوميًا أو أبدًا. لوحة *How it calculates* (كيف يحسب) تسمّي النموذج: ICM Malmuth-Harville، وتوازن push/fold، ومجارٍ واحد على الأكثر، ومن 2 إلى 9 لاعبين.

<a id="screenshots"></a>
## لقطات الشاشة

<table>
<tr>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-shove-range.png"><img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="حاسبة push fold بجواب SHOVE ونطاق الدفع في Pushfold"></a><br><b>الموقف</b> · SHOVE والنطاق</td>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-fold.png"><img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="حاسبة push fold بجواب FOLD ليد J10 من نوعين مختلفين في Pushfold"></a><br><b>Fold</b> · الموقف نفسه، ويد تنسحب</td>
<td width="33%"><a href="assets/screenshots/icm-calculator-call-or-fold-bubble.png"><img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="حاسبة ICM للمجاراة أو الانسحاب في فقاعة SNG مع نطاق المجاراة في Pushfold"></a><br><b>Call</b> · مواجهة all-in</td>
</tr>
<tr>
<td><a href="assets/screenshots/icm-payout-structure-presets.png"><img src="assets/screenshots/icm-payout-structure-presets.png" width="100%" alt="إعدادات جاهزة ومحرر لهيكل جوائز ICM في بطولات sit and go في Pushfold"></a><br><b>الجوائز</b> · الجاهزة وهيكلك الخاص</td>
<td><a href="assets/screenshots/saved-push-fold-spots.png"><img src="assets/screenshots/saved-push-fold-spots.png" width="100%" alt="قائمة مواقف push fold المحفوظة في Pushfold"></a><br><b>المحفوظة</b> · المواقف التي احتفظت بها</td>
<td><a href="assets/screenshots/pushfold-settings-icm-model.png"><img src="assets/screenshots/pushfold-settings-icm-model.png" width="100%" alt="إعدادات Pushfold مع نموذج ICM ‏Malmuth-Harville وتوازن push/fold"></a><br><b>الإعدادات</b> · الوحدات والأوراق والنموذج</td>
</tr>
</table>

<a id="download"></a>
## التنزيل والتثبيت

| النظام | الملف | ملاحظات |
|---|---|---|
| **Windows 10 / 11** (x64) | [Pushfold-Setup-1.0.0-x64.exe](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | برنامج تثبيت. نسخة محمولة: [Pushfold-1.0.0-portable-x64.zip](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) |
| **macOS 12+** (Apple Silicon وIntel) | [Pushfold-1.0.0-universal.dmg](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | افتح صورة القرص واسحب Pushfold إلى Applications |
| **Linux** (x64) | [Pushfold-1.0.0-x86_64.AppImage](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) · [pushfold_1.0.0_amd64.deb](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | اجعل ملف AppImage قابلًا للتنفيذ، أو ثبّت حزمة .deb |

**متطلبات النظام:** نظام 64 بت، و4 GB من الذاكرة RAM، ونحو 100 MB من مساحة القرص. لا حاجة إلى اتصال بالإنترنت بعد التنزيل. المجاميع الاختبارية (checksums) موجودة في `SHA256SUMS.txt` على [صفحة الإصدارات](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest).

<a id="quick-start"></a>
## البدء السريع

1. **اكتب الطاولة.** الستاكات بترتيب الدور، بدءًا من أول لاعب لم يتصرف بعد؛ وحدّد أيها أنت. اضبط البلايندز واختر هيكل الجوائز.
2. **اختر ورقتيك.** يظهر الجواب والنطاق فورًا.
3. **لدراسة المجاراة،** افتح *Call*، وحدّد اللاعب الذي دفع all-in، واقرأ CALL أو FOLD. اضغط Ctrl+S لحفظ الموقف.

<a id="compare"></a>
## Pushfold مقارنةً بحاسبات أخرى

هذه أدوات جيدة، وبعضها أعمق من Pushfold. يعكس الجدول أفضل ما نعرفه وقت الكتابة (أواخر 2026)؛ المنتجات تتغير، فراجع صفحاتها الرسمية. علامة ✅ تعني أننا متأكدون؛ و"—" تعني أننا غير متأكدين أو لا نعرف.

| | Pushfold | ICMIZER | HoldemResources Calculator | SnapShove |
|---|---|---|---|---|
| نطاقات push/fold مع ICM | ✅ | ✅ | ✅ | ✅ |
| تطبيق سطح مكتب لـ Windows | ✅ | — | ✅ | — |
| نسخ لـ macOS وLinux | ✅ | — | — | — |
| يعمل دون إنترنت | ✅ | — | — | — |
| مفتوح المصدر | ✅ | — | — | — |
| Future game / نماذج أعمق | لا | — | — | — |
| جواب بكلمة واحدة، شاشة بسيطة | ✅ | — | — | — |
| السعر | مجاني | مدفوع (مع استخدام مجاني محدود) | مدفوع | مدفوع |

إذا تجاوزت حاجتك نموذج push/fold بمجارٍ واحد، فتلك الأدوات هي خطوتك التالية.

<a id="use-cases"></a>
## لمن هو

**دراسة فقاعة SNG.** بقي أربعة لاعبين، وتُدفع جوائز لثلاثة، وعلى الطاولة ستاك قصير: الموقف الذي يخذلك فيه الحدس المبني على chip EV أكثر من أي موقف آخر. اكتبه وشاهد النطاق ينكمش.

**تمارين Spin & Go والـ hyper-turbo.** ستاكات قصيرة من اليد الأولى، وجوائز يأخذها الفائز كلها أو تتركز في القمة. يبيّن Pushfold كم يتسع النطاق حين لا توجد فقاعة.

**الطاولات النهائية في MTT ولعب الستاك القصير.** حتى تسعة لاعبين وتسعة مراكز مدفوعة؛ اكتب الجوائز الحقيقية كمبالغ.

**فقاعات البطولات التأهيلية (satellite).** يبيّن إعداد المقاعد المتساوية لماذا ينسحب صاحب الستاك الكبير بكل شيء تقريبًا حين يكفي خروج لاعب واحد إضافي ليحصل الجميع على مقعد.

**التحقق من جدول.** جداول Nash المطبوعة تفترض chip EV وموقفًا ثابتًا واحدًا. أما Pushfold فيجيب عن الستاكات التي كانت لديك فعلًا.

**المدربون ومجموعات الدراسة.** تحوّل *Copy as text* الموقف إلى كتلة قصيرة يمكنك لصقها في موضوع على منتدى أو في درس.

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><b>هل Pushfold مجاني؟</b></summary>

نعم. Pushfold مجاني ومفتوح المصدر برخصة MIT. لا توجد نسخة مدفوعة ولا حساب ولا إعلانات.
</details>

<details>
<summary><b>ما هي حاسبة push/fold؟</b></summary>

حاسبة push/fold تخبرك هل تدفع all-in أم تنسحب حين يكون ستاكك قصيرًا، وأي الأيدي تفعل ذلك. وهي تفترض أن كل لاعب لا يستطيع إلا الدفع أو الانسحاب، وهذا قريب من طريقة لعب اللاعبين الجيدين عند نحو 15 بلايند كبير فأقل. ويضيف Pushfold الـ ICM، فيعتمد الجواب على هيكل الجوائز إلى جانب الرقائق.
</details>

<details>
<summary><b>ما هو الـ ICM في البوكر؟</b></summary>

الـ ICM، أي نموذج الرقائق المستقل (Independent Chip Model)، يحوّل ستاكات البطولة إلى حصص من مجموع الجوائز. يستخدم Pushfold طريقة Malmuth-Harville: احتمال فوزك هو حصتك من الرقائق، وتُستنتج احتمالات المراكز الأدنى بإخراج الفائزين المحتملين واحدًا تلو الآخر. مع 5,000 / 3,000 / 2,000 رقاقة وجوائز $1,000 موزّعة 50/30/20، تساوي الستاكات $383.93 / $327.50 / $288.57.
</details>

<details>
<summary><b>هل النطاقات نطاقات توازن Nash؟</b></summary>

هي نطاقات توازن push/fold تحت الـ ICM مع تقريب المجاري الواحد، وُجدت بطريقة fictitious play على 169 فئة من الأيدي. الأيدي التي يمزجها التوازن تُعرض كـ fold. النطاقات المذكورة في هذا الملف مصدرها نموذج التصميم وهي توضيحية؛ وقد يختلف محرك الإصدار بيد أو يدين عند الحواف.
</details>

<details>
<summary><b>ماذا يعني "تقريب المجاري الواحد"؟</b></summary>

يعني أن Pushfold يفترض أنه حين يجاري لاعب واحد دفعك، ينسحب كل من بعده. حالات all-in بين ثلاثة لاعبين تحدث، لكنها نادرة مع الستاكات القصيرة، وتمثيلها في النموذج سيبطئ كل جواب مقابل تغيير صغير جدًا في النطاق.
</details>

<details>
<summary><b>لماذا يقول Pushfold انسحب بينما يقول جدول Nash ادفع؟</b></summary>

لأن معظم الجداول مبنية على chip EV: تفترض أن الرقائق مال. في الفقاعة، خسارة الرقائق تكلّف من حصة الجوائز أكثر مما يضيفه ربحها، لذلك يكون نطاق الـ ICM أضيق. في الموقف 1 أعلاه، يدفع الـ cutoff بنسبة 31% حين يأخذ الفائز كل شيء، وبنسبة 24% مع 50/30/20.
</details>

<details>
<summary><b>هل يمكنني استخدام Pushfold أثناء اللعب؟</b></summary>

لا. Pushfold أداة دراسة لما بعد اللعب. لا يقرأ أبدًا برنامج بوكر ولا يدًا جارية؛ أنت تكتب كل موقف بنفسك. تعدّ معظم غرف البوكر استخدام حاسبة أثناء اليد مساعدةً في الوقت الحقيقي (real-time assistance) وتمنعه، لذا أغلق Pushfold قبل أن تجلس إلى طاولة بأموال حقيقية. قواعد الغرف تختلف وتتغير؛ اقرأ قواعد غرفتك نفسها (وقت الكتابة، أواخر 2026).
</details>

<details>
<summary><b>هل يصلح لألعاب الكاش؟</b></summary>

جزئيًا. اضبط الجوائز على "الفائز يأخذ كل شيء" فيعطيك Pushfold نطاقات push/fold بحسب chip EV، وهو النموذج الصحيح لستاكات الكاش القصيرة جدًا. معظم قرارات الكاش ليست push/fold، وفيها يكون الأداة الخطأ.
</details>

<details>
<summary><b>كم لاعبًا ومركزًا مدفوعًا يدعم؟</b></summary>

من 2 إلى 9 لاعبين وحتى 9 مراكز مدفوعة، مع ستاكات بالبلايند الكبير أو بالرقائق، وante اختياري يدفعه البلايند الكبير أو الجميع.
</details>

<details>
<summary><b>أين تُخزَّن مواقفي المحفوظة؟</b></summary>

على حاسوبك، في ملف SQLite محلي واحد (`pushfold.db`). لا يُرفع شيء، ولا يوجد حساب ولا تتبّع. الطلب الوحيد عبر الشبكة هو التحقق من التحديثات، ويمكنك إيقافه.
</details>

<details>
<summary><b>بمَ يختلف Pushfold عن ICMIZER أو HoldemResources Calculator؟</b></summary>

Pushfold مجاني ومفتوح المصدر ويعمل دون إنترنت وبسيط عن قصد: موقف واحد، جواب واحد، نطاق واحد. الأدوات المدفوعة مثل ICMIZER وHoldemResources Calculator تقدّم نماذج أعمق، كمحاكاة future game؛ وإن احتجت إليها فاستخدمها.
</details>

<a id="roadmap"></a>
## خارطة الطريق

- [x] Shove / fold وcall / fold مع ICM ‏(Malmuth-Harville)
- [x] من 2 إلى 9 لاعبين، والـ ante، وإعدادات جوائز جاهزة وهيكلك الخاص
- [x] المواقف المحفوظة وCopy as text
- [ ] جوائز المكافآت (bounty / PKO)
- [ ] وضع اختبار مبني على مواقفك المحفوظة
- [ ] واجهة بالإسبانية والعربية والهندية والصينية المبسطة والتايلاندية
- [ ] حزم لـ winget وHomebrew وFlathub

<a id="built-with"></a>
## التقنيات المستخدمة

Tauri 2 مع نواة بلغة Rust للـ ICM ولحلّال التوازن، وSQLite للمواقف المحفوظة، وواجهة بلغة TypeScript. مصدر تصميم كل شاشة موجود في [`design/`](design/DESIGN.md).

<a id="contributing"></a>
## المساهمة

أكثر مساهمة مفيدة هي موقف يبدو فيه جواب Pushfold خاطئًا، مع المدخلات كاملة. ابدأ بـ [CONTRIBUTING.md](CONTRIBUTING.md). تُرسل البلاغات الأمنية عبر [SECURITY.md](SECURITY.md). التغييرات مدرجة في [CHANGELOG.md](CHANGELOG.md).

<a id="licence"></a>
## الرخصة وإخلاء المسؤولية

يصدر Pushfold بموجب [رخصة MIT](LICENSE).

Pushfold غير تابع لـ PokerStars أو GGPoker أو أي غرفة بوكر؛ والأسماء ملك لأصحابها. ذُكرت ICMIZER وHoldemResources Calculator وSnapShove للمقارنة فقط، وهي ملك لأصحابها.

Pushfold أداة مساعدة للدراسة، وليس ضمانًا للنتائج. الـ ICM ونطاقات التوازن نماذج لها حدود معلنة؛ والخصوم الحقيقيون لا يلعبون التوازن.

**العب بمسؤولية.** للبالغين فقط (18+). العب ضمن حدود تستطيع تحمّلها. المساعدة مجانية: [BeGambleAware](https://www.begambleaware.org)، و[GamCare](https://www.gamcare.org.uk)، و1-800-GAMBLER (الولايات المتحدة). البوكر عبر الإنترنت بأموال حقيقية مقيّد أو غير قانوني في بعض الدول؛ وPushfold للدراسة وللاستخدام حيث يكون ذلك قانونيًا.

<div align="center">

<sub>حاسبة push fold · حاسبة ICM · Nash push fold · فقاعة SNG · جدول الدفع (shove chart) · ICM لبطولات sit and go · استراتيجية الستاك القصير · أداة بوكر مجانية</sub>

</div>

</div>
