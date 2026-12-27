PowerCell Mobile Jhelum — Android Studio Project

اس فولڈر میں Android ایپ کا سورس کوڈ ہے، تیار شدہ APK یا Play Store پر شائع شدہ ایپ نہیں۔

ایپ کی سہولیات:
- موبائل برانڈز/کیٹیگریز کی فہرست
- آن لائن آرڈر فارم جو WhatsApp پر پیغام تیار کرتا ہے
- اقساط کی ابتدائی درخواست اور ماہانہ قسط کا اندازہ
- WhatsApp رابطہ

WhatsApp نمبر: 0335 1918395
نوٹ: مصنوعات کی اصل تصاویر، ماڈل، قیمتیں، دستیابی اور دکان کی قسطوں کی شرائط ابھی نمونہ/خالی ہیں۔ انہیں مالک کی تصدیق کے بعد اپڈیٹ کریں۔
ایپ کسی قسط کی منظوری، قرض یا ادائیگی خودکار طور پر نہیں دیتی؛ درخواست WhatsApp پر بھیجی جاتی ہے۔

APK بنانے کے لیے:
1) Android Studio میں یہ پورا فولڈر Open کریں۔
2) Android SDK Platform 36 اور JDK 17 انسٹال رکھیں۔
3) Gradle Sync کریں۔
4) Build > Generate Signed Bundle / APK منتخب کریں۔
5) Play Store کے لیے Android App Bundle (AAB) بنائیں، اپنی signing key محفوظ رکھیں۔

Play Store پر اپلوڈ کرنے کے لیے الگ Google Play Console developer account، ایپ کی تفصیلات، screenshots، privacy policy، Data safety فارم اور Google review درکار ہیں۔ اشاعت کی ضمانت نہیں دی جا سکتی؛ Google کی پالیسیوں کے مطابق ایپ کا جائزہ ہوگا۔

Admin Panel:
- ایپ میں نیچے Admin سیکشن کھولیں۔
- ابتدائی PIN 3950 ہے؛ پہلے لاگ اِن کے بعد اسے تبدیل کریں۔
- پروڈکٹ/ماڈل، قیمت اور HTTPS تصویر لنک شامل یا اپڈیٹ کریں۔
- قسطوں کا کم از کم ایڈوانس، مدت اور اضافی فیصد سیٹ کریں۔
- یہ ڈیمو ایڈمن ڈیٹا اسی ڈیوائس کی WebView local storage میں محفوظ کرتا ہے۔ یہ محفوظ آن لائن سرور، حقیقی multi-admin login یا تمام صارفین کے فون پر live sync نہیں ہے۔
- Play Store پر حقیقی کاروباری استعمال سے پہلے backend/database، محفوظ admin authentication، privacy policy اور مکمل security review درکار ہیں۔
