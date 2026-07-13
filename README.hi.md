<div align="center">

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest"><img src="assets/banner.svg" width="100%" alt="Pushfold push fold कैलकुलेटर: तीन पेड जगहों वाले बबल पर cutoff से 5.4 big blinds के साथ K9 suited, जवाब SHOVE"></a>

<h1>Pushfold — Windows, macOS और Linux के लिए फ़्री Push Fold कैलकुलेटर</h1>

Pushfold Windows, macOS और Linux के लिए एक फ़्री, ओपन-सोर्स push/fold और ICM कैलकुलेटर है, जो आपके हाथ, stacks और payout structure के हिसाब से बताता है कि shove करना है या fold।

स्पॉट टाइप करें। जवाब में एक ही शब्द मिलेगा, **SHOVE** या **FOLD**, और उसके पीछे की पूरी range 13×13 ग्रिड पर। यह एक **push fold कैलकुलेटर**, एक **ICM कैलकुलेटर** और **Nash push/fold** सॉल्वर है, **SNG बबल** और short stack वाले टूर्नामेंट खेल के लिए, बिना कोई ऐसा नंबर दिखाए जो आपने माँगा ही नहीं।

[![Pushfold का नया रिलीज़](https://img.shields.io/github/v/release/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=ff4438&label=release)](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest)
[![Pushfold के कुल डाउनलोड](https://img.shields.io/github/downloads/CyanMillerSaw/poker-pushfold/total?style=flat-square&labelColor=141517&color=222327&label=downloads)](https://github.com/CyanMillerSaw/poker-pushfold/releases)
[![GitHub पर Pushfold के stars](https://img.shields.io/github/stars/CyanMillerSaw/poker-pushfold?style=flat-square&labelColor=141517&color=222327)](https://github.com/CyanMillerSaw/poker-pushfold/stargazers)
[![MIT लाइसेंस](https://img.shields.io/badge/license-MIT-222327?style=flat-square&labelColor=141517)](LICENSE)
![Windows, macOS और Linux](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-222327?style=flat-square&labelColor=141517)
![ICM मॉडल: Malmuth-Harville](https://img.shields.io/badge/ICM-Malmuth--Harville-222327?style=flat-square&labelColor=141517)
![18+, स्टडी टूल](https://img.shields.io/badge/18%2B-study%20tool-222327?style=flat-square&labelColor=141517)
[![Pushfold कम्युनिटी चैट](https://img.shields.io/badge/chat-Discord-222327?style=flat-square&labelColor=141517)](https://github.com/DISCORD_INVITE)

<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Windows-ff4438?style=for-the-badge&labelColor=141517" width="178" alt="Windows के लिए Pushfold push fold कैलकुलेटर डाउनलोड करें"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-macOS-ff4438?style=for-the-badge&labelColor=141517" width="164" alt="macOS के लिए Pushfold push fold कैलकुलेटर डाउनलोड करें"></a>
<a href="https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip"><img src="https://img.shields.io/badge/Download-Linux-ff4438?style=for-the-badge&labelColor=141517" width="156" alt="Linux के लिए Pushfold push fold कैलकुलेटर डाउनलोड करें"></a>

[English](README.md) · [Español](README.es.md) · [العربية](README.ar.md) · **हिन्दी** · [简体中文](README.zh-CN.md) · [ไทย](README.th.md)

<img src="assets/gifs/shove-or-fold-calculator.gif" width="92%" alt="Pushfold में shove या fold कैलकुलेटर: 5.4 big blind stack के साथ cutoff से चार हाथ, जवाब SHOVE और FOLD के बीच बदलता है">

</div>

<a id="at-a-glance"></a>
## एक नज़र में

| | |
|---|---|
| **यह क्या है** | डेस्कटॉप push/fold और ICM कैलकुलेटर: आपका हाथ, stacks, blinds और payout डालिए; SHOVE / FOLD (या CALL / FOLD) और range पाइए |
| **कीमत और लाइसेंस** | फ़्री और ओपन सोर्स, MIT लाइसेंस। न विज्ञापन, न अकाउंट, न कोई पेड प्लान |
| **प्लेटफ़ॉर्म** | Windows 10 / 11 (x64), macOS 12+ (Apple Silicon और Intel), Linux x64 (AppImage, .deb) |
| **मॉडल** | प्राइज़ equity के लिए Independent Chip Model (Malmuth-Harville); ranges के लिए push/fold equilibrium |
| **मॉडल की सीमाएँ** | सिर्फ़ all-in या fold; ज़्यादा से ज़्यादा एक caller; एक बार में एक हाथ। विस्तार से: [मॉडल और उसकी सीमाएँ](#model) |
| **टेबल साइज़** | 2 से 9 खिलाड़ी, stacks big blinds या chips में, ante वैकल्पिक |
| **आपका डेटा** | सेव किए गए स्पॉट एक लोकल फ़ाइल में। न क्लाउड, न टेलीमेट्री, ऑफ़लाइन चलता है |
| **यह कभी क्या नहीं करता** | पोकर क्लाइंट पढ़ना, स्क्रीन देखना, चलता हुआ हाथ इम्पोर्ट करना या रियल-मनी हाथ के दौरान सलाह देना |

<a id="contents"></a>
## विषय-सूची

- [जवाब कैसे पढ़ें](#read)
- [तीन हल किए गए स्पॉट](#spots)
- [पाँच लाइनों में ICM](#icm)
- [मॉडल और उसकी सीमाएँ](#model)
- [range किससे बदलती है](#changes)
- [Payouts, सेव किए स्पॉट और settings](#screens)
- [स्क्रीनशॉट](#screenshots)
- [डाउनलोड और इंस्टॉल](#download)
- [जल्दी शुरुआत](#quick-start)
- [दूसरे कैलकुलेटरों के साथ Pushfold](#compare)
- [यह किसके लिए है](#use-cases)
- [अक्सर पूछे जाने वाले सवाल](#faq)
- [रोडमैप](#roadmap) · [किससे बना है](#built-with) · [योगदान](#contributing) · [लाइसेंस और अस्वीकरण](#licence)

<a id="read"></a>
## जवाब कैसे पढ़ें

विंडो के दो हिस्से हैं।

- **बाईं ओर: स्पॉट।** आपके दो पत्ते, action के क्रम में खिलाड़ी और उनके stacks, blinds और payout। सब कुछ आप ख़ुद टाइप करते या चुनते हैं।
- **दाईं ओर: जवाब।** एक ब्लॉक, लाल रंग में SHOVE या ग्रे में FOLD, साथ में एक वाक्य जो वजह बताता है। उसके नीचे 13×13 ग्रिड: लाल ख़ाने वे हाथ हैं जो इस स्पॉट में shove (या call) करते हैं, आपके हाथ पर सफ़ेद फ़्रेम है, और बड़ा नंबर बताता है कि कुल 1,326 starting hands में से कितना हिस्सा range में है।

Pairs तिरछी लाइन (diagonal) पर हैं, suited हाथ उसके ऊपर और offsuit हाथ नीचे। अगर आपके हाथ का ख़ाना लाल है, तो जवाब SHOVE है। मुख्य स्क्रीन का पूरा मैनुअल बस इतना ही है।

<a id="spots"></a>
## तीन हल किए गए स्पॉट

तीनों इस repo के स्क्रीनशॉट और GIF से, और [`design/model/`](design/model/spots.js) के डिज़ाइन मॉडल से लिए गए हैं। प्राइज़ equity को prize pool के हिस्से के रूप में दिखाया गया है।

> **नीचे दी गई ranges सिर्फ़ उदाहरण (illustrative) हैं।** ये mock-ups बनाने के लिए तैयार किए गए एक छोटे मॉडल से आई हैं (Monte Carlo equities, 169 hand classes पर fictitious play)। रिलीज़ होने वाला इंजन range के किनारे पर एक-दो हाथों से अलग हो सकता है। देखें [Verify before publishing](design/DESIGN.md#verify-before-publishing)।

### स्पॉट 1 — बबल पर cutoff से K♠ 9♠

<img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="Pushfold में push fold कैलकुलेटर का नतीजा: cutoff से 5.4 big blinds के साथ K9 suited, जवाब SHOVE और 24% की shoving range">

| इनपुट | |
|---|---|
| खिलाड़ी, क्रम से | CO **आप 5.4 bb** · BTN 8.5 bb · SB 5.3 bb · BB 3.4 bb |
| Blinds | 200/400, कोई ante नहीं |
| Payout | 50/30/20 (4 बचे, 3 को पैसा: बबल) |
| हाथ | K♠ 9♠ |

| आउटपुट | |
|---|---|
| जवाब | **SHOVE** |
| Shoving range | 24% हाथ (316 combos): 33+, A2s+, K9s+, Q9s+, J9s+, T9s, A7o+, A5o, A4o, KTo+, QJo |
| प्राइज़ equity, fold | prize pool का 26.60% |
| प्राइज़ equity, shove | prize pool का 26.68% |

K9s range के निचले किनारे पर है: shove करना fold करने से prize pool के एक प्रतिशत के दसवें हिस्से से भी कम ज़्यादा फ़ायदेमंद है। बहुत क़रीबी फ़ैसला, लेकिन SHOVE।

### स्पॉट 2 — वही टेबल, J♥ 10♦

<img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="Pushfold में SNG बबल पर cutoff से J10 offsuit के लिए push fold कैलकुलेटर का जवाब FOLD">

| इनपुट | |
|---|---|
| स्पॉट | स्पॉट 1 जैसा ही |
| हाथ | J♥ 10♦ |

| आउटपुट | |
|---|---|
| जवाब | **FOLD** |
| Shoving range | कोई बदलाव नहीं, 24%। JTo इससे बाहर है |
| Shove माइनस fold | prize pool का −0.05% |
| क्या बदलने से जवाब बदलेगा | cutoff में 6.9 bb हों (बाक़ी सब वैसा ही) तो range 31% हो जाती है और JTo SHOVE बन जाता है |

<img src="assets/gifs/push-fold-range-by-stack-size.gif" width="92%" alt="Pushfold में stack साइज़ के हिसाब से push fold range: cutoff stack 5.4 से 7.4 big blinds होता है, shoving range 24% से 34% हो जाती है और J10 offsuit FOLD से SHOVE बन जाता है">

### स्पॉट 3 — big blind में shove का सामना

<img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="Pushfold में बबल पर ICM कैलकुलेटर call या fold: big blind में AJ offsuit, small blind के shove के सामने, जवाब CALL और 10% की calling range">

| इनपुट | |
|---|---|
| खिलाड़ी, क्रम से | CO 3.0 bb fold · BTN 6.3 bb fold · SB 7.4 bb **all-in** · BB **आप 5.8 bb** |
| Blinds | 200/400, कोई ante नहीं |
| Payout | 50/30/20 |
| हाथ | A♦ J♣ |

| आउटपुट | |
|---|---|
| जवाब | **CALL** |
| Calling range | 10% हाथ (138 combos): 66+, A8s+, KTs+, ATo+ |
| प्राइज़ equity, fold | prize pool का 23.67% |
| प्राइज़ equity, call | prize pool का 24.36% |

टेबल पर अभी भी 3 bb का एक stack बैठा है, इसलिए यहाँ बाहर होना बहुत महँगा है: small blind कोई भी दो पत्ते shove कर रहा हो, तब भी big blind सिर्फ़ 10% हाथों से call करता है। इसी स्पॉट में **winner takes all** (विजेता सब ले जाता है) होने पर calling range 56% तक खुल जाती है। ICM इसी फ़र्क़ के लिए है।

<a id="icm"></a>
## पाँच लाइनों में ICM

1. Chips पैसा नहीं हैं। टूर्नामेंट में आपके stack की क़ीमत payout पर निर्भर करती है।
2. **Independent Chip Model** हर खिलाड़ी को हर पेड जगह पर ख़त्म करने की एक संभावना देता है, सिर्फ़ stacks के आधार पर।
3. **Malmuth-Harville:** पहले स्थान पर आने की आपकी संभावना chips में आपका हिस्सा है; दूसरे स्थान के लिए, विजेता को हटाइए और बचे हुए chips में अपना हिस्सा लीजिए, हर संभावित विजेता पर; और इसी तरह आगे।
4. आपकी प्राइज़ equity है *हर स्थान की संभावना × उस स्थान का इनाम* का जोड़।
5. Pushfold fold करने की प्राइज़ equity की तुलना shove (या call) करने की प्राइज़ equity से करता है और जो बड़ी हो वह दिखाता है।

**उदाहरण।** $1,000 का prize pool, 50/30/20 में बँटा, तीन खिलाड़ी जिनके पास 5,000 / 3,000 / 2,000 chips हैं। chip leader के पास 50% chips हैं, लेकिन प्राइज़ equity सिर्फ़ **$383.93**; बाक़ी दोनों के पास **$327.50** और **$288.57**। short stack के पास 20% chips हैं और 29% पैसा। इसीलिए short stack ऐसे हाथ fold कर सकता है जो chips गिनकर आसान shove लगते हैं।

<a id="model"></a>
## मॉडल और उसकी सीमाएँ

| Pushfold यह मानता है | आपके लिए इसका मतलब |
|---|---|
| हर खिलाड़ी सिर्फ़ all-in या fold कर सकता है | short stacks (लगभग 15 bb और कम) के लिए सही; raises और limps वाले deep खेल के लिए ग़लत |
| **Single-caller approximation:** एक खिलाड़ी के call करते ही पीछे वाले सब fold करते हैं | असल में बहुत क़रीब, क्योंकि all-in पर over-call कम होते हैं; तीन-तरफ़ा pots मॉडल नहीं किए जाते |
| विरोधी equilibrium ranges खेलते हैं | असली खिलाड़ी बहुत tight या बहुत loose call करते हैं। जवाब एक बेसलाइन है, किसी इंसान का read नहीं |
| एक बार में एक हाथ | अगले हाथ के blinds और positions मॉडल नहीं होते (कोई "future game" सिमुलेशन नहीं) |
| आमने-सामने आने वाले दो हाथों के बीच card removal | आपके पत्ते बदलते हैं कि caller के पास क्या हो सकता है; यह गिना जाता है |
| Mixed हाथ fold के रूप में दिखते हैं | जिस हाथ को equilibrium कभी-कभी ही खेलता है, वह दोनों तरह बराबर कमाता है; उसे ग्रे दिखाया जाता है |

अगर आपको गहरे मॉडल चाहिए (future-game सिमुलेशन, multi-way pots, exploitative बदलाव), तो [तुलना](#compare) में दिए पेड टूल ज़्यादा करते हैं। Pushfold आम मामलों के लिए एक तेज़, सीधा जवाब बना रहता है।

<a id="changes"></a>
## range किससे बदलती है

स्पॉट 1 वाली ही टेबल, cutoff में K♠ 9♠, सिर्फ़ payout बदलता है:

| Payout | Shoving range | K9s |
|---|---|---|
| Winner takes all (100) | 31% | SHOVE |
| 65/35 | 27% | SHOVE |
| 18 खिलाड़ियों वाला 40/30/20/10 | 26% | SHOVE |
| 50/30/20 (बबल) | 24% | SHOVE, बस मुश्किल से |

<img src="assets/gifs/icm-payout-structure-range.gif" width="92%" alt="Pushfold में ICM payout structure push fold range बदलता है: winner takes all, 65/35 और 50/30/20 cutoff की range को 31% से 24% तक tight कर देते हैं">

वही टेबल, सिर्फ़ आपका stack बदलता है (बाक़ी सब वैसा ही, 50/30/20):

| आपका stack | 5.4 bb | 5.9 bb | 6.4 bb | 6.9 bb | 7.4 bb | 7.9 bb | 8.4 bb |
|---|---|---|---|---|---|---|---|
| Shoving range | 24% | 26% | 28% | 31% | 34% | 37% | 40% |
| J♥ 10♦ | FOLD | FOLD | FOLD | SHOVE | SHOVE | SHOVE | SHOVE |

<a id="screens"></a>
## Payouts, सेव किए स्पॉट और settings

- **Payouts।** तैयार presets: winner takes all, 6-max sit & go 65/35, 9-max sit & go 50/30/20, 18 खिलाड़ियों वाला sit & go 40/30/20/10, बराबर सीटों वाला satellite, और आपका अपना structure, 9 पेड जगहों तक, प्रतिशत या रक़म में टाइप किया हुआ।
- **सेव किए स्पॉट।** Ctrl+S स्क्रीन पर दिख रहा स्पॉट एक लोकल फ़ाइल में सेव करता है। जवाब के हिसाब से फ़िल्टर करें, किसी स्पॉट को फिर खोलें, या फ़ोरम पोस्ट या कोच के लिए *Copy as text* इस्तेमाल करें।
- **Settings।** Stacks big blinds या chips में, ante कौन देता है, चार-रंग या दो-रंग वाला deck, शुरुआती payout, अपडेट चेक दिन में एक बार या कभी नहीं। *How it calculates* पैनल मॉडल का नाम बताता है: ICM Malmuth-Harville, push/fold equilibrium, ज़्यादा से ज़्यादा एक caller, 2 से 9 खिलाड़ी।

<a id="screenshots"></a>
## स्क्रीनशॉट

<table>
<tr>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-shove-range.png"><img src="assets/screenshots/push-fold-calculator-shove-range.png" width="100%" alt="Pushfold में SHOVE जवाब और shoving range के साथ push fold कैलकुलेटर"></a><br><b>स्पॉट</b> · SHOVE और range</td>
<td width="33%"><a href="assets/screenshots/push-fold-calculator-fold.png"><img src="assets/screenshots/push-fold-calculator-fold.png" width="100%" alt="Pushfold में J10 offsuit के लिए FOLD जवाब के साथ push fold कैलकुलेटर"></a><br><b>Fold</b> · वही स्पॉट, एक हाथ जो fold होता है</td>
<td width="33%"><a href="assets/screenshots/icm-calculator-call-or-fold-bubble.png"><img src="assets/screenshots/icm-calculator-call-or-fold-bubble.png" width="100%" alt="Pushfold में SNG बबल पर calling range के साथ ICM कैलकुलेटर call या fold"></a><br><b>Call</b> · shove का सामना</td>
</tr>
<tr>
<td><a href="assets/screenshots/icm-payout-structure-presets.png"><img src="assets/screenshots/icm-payout-structure-presets.png" width="100%" alt="Pushfold में sit and go टूर्नामेंट के लिए ICM payout structure presets और एडिटर"></a><br><b>Payouts</b> · presets और आपके अपने</td>
<td><a href="assets/screenshots/saved-push-fold-spots.png"><img src="assets/screenshots/saved-push-fold-spots.png" width="100%" alt="Pushfold में सेव किए गए push fold स्पॉट की सूची"></a><br><b>सेव किए</b> · आपके रखे हुए स्पॉट</td>
<td><a href="assets/screenshots/pushfold-settings-icm-model.png"><img src="assets/screenshots/pushfold-settings-icm-model.png" width="100%" alt="ICM मॉडल, Malmuth-Harville और push/fold equilibrium के साथ Pushfold settings"></a><br><b>Settings</b> · units, deck, मॉडल</td>
</tr>
</table>

<a id="download"></a>
## डाउनलोड और इंस्टॉल

| सिस्टम | फ़ाइल | नोट |
|---|---|---|
| **Windows 10 / 11** (x64) | [Pushfold-Setup-1.0.0-x64.exe](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | इंस्टॉलर। पोर्टेबल बिल्ड: [Pushfold-1.0.0-portable-x64.zip](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) |
| **macOS 12+** (Apple Silicon और Intel) | [Pushfold-1.0.0-universal.dmg](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | डिस्क इमेज खोलें और Pushfold को Applications में खींचें |
| **Linux** (x64) | [Pushfold-1.0.0-x86_64.AppImage](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) · [pushfold_1.0.0_amd64.deb](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest/download/poker-pushfold.zip) | AppImage को executable बनाएँ, या .deb इंस्टॉल करें |

**सिस्टम ज़रूरतें:** 64-bit सिस्टम, 4 GB RAM और लगभग 100 MB डिस्क स्पेस। डाउनलोड के बाद इंटरनेट की ज़रूरत नहीं। Checksums [releases पेज](https://github.com/CyanMillerSaw/poker-pushfold/releases/latest) पर `SHA256SUMS.txt` में हैं।

<a id="quick-start"></a>
## जल्दी शुरुआत

1. **टेबल टाइप करें।** Action के क्रम में stacks, उस पहले खिलाड़ी से शुरू करके जिसे अभी act करना है; बताइए कि आप कौन हैं। Blinds सेट करें और payout चुनें।
2. **अपने दो पत्ते चुनें।** जवाब और range तुरंत दिखते हैं।
3. **Call स्टडी करने के लिए,** *Call* खोलें, all-in जाने वाले खिलाड़ी को मार्क करें, और CALL या FOLD पढ़ें। स्पॉट रखने के लिए Ctrl+S दबाएँ।

<a id="compare"></a>
## दूसरे कैलकुलेटरों के साथ Pushfold

ये अच्छे टूल हैं, और इनमें से कई Pushfold से ज़्यादा गहरे हैं। यह टेबल लिखते समय (2026 के आख़िर में) हमारी सबसे अच्छी समझ है; प्रोडक्ट बदलते रहते हैं, इसलिए उनके अपने पेज देखें। ✅ का मतलब है हमें पक्का पता है; "—" का मतलब है पक्का नहीं या पता नहीं।

| | Pushfold | ICMIZER | HoldemResources Calculator | SnapShove |
|---|---|---|---|---|
| ICM के साथ push/fold ranges | ✅ | ✅ | ✅ | ✅ |
| Windows के लिए डेस्कटॉप ऐप | ✅ | — | ✅ | — |
| macOS और Linux बिल्ड | ✅ | — | — | — |
| ऑफ़लाइन चलता है | ✅ | — | — | — |
| ओपन सोर्स | ✅ | — | — | — |
| Future-game / गहरे मॉडल | नहीं | — | — | — |
| एक शब्द का जवाब, सादी स्क्रीन | ✅ | — | — | — |
| कीमत | फ़्री | पेड (कुछ फ़्री इस्तेमाल) | पेड | पेड |

अगर single-caller push/fold मॉडल आपके लिए छोटा पड़ने लगे, तो अगला क़दम यही टूल हैं।

<a id="use-cases"></a>
## यह किसके लिए है

**SNG बबल की स्टडी।** चार बचे, तीन को पैसा, टेबल पर एक short stack: वही स्पॉट जहाँ chip-EV वाली समझ सबसे ज़्यादा धोखा देती है। इसे टाइप करें और range को सिकुड़ते देखें।

**Spin & Go और hyper-turbo का होमवर्क।** पहले हाथ से short stacks, winner-takes-all या ऊपर की ओर भारी payouts। Pushfold दिखाता है कि बबल न हो तो range कितनी खुल जाती है।

**MTT फ़ाइनल टेबल और short-stack खेल।** नौ खिलाड़ी और नौ पेड जगहों तक; असली payout रक़म के रूप में टाइप करें।

**Satellite बबल।** बराबर-सीटों वाला preset दिखाता है कि जब एक और खिलाड़ी के बाहर होते ही सबको सीट मिल जाएगी, तब बड़ा stack लगभग सब कुछ fold क्यों करता है।

**चार्ट जाँचना।** छपे हुए Nash चार्ट chip EV और एक तय स्थिति मानकर चलते हैं। Pushfold उन stacks के लिए जवाब देता है जो असल में आपके पास थे।

**कोच और स्टडी ग्रुप।** *Copy as text* किसी स्पॉट को एक छोटे ब्लॉक में बदल देता है, जिसे आप फ़ोरम थ्रेड या लेसन में पेस्ट कर सकते हैं।

<a id="faq"></a>
## अक्सर पूछे जाने वाले सवाल

<details>
<summary><b>क्या Pushfold फ़्री है?</b></summary>

हाँ। Pushfold MIT लाइसेंस के तहत फ़्री और ओपन सोर्स है। न कोई पेड प्लान है, न अकाउंट, न विज्ञापन।
</details>

<details>
<summary><b>push/fold कैलकुलेटर क्या होता है?</b></summary>

push/fold कैलकुलेटर बताता है कि short stack के साथ all-in जाना है या fold करना है, और कौन-से हाथ ऐसा करते हैं। यह मानता है कि हर खिलाड़ी सिर्फ़ shove या fold कर सकता है, जो लगभग 15 big blinds और कम पर अच्छे खिलाड़ियों के खेलने के तरीक़े के क़रीब है। Pushfold इसमें ICM जोड़ता है, इसलिए जवाब chips के साथ-साथ payout पर भी निर्भर करता है।
</details>

<details>
<summary><b>पोकर में ICM क्या है?</b></summary>

ICM, यानी Independent Chip Model, टूर्नामेंट के stacks को prize pool के हिस्सों में बदलता है। Pushfold Malmuth-Harville तरीक़ा इस्तेमाल करता है: जीतने की आपकी संभावना chips में आपका हिस्सा है, और नीचे के स्थानों की संभावनाएँ संभावित विजेताओं को एक-एक करके हटाकर निकलती हैं। 5,000 / 3,000 / 2,000 chips और 50/30/20 में बँटे $1,000 के साथ stacks की क़ीमत $383.93 / $327.50 / $288.57 है।
</details>

<details>
<summary><b>क्या ये ranges Nash equilibrium ranges हैं?</b></summary>

ये ICM के तहत single-caller approximation वाली push/fold equilibrium ranges हैं, जो 169 hand classes पर fictitious play से निकाली गई हैं। जिन हाथों को equilibrium mix करता है, वे fold के रूप में दिखते हैं। इस README में छपी ranges डिज़ाइन मॉडल से आई हैं और सिर्फ़ उदाहरण हैं; रिलीज़ इंजन किनारों पर एक-दो हाथों से अलग हो सकता है।
</details>

<details>
<summary><b>"single-caller approximation" का क्या मतलब है?</b></summary>

इसका मतलब है कि Pushfold मानता है कि एक खिलाड़ी के आपका shove call करते ही पीछे वाले सब fold करेंगे। तीन खिलाड़ियों वाले all-in होते हैं, लेकिन short stacks पर कम होते हैं, और उन्हें मॉडल करने से range में बहुत छोटे बदलाव के लिए हर जवाब धीमा हो जाएगा।
</details>

<details>
<summary><b>Nash चार्ट shove कहता है, तो Pushfold fold क्यों कहता है?</b></summary>

क्योंकि ज़्यादातर चार्ट chip-EV पर आधारित होते हैं: वे मानते हैं कि chips ही पैसा हैं। बबल पर chips हारने से जितनी प्राइज़ equity जाती है, उतनी जीतने से नहीं आती, इसलिए ICM range ज़्यादा tight होती है। ऊपर स्पॉट 1 में cutoff winner takes all पर 31% और 50/30/20 पर 24% shove करता है।
</details>

<details>
<summary><b>क्या मैं खेलते समय Pushfold इस्तेमाल कर सकता हूँ?</b></summary>

नहीं। Pushfold खेल के बाद की स्टडी के लिए टूल है। यह कभी पोकर क्लाइंट या चलता हुआ हाथ नहीं पढ़ता; हर स्पॉट आप ख़ुद टाइप करते हैं। ज़्यादातर पोकर रूम हाथ के दौरान कैलकुलेटर के इस्तेमाल को real-time assistance मानते हैं और इसकी मनाही करते हैं, इसलिए रियल-मनी टेबल पर बैठने से पहले Pushfold बंद कर दें। रूम के नियम अलग-अलग होते हैं और बदलते रहते हैं; अपने रूम के नियम ख़ुद पढ़ें (लिखते समय, 2026 के आख़िर में)।
</details>

<details>
<summary><b>क्या यह cash games के लिए काम करता है?</b></summary>

कुछ हद तक। Payout को winner takes all पर सेट करें, तो Pushfold chip-EV push/fold ranges देता है, जो बहुत छोटे cash-game stacks के लिए सही मॉडल है। ज़्यादातर cash-game फ़ैसले push/fold नहीं होते, उनके लिए यह सही टूल नहीं है।
</details>

<details>
<summary><b>यह कितने खिलाड़ी और पेड जगहें संभालता है?</b></summary>

2 से 9 खिलाड़ी और 9 पेड जगहों तक, stacks big blinds या chips में, और वैकल्पिक ante जो big blind देता है या सब देते हैं।
</details>

<details>
<summary><b>मेरे सेव किए स्पॉट कहाँ रखे जाते हैं?</b></summary>

आपके कंप्यूटर पर, एक लोकल SQLite फ़ाइल (`pushfold.db`) में। कुछ भी अपलोड नहीं होता, न अकाउंट है, न टेलीमेट्री। अकेली नेटवर्क रिक्वेस्ट अपडेट चेक है, जिसे आप बंद कर सकते हैं।
</details>

<details>
<summary><b>Pushfold, ICMIZER या HoldemResources Calculator से कैसे अलग है?</b></summary>

Pushfold फ़्री, ओपन सोर्स, ऑफ़लाइन और जान-बूझकर सादा है: एक स्पॉट, एक जवाब, एक range। ICMIZER और HoldemResources Calculator जैसे पेड टूल गहरे मॉडल देते हैं, जैसे future-game सिमुलेशन; अगर आपको वे चाहिए, तो उन्हें इस्तेमाल करें।
</details>

<a id="roadmap"></a>
## रोडमैप

- [x] ICM (Malmuth-Harville) के साथ shove / fold और call / fold
- [x] 2 से 9 खिलाड़ी, antes, payout presets और आपका अपना payout
- [x] सेव किए स्पॉट और Copy as text
- [ ] Bounty (PKO) payouts
- [ ] आपके सेव किए स्पॉट से बना क्विज़ मोड
- [ ] स्पैनिश, अरबी, हिन्दी, सरल चीनी और थाई में इंटरफ़ेस
- [ ] winget, Homebrew और Flathub के पैकेज

<a id="built-with"></a>
## किससे बना है

Tauri 2, ICM और equilibrium सॉल्वर के लिए Rust कोर, सेव किए स्पॉट के लिए SQLite और TypeScript इंटरफ़ेस। हर स्क्रीन का डिज़ाइन सोर्स [`design/`](design/DESIGN.md) में है।

<a id="contributing"></a>
## योगदान

सबसे काम का योगदान है ऐसा स्पॉट जहाँ Pushfold का जवाब ग़लत लगे, पूरे इनपुट के साथ। [CONTRIBUTING.md](CONTRIBUTING.md) से शुरू करें। सिक्योरिटी रिपोर्ट [SECURITY.md](SECURITY.md) के ज़रिए भेजें। बदलाव [CHANGELOG.md](CHANGELOG.md) में दर्ज हैं।

<a id="licence"></a>
## लाइसेंस और अस्वीकरण

Pushfold [MIT लाइसेंस](LICENSE) के तहत जारी किया गया है।

Pushfold का PokerStars, GGPoker या किसी भी पोकर रूम से कोई संबंध नहीं है; नाम उनके मालिकों के हैं। ICMIZER, HoldemResources Calculator और SnapShove का नाम सिर्फ़ तुलना के लिए लिया गया है और वे अपने मालिकों के हैं।

Pushfold स्टडी में मदद का टूल है, नतीजों की गारंटी नहीं। ICM और equilibrium ranges ऐसे मॉडल हैं जिनकी सीमाएँ बताई गई हैं; असली विरोधी equilibrium नहीं खेलते।

**ज़िम्मेदारी से खेलें।** सिर्फ़ वयस्कों (18+) के लिए। उतनी ही सीमा में खेलें जितना आप झेल सकें। मदद मुफ़्त है: [BeGambleAware](https://www.begambleaware.org), [GamCare](https://www.gamcare.org.uk), 1-800-GAMBLER (US)। रियल मनी वाला ऑनलाइन पोकर कुछ देशों में प्रतिबंधित या ग़ैरक़ानूनी है; Pushfold स्टडी के लिए है और वहीं इस्तेमाल के लिए जहाँ यह क़ानूनी हो।

<div align="center">

<sub>push fold कैलकुलेटर · ICM कैलकुलेटर · Nash push fold · SNG बबल · shove चार्ट · sit and go ICM · short stack रणनीति · फ़्री पोकर टूल</sub>

</div>
