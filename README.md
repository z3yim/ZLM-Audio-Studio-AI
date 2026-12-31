<div align="center">

<img src="docs/assets/app-icon.png" width="112" alt="ZLM Audio Studio AI icon">

# ZLM Audio Studio AI

**A multi-track audio studio for Windows with local AI stem separation and real-time effects.**

<p dir="rtl" lang="ar"><b>استوديو صوتي متعدد المسارات لنظام Windows، مع فصل مصادر الصوت بالذكاء الاصطناعي على جهازك ومؤثرات لحظية.</b></p>

[![Version](https://img.shields.io/github/v/release/z3yim/ZLM-Audio-Studio-AI?style=flat-square&label=version&color=0E7C86)](https://github.com/z3yim/ZLM-Audio-Studio-AI/releases/latest)
[![License](https://img.shields.io/badge/license-%C2%A9_ZLM_Software-555555?style=flat-square)](#license)
[![Windows](https://img.shields.io/badge/Windows-10_%7C_11_x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#requirements)
[![Updates](https://img.shields.io/badge/updates-signed_%2B_SHA--256-2EA44F?style=flat-square)](#security)

[![Download for Windows](https://img.shields.io/badge/%E2%AC%87_Download_for_Windows-0.8.0-0A5C63?style=for-the-badge&logo=windows&logoColor=white&labelColor=0E7C86)](https://github.com/z3yim/ZLM-Audio-Studio-AI/releases/download/v0.8.0/ZLM_Audio_Studio_AI_Setup_v0.8.0.exe)

[English](#english) · [العربية](#arabic) · [Security](#security)

</div>

![ZLM Audio Studio AI 0.7.2 in English with the dark Aurora Glass theme: four demo tracks on the timeline and the selected clip's panel](docs/screenshots/studio-en-dark.png)

<sub>ZLM Audio Studio AI 0.7.2, Aurora Glass dark theme, with four synthetic demo tracks.</sub>

---

<a id="english"></a>

## English

### Overview
ZLM Audio Studio AI is a local, non-destructive audio editor. Import audio or video, separate vocals and
instruments with AI models that run on your own PC, mix with real-time effects and export with 11 profiles.
Nothing is uploaded to any server.

![ZLM Audio Studio AI 0.7.2 in English with the light Aurora Glass theme](docs/screenshots/studio-en-light.png)

<sub>The light theme in 0.7.2, with the same synthetic demo tracks.</sub>

### Features

| Feature | What it does |
|---|---|
| **Multi-track editing** | Split, trim, move between tracks, ripple delete, duplicate, snap, 30-step undo. Select many clips with the mouse and move, copy, group or split them together. |
| **AI stem separation** | BS-RoFormer (vocals and instrumental, the default), Stem Fission by Meta (vocals and instrumental), Demucs FT (4 stems) and Demucs (6 stems), locally on the graphics card or the CPU. When a separation finishes, the stems go straight to new tracks on the timeline. |
| **AI clean-up** | Vocal de-reverb, vocal denoise, lead / backing vocal split, crowd removal. |
| **Real-time mixing** | Per clip: gain, pan, bass, treble, 10-band EQ, compressor, fades. Master gain and peak limiter. Changes are heard while playing. |
| **Advanced FX** | 3-band parametric EQ, noise gate, rhythmic gate, stutter, delay, room reverb, spectrum analyser. |
| **Export** | WAV 16/24/32-float, FLAC, MP3, AAC, ALAC, AIFF, OGG and Opus, 44.1–192 kHz: the full mix, a clip, a track or every clip. |
| **Projects and recovery** | `.zlmaudio` projects that relink moved files, auto-save every 15 seconds and session recovery. Media on another computer is opened only after you agree. Temporary stems that no saved project uses are cleaned up automatically. |
| **Interface** | Aurora Glass design in dark and light, Arabic (right to left) and English, menus with icon, name and shortcut columns, Windows display scaling. |
| **Safe updates** | Signed in-app updates with automatic rollback if a new version fails to start. |

### ⬇️ Install (new users)
1. Download **ZLM_Audio_Studio_AI_Setup_v0.8.0.exe** with the button above.
2. Run it. The setup downloads the components the studio needs (audio engine and libraries), so keep the
   internet connected. AI models are downloaded the first time you use each one.
3. The setup is not code-signed yet, so Windows SmartScreen or your antivirus may ask before it runs. Check
   its SHA-256 (see [Security](#security)) rather than turning your protection off.

### 🔄 Update (existing users)
- In the app: **Help › Check for updates**, then accept the new version.
- Your projects, settings, AI models and libraries are kept, and the previous version stays as a backup for
  automatic rollback. No reinstall is needed, except once if you chose your own installation folder: then run the
  new setup, which moves the app to a protected folder after you agree.

<a id="requirements"></a>

### 📋 Requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit |
| **AI separation** | NVIDIA GPU with CUDA recommended; the CPU works, more slowly. Stem Fission uses a DirectX 12 card (tested on an RTX 4070 Ti) or the CPU with about 4.5 GB of free memory |
| **Disk** | several GB for the audio engine, libraries and AI models; Stem Fission is a separate 1.77 GB download the app asks about first |
| **Network** | needed for installation, model downloads and update checks; editing works offline |

### Privacy
- All audio processing, AI included, runs on your PC; no audio is uploaded.
- No account and no telemetry.
- The network is used only for installation, the model downloads you start and update checks.
- Full text: [Privacy Policy](https://z3yim.github.io/zlm-audio-studio-ai/privacy-policy.html#en), the same as inside the app.

<a id="license"></a>

### ⚖️ License and credits
- **ZLM Audio Studio AI:** © 2026 ZLM Software. All rights reserved.
- **Third-party components:** stem separation uses [python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator)
  and models from the Ultimate Vocal Remover community, under their own licences. The Stem Fission engine uses
  [Stem Fission v1-Small](https://huggingface.co/facebook/stem-fission) by Meta (MIT), ONNX Runtime (MIT) and Microsoft DirectML. FFmpeg, Python, PySide6 and
  PyTorch are used under their own licences.

---

<div dir="rtl" lang="ar">

<a id="arabic"></a>

## العربية

### نظرة عامة
برنامج ZLM Audio Studio AI محرر صوتي يعمل على جهازك دون أن يغيّر ملفاتك الأصلية. تستورد الصوت أو الفيديو، وتفصل الغناء
عن الآلات بنماذج ذكاء اصطناعي تعمل محليًا، وتمزج بمؤثرات لحظية، ثم تصدّر بأحد عشر ملف تعريف. لا يُرفع أي صوت إلى أي خادم.

| الثيم الداكن | الثيم الفاتح |
|---|---|
| ![واجهة ZLM Audio Studio AI 0.7.2 العربية بتصميم Aurora Glass الداكن](docs/screenshots/studio-ar-dark.png) | ![واجهة ZLM Audio Studio AI 0.7.2 العربية بتصميم Aurora Glass الفاتح](docs/screenshots/studio-ar-light.png) |

<sub>الواجهة العربية في الإصدار 0.7.2 بتصميم Aurora Glass، مع أربعة مسارات تجريبية مولّدة.</sub>

### المميزات

| الميزة | ما تقدمه |
|---|---|
| **تحرير متعدد المسارات** | تقسيم وقص ونقل بين المسارات وحذف مع إغلاق الفراغ وتكرار ومحاذاة وتراجع حتى 30 خطوة. تحديد عدة مقاطع بالماوس ونقلها أو نسخها أو تجميعها أو تقسيمها معًا. |
| **فصل المصادر بالذكاء الاصطناعي** | نماذج BS-RoFormer (الغناء والموسيقى، وهو الافتراضي) وStem Fission من Meta (الغناء والموسيقى) وDemucs FT بأربعة مسارات وDemucs بستة مسارات، على كرت الشاشة أو على المعالج. وعند انتهاء الفصل تنتقل المسارات مباشرة إلى مسارات جديدة على الخط الزمني. |
| **تنظيف الصوت** | إزالة صدى الغناء وتقليل ضوضائه، وفصل الغناء الرئيسي عن المساند، وفصل صوت الجمهور. |
| **مكساج لحظي** | لكل مقطع: مستوى الصوت والتوزيع والجهير والحدة ومعادل بعشرة نطاقات وكومبريسور وتلاشٍ. ومستوى رئيسي ومحدِّد للذروة. التعديلات تُسمع أثناء التشغيل. |
| **مؤثرات متقدمة** | معادل بارامتري بثلاثة نطاقات وبوابة ضوضاء وبوابة إيقاعية وتقطيع وصدى وتردد غرفة ومحلل طيف. |
| **التصدير** | أحد عشر ملف تعريف بين WAV وFLAC وMP3 وAAC وALAC وAIFF وOGG وOpus، من 44.1 حتى 192 كيلوهرتز: المكساج كاملًا أو مقطع أو مسار أو كل مقطع منفردًا. |
| **المشاريع والاستعادة** | ملفات مشاريع `.zlmaudio` تعيد ربط الملفات المنقولة، وحفظ تلقائي كل 15 ثانية، واستعادة الجلسة. ولا تُفتح ملفات على جهاز آخر إلا بعد موافقتك، وتُنظَّف تلقائيًا المسارات المؤقتة التي لا يستخدمها أي مشروع محفوظ. |
| **الواجهة** | تصميم Aurora Glass بالثيمين الداكن والفاتح، عربية من اليمين إلى اليسار وإنجليزية، وقوائم بأعمدة للأيقونة والاسم والاختصار، وتدعم تكبير شاشة Windows. |
| **تحديثات آمنة** | تحديثات موقّعة من داخل التطبيق، مع رجوع تلقائي إذا لم يعمل الإصدار الجديد. |

### ⬇️ التثبيت للمستخدم الجديد
1. نزّل الملف **ZLM_Audio_Studio_AI_Setup_v0.8.0.exe** من زر التنزيل أعلاه.
2. شغّله. ينزّل المثبت المكونات التي يحتاجها الاستوديو من محرك صوت ومكتبات، فأبقِ الإنترنت متصلًا. أما نماذج الذكاء الاصطناعي فتُنزَّل عند أول استخدام لكل نموذج.
3. المثبت غير موقّع رقميًا حتى الآن، لذلك قد يطلب SmartScreen أو برنامج الحماية تأكيدًا قبل تشغيله. طابق بصمته في [قسم الأمان](#security) بدل تعطيل الحماية.

### 🔄 التحديث للمستخدم الحالي
- من داخل التطبيق: **Help ‹ Check for updates** ثم وافق على الإصدار الجديد.
- تبقى مشاريعك وإعداداتك ونماذج الذكاء الاصطناعي والمكتبات كما هي، ويبقى الإصدار السابق نسخةً احتياطية للرجوع التلقائي. لا حاجة لإعادة التثبيت، إلا مرة واحدة إذا كنت قد اخترت مجلد التثبيت بنفسك: شغّل المثبت الجديد، فينقل التطبيق إلى مجلد محمي بعد موافقتك.

### 📋 المتطلبات

| | |
|---|---|
| **النظام** | ويندوز 10 أو 11 بنظام 64 بت |
| **فصل المصادر** | يُفضَّل كرت NVIDIA يدعم CUDA، ويعمل على المعالج بسرعة أقل. ويستعمل Stem Fission كرتًا يدعم DirectX 12 (جُرّب على RTX 4070 Ti) أو المعالج مع نحو 4.5 غيغابايت من الذاكرة الفارغة |
| **المساحة** | عدة غيغابايت لمحرك الصوت والمكتبات والنماذج، وStem Fission تنزيل منفصل بحجم 1.77 غيغابايت يسألك التطبيق عنه أولًا |
| **الإنترنت** | للتثبيت وتنزيل النماذج والتحقق من التحديثات، والتحرير يعمل دون اتصال |

### الخصوصية
- كل معالجة الصوت، ومنها الذكاء الاصطناعي، تتم على جهازك، ولا يُرفع أي صوت.
- لا حساب ولا قياس استخدام.
- يُستخدم الإنترنت فقط للتثبيت وتنزيل النماذج التي تطلبها والتحقق من التحديثات.
- النص الكامل: [سياسة الخصوصية](https://z3yim.github.io/zlm-audio-studio-ai/privacy-policy.html#ar)، وهو نفسه داخل التطبيق.

### ⚖️ الترخيص والحقوق
- **برنامج ZLM Audio Studio AI:** جميع الحقوق محفوظة لـ ZLM Software ‏© 2026.
- **المكونات الخارجية:** يعتمد فصل المصادر على مكتبة python-audio-separator ونماذج مجتمع Ultimate Vocal Remover، ولكلٍّ منها ترخيصه. ويستعمل محرك Stem Fission نموذج Stem Fission v1-Small من Meta ‏(MIT) وONNX Runtime ‏(MIT) وMicrosoft DirectML. وتُستخدم FFmpeg وPython وPySide6 وPyTorch وفق تراخيصها.

</div>

---

<a id="security"></a>

## 🛡️ Security and verification

- **Signed updates:** every update file has a `.zlmsig` publisher signature (ECDSA P-256, key `zlm-update-2026-01`).
  The in-app updater installs an update only if the signature and the SHA-256 match.
- **AI models** are checked against their known SHA-256 when downloaded, before they replace any file.
- **Check a download yourself:** compare the result with the `.sha256` file attached to the release.
  ```powershell
  Get-FileHash .\ZLM_Audio_Studio_AI_Setup_v0.8.0.exe -Algorithm SHA256
  ```
- **Report a vulnerability privately:** see the [security policy](https://github.com/z3yim/.github/blob/main/SECURITY.md).

<div dir="rtl" lang="ar">

- **تحديثات موقّعة:** لكل ملف تحديث توقيع ناشر `.zlmsig`، ولا يثبّت المحدِّث أي تحديث إلا إذا طابق التوقيع وبصمة SHA-256.
- **نماذج الذكاء الاصطناعي** تُفحص ببصمتها المعروفة عند تنزيلها، قبل أن تحلّ محل أي ملف.
- **للتحقق بنفسك:** شغّل الأمر أعلاه في PowerShell، وطابق النتيجة مع ملف `.sha256` المرفق بالإصدار.
- **للإبلاغ عن ثغرة بشكل خاص:** راجع [سياسة الأمان](https://github.com/z3yim/.github/blob/main/SECURITY.md).

</div>
