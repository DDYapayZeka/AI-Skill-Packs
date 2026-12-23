[Türkçe](README.md) · [English](README.en.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Bahasa Indonesia](README.id.md) · **हिन्दी** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

# AI Iceberg: स्क्रॉल करने पर घूमने वाली 3D साइट

[**पैक डाउनलोड करें (ZIP)**](https://github.com/DDYapayZeka/AI-Skill-Packs/raw/refs/heads/main/ai-iceberg/AI-Iceberg.zip)

[derinedaliyoruz.tech](https://derinedaliyoruz.tech) साइट बनाते समय इस्तेमाल की गई डिज़ाइन स्किल, नमूना प्रॉम्प्ट और चेकलिस्ट। इन्हें अपने विषय के अनुसार बदलें और इसी तरीके से साइट बनाएँ।

> ℹ️ पैक की टेक्स्ट फ़ाइलें तुर्की में हैं। इस्तेमाल से पहले आप Claude से प्रॉम्प्ट का अनुवाद करवा सकते हैं।

## पैक में क्या है?

| फ़ाइल | किस काम की है? |
| --- | --- |
| `frontend-design.zip` | Anthropic की मुफ़्त डिज़ाइन स्किल, Claude में अपलोड करने के लिए तैयार |
| `01-Ornek-Istekler.txt` | योजना से पब्लिश तक, क्रम से भेजने के लिए 10 प्रॉम्प्ट |
| `02-Dil-Destegi.txt` | वैकल्पिक प्रॉम्प्ट, जो साइट में भाषा चुनने की सुविधा जोड़ता है |
| `03-Kontrol-Listesi.txt` | क्रेडिट ख़र्च करने से पहले, हर वीडियो के बाद और पब्लिश से पहले क्या जाँचें |

## इंस्टॉलेशन

1. डाउनलोड की गई ZIP फ़ाइल खोलें। उसके अंदर की `frontend-design.zip` को न खोलें, वह Claude में वैसे ही अपलोड होगी।
2. Claude में **Settings > Capabilities** में जाकर कोड चलाने और फ़ाइल बनाने की सेटिंग चालू करें।
3. साइडबार में **Plugins** दिखे तो **Add > Upload plugin**, और **Customize** दिखे तो **Skills > + > Create skill > Upload a skill** पर जाएँ। फिर `frontend-design.zip` चुनें। मेनू बदल गए हों तो [Claude का सहायता पेज](https://support.claude.com/en/articles/12512180-use-skills-in-claude) देखें।
4. [Higgsfield MCP पेज](https://higgsfield.ai/mcp) के चरणों से Higgsfield को Claude से जोड़ें और नई चैट खोलें।
5. `01-Ornek-Istekler.txt` के प्रॉम्प्ट क्रम से भेजें।

Claude Code इस्तेमाल करते हैं तो `frontend-design.zip` के अंदर का फ़ोल्डर `~/.claude/skills/` में निकाल देना काफ़ी है। वीडियो को फ़्रेम में बाँटने के लिए [FFmpeg](https://ffmpeg.org/download.html) चाहिए, जो मुफ़्त है।

## जानने लायक बातें

- पहले तीन प्रॉम्प्ट और सुधार के दौर क्रेडिट ख़र्च नहीं करते। इमेज और वीडियो बनाने में क्रेडिट लगते हैं, इसलिए हर बार Claude से क़ीमत लिखवाएँ।
- हमारी साइट में सात इमेज, दो घुमाव और पाँच बैकग्राउंड लूप पर कुल लगभग 90 क्रेडिट लगे। क़ीमतें बदल सकती हैं।
- `frontend-design` स्किल [Anthropic की रिपॉज़िटरी](https://github.com/anthropics/skills/tree/main/skills/frontend-design) से बिना बदलाव ली गई है और Apache 2.0 लाइसेंस के तहत है। लाइसेंस का टेक्स्ट ZIP के अंदर है।

[Derine Dalıyoruz: Yapay Zeka](https://www.youtube.com/@derinedaliyoruzyapayzeka) · [सभी पैक](../README.hi.md)
