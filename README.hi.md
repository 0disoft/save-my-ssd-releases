# Save My SSD

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md)

Windows x64 · Linux x86-64 | [नवीनतम रिलीज़](https://github.com/0disoft/save-my-ssd-releases/releases/latest) · [स्रोत कोड](https://github.com/0disoft/save-my-ssd) · [GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

एक ब्राउज़र एक्सटेंशन जो वेबसाइट के स्टोरेज राइट अनुरोधों की जाँच करता है। Chrome पर यह कुछ समर्थित इनपुट फ़ील्ड के ड्राफ़्ट सेव अंतराल को भी नियंत्रित कर सकता है। Firefox जाँच (डायग्नोस्टिक्स) का समर्थन करता है। दिखाए गए आँकड़े वास्तविक SSD राइट मात्रा से भिन्न हो सकते हैं।

## स्थापना

Firefox और इस इंस्टॉलर द्वारा खोले गए Chrome for Testing को बंद करके सामान्य उपयोगकर्ता के रूप में चलाएँ। GitHub लॉगिन या डेवलपर टूल की आवश्यकता नहीं है। ब्राउज़र डाउनलोड के लिए इंटरनेट कनेक्शन और पर्याप्त डिस्क स्थान आवश्यक है।

**Windows** · [SaveMySSD-Setup.exe](https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe) चलाएँ या PowerShell में नीचे दिया गया कमांड चलाएँ। इंस्टॉलर EXE पर Windows कोड हस्ताक्षर नहीं है।

```powershell
$f=Join-Path $env:TEMP ("sms-"+[guid]::NewGuid()+".exe"); Invoke-WebRequest -UseBasicParsing https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe -OutFile $f -ErrorAction Stop; & $f
```

**Linux** · systemd यूज़र सेशन वाले x86-64 डेस्कटॉप के लिए। यह बुनियादी डेस्कटॉप लाइब्रेरी के साथ `tar` और `xz` का उपयोग करता है। Ubuntu पर छूटी हुई NSS, NSPR और ALSA लाइब्रेरी APT से उपयोगकर्ता फ़ोल्डर में डाउनलोड की जा सकती हैं।

```sh
f=$(mktemp) && curl -fL https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/save-my-ssd-linux-amd64 -o "$f" && chmod +x "$f" && "$f"
```

- **डिफ़ॉल्ट मोड**: Google Chrome for Testing के अलग प्रोफ़ाइल में डेवलपर मोड चालू करके एक्सटेंशन लोड करता है। सामान्य Chrome के लॉगिन और सेटिंग आयात नहीं होते। इसके बाद Windows डेस्कटॉप या Linux ऐप मेनू के **Save My SSD** शॉर्टकट का उपयोग करें।
- **सामान्य Chrome (`-regular`)**: पहले से इंस्टॉल सामान्य Google Chrome के `Default` प्रोफ़ाइल में इंस्टॉल करने के लिए पहली बार चलाते समय `-regular` जोड़ें। पहली बार डेवलपर मोड स्वयं चालू करके **अनपैक्ड लोड करें** से दिखाया गया पथ चुनना होगा।
- **Firefox**: Mozilla से हस्ताक्षरित XPI इंस्टॉल करता है। यदि इंस्टॉल Firefox का एक ही डिफ़ॉल्ट प्रोफ़ाइल मिले तो उसी का उपयोग होता है; अन्यथा अलग प्रोफ़ाइल बनाया जाता है और आवश्यकता होने पर Mozilla से Firefox डाउनलोड किया जाता है। Windows इंस्टॉलेशन के दौरान एडमिनिस्ट्रेटर की अनुमति लग सकती है।
- **अतिरिक्त विकल्प**: `-isolated` Firefox के लिए भी अलग प्रोफ़ाइल का उपयोग करता है, और `-no-open` इंस्टॉलेशन के बाद विंडो नहीं खोलता। साइट एक्सेस और स्वचालित समायोजन की अनुमति एक्सटेंशन पॉपअप से स्वयं दें।

## स्वचालित अपडेट

Windows Task Scheduler या Linux यूज़र टाइमर हर 30 मिनट में सार्वजनिक रिलीज़ जाँचता है। Chrome for Testing और Firefox बंद रहने पर एक्सटेंशन अपडेट करते हैं; सामान्य Chrome चलते समय अपडेट लागू करता है। यदि पुराने इंस्टॉलर का कोई कार्य मौजूद हो तो दोहराव रोकने के लिए उसे बंद कर दें।

| प्लेटफ़ॉर्म | इंस्टॉल की गई फ़ाइल |
|---|---|
| Windows | `%LOCALAPPDATA%\SaveMySSD\Public\save-my-ssd.exe` |
| Linux | `~/.local/share/save-my-ssd/save-my-ssd` |

उसी फ़ोल्डर की `updates.log` फ़ाइल में परिणाम देखें। तुरंत जाँच के लिए `-update` और अपडेट कार्य व शॉर्टकट हटाने के लिए `-stop` का उपयोग करें। ब्राउज़र और प्रोफ़ाइल हटाए नहीं जाते। अलग (आइसोलेटेड) इंस्टॉल के लिए `-isolated` भी साथ में दें।

## गोपनीयता और रिपॉज़िटरी दायरा

इंस्टॉलर और एक्सटेंशन GitHub से तथा आवश्यक ब्राउज़र Google और Mozilla से डाउनलोड होते हैं। सेटिंग और देखे गए आँकड़े इसी डिवाइस पर सहेजे जाते हैं। यह रिपॉज़िटरी केवल वितरण के लिए है और इसमें मूल सोर्स कोड या साइनिंग कुंजियाँ शामिल नहीं हैं।
