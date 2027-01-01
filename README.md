# حارة زيتون — GTA Homs

لعبة عالم مفتوح في سوريا، تطوير MEM.SYR.

## التحميل
- أحدث إصدار Godot: **v0.7.1** (أندرويد) منشور في هذا المستودع بأجزاء base64 في `chunks/apk/` (21 جزءًا) والأيقونة في `chunks/icon/`، لأن صلاحيات التطبيق ما تسمح بإنشاء Workflow/Release مباشرة.
- إعادة التجميع:
  `cat chunks/apk/*.b64 | base64 -d > GTA-Homs-v0.7.1.apk`
  `cat chunks/icon/*.b64 | base64 -d > hara-zaytoun-icon.png`
  `sha256sum -c SHA256SUMS.txt`
- ملف `publish-v071.yml.txt` هو Workflow جاهز: انسخه إلى `.github/workflows/publish-v071.yml` من واجهة GitHub وسيُنشئ Release v0.7.1 بالـAPK والأيقونة تلقائيًا.
- نسخة البي سي JavaScript v3: افتح `index.html` في المتصفح، أو ملف `GTA-Homs-PC.html` (ملف واحد 102,838 بايت).
- إذا فعّلت GitHub Pages من إعدادات المستودع (Settings → Pages → Branch: main)، تصير نسخة المتصفح على:
  https://mhmwdmtjrr-debug.github.io/GTA-Homs/

## v0.7.1
- الأسطول ست سيارات فقط بدون مفصلات: ددسن، كامري فضية، كامري بيضاء، هايلوكس، لاندكروزر، باص.
- الشرطة ملغية مؤقتًا.
- APK موقّع، 72,296,856 بايت (حوالي 69MB، يحتاج واي فاي)، versionCode 40.

## التحكم
- قيادة وقير عادي وأزرار رمادي أسود، كاميرا شخص ثالث تدور بالإصبع/الماوس، خريطة سوريا 3 مستويات وميني ماب يدور مع السيارة.

بيانات الخريطة: © OpenStreetMap contributors، مرخّصة ODbL.
