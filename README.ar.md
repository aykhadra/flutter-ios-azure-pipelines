<div dir="rtl">

# رفع تطبيق Flutter إلى TestFlight من Windows

[النسخة الإنجليزية](README.md)

هذا الدليل لمن يطور تطبيقات Flutter على Windows ولا يملك جهاز Mac. تجهز ملفات التوقيع مرة واحدة، وبعدها يتولى Azure DevOps
بناء كل إصدار جديد وتوقيعه ورفعه إلى TestFlight، على جهاز Mac توفره Microsoft.

</div>

```mermaid
flowchart RL
    A["Windows<br/>كتابة الكود ورفعه"] --> B["Azure DevOps<br/>يبدأ التشغيل"]
    B --> C["Mac<br/>البناء والتوقيع"]
    C --> D["TestFlight<br/>تثبيت التطبيق وتجربته"]
    K["ملفات التوقيع<br/>ومفتاح الرفع"] -. "مرة واحدة فقط" .-> B
```

<div dir="rtl">

**آخر تجربة: 28 ديسمبر 2026** على تطبيق حقيقي منشور، باستخدام macOS 26.7 وXcode 26.6 وFlutter 3.32.8. استغرقت العملية كلها
47 دقيقة، منها 37 دقيقة للبناء والتوقيع. التفاصيل في آخر الصفحة، في قسم «ما جربته وما لم أجربه».

## الملفات

| الملف | مكانه |
|---|---|
| `azure-pipelines.yml` | المجلد الرئيسي لمشروع Flutter |
| `setup_flutter.yml` | المجلد الرئيسي لمشروع Flutter |
| `ios/ExportOptions.plist` | مجلد `ios` داخل المشروع |

## 1. قبل أن تبدأ

تحتاج إلى:

- اشتراك في **Apple Developer Program**، وهو اشتراك سنوي مدفوع.
- صلاحية **Account Holder** أو **Admin** في هذا الاشتراك. إذا لم تكن لديك، فاطلب ممن يملكها تنفيذ الخطوات 2 و3 و4.
- مشروع على **Azure DevOps** فيه كود التطبيق. إذا كان حسابك جديدا، فقد يلزمك أولا
  [طلب تفعيل الأجهزة المجانية](https://learn.microsoft.com/azure/devops/pipelines/licensing/concurrent-jobs).
- برنامج Flutter و**OpenSSL** على جهازك. يأتي OpenSSL مع Git for Windows، لذلك اكتب كل أوامر هذا الدليل في **Git Bash**.

## 2. إنشاء شهادة التوقيع

أنشئ مجلدا جديدا خارج مجلد المشروع، واكتب الأوامر التالية من داخله.

**أولا: المفتاح الخاص وطلب الشهادة**

</div>

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout private.key -out ios.certSigningRequest
```

<div dir="rtl">

سيسألك الأمر عن الاسم والبريد والدولة. اترك خانة challenge password فارغة.

**ثانيا: الشهادة من Apple**

1. افتح صفحة [Certificates](https://developer.apple.com/account/resources/certificates) واضغط **+**.
2. اختر **Apple Distribution**، ثم ارفع الملف `ios.certSigningRequest`.
3. احفظ الشهادة في المجلد نفسه باسم `distribution.cer`.

> تسمح Apple بشهادة Apple Distribution واحدة لكل فريق. إذا كان لدى فريقك شهادة، فلا تلغها. اطلب ملف `p12` الخاص بها مع كلمة
> مروره، وانتقل إلى الخطوة 3.

**ثالثا: شهادة Apple الوسيطة**

من [صفحة شهادات Apple](https://www.apple.com/certificateauthority/) اختر شهادة Worldwide Developer Relations، الإصدار **G3**،
واحفظها في المجلد نفسه باسم `AppleWWDRCAG3.cer`.

**رابعا: جمع الشهادتين والمفتاح في ملف `p12` واحد**

</div>

```bash
openssl x509 -inform DER -in distribution.cer -out distribution.pem
openssl x509 -inform DER -in AppleWWDRCAG3.cer -out AppleWWDRCAG3.pem

openssl pkcs12 -export -inkey private.key -in distribution.pem -certfile AppleWWDRCAG3.pem \
  -macalg sha1 -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES \
  -name "Apple Distribution" -out distribution.p12
```

<div dir="rtl">

سيطلب منك الأمر الأخير كلمة مرور للملف، فاختر واحدة واحتفظ بها.

لا تحذف الخيارات الثلاثة في السطر الأوسط. من دونها يستخدم OpenSSL 3 تشفيرا أحدث قد يرفضه جهاز Mac، وتظهر لك رسالة
`MAC verification failed`.

**خامسا: فحص الملف ومعرفة تاريخ انتهاء الشهادة**

</div>

```bash
openssl pkcs12 -in distribution.p12 -info -noout
openssl x509 -in distribution.pem -noout -enddate
```

<div dir="rtl">

أضف تاريخ الانتهاء إلى تقويمك. واحفظ `private.key` وملف `p12` في مكان آمن، ولا تضعهما في Git أبدا.

## 3. إعداد التطبيق لدى Apple

1. **معرف التطبيق (App ID):** من صفحة [Identifiers](https://developer.apple.com/account/resources/identifiers) أضف bundle ID لتطبيقك، مثل
   `com.example.myapp`، واختر الصلاحيات التي يستخدمها التطبيق.
2. **ملف التوقيع (Provisioning profile):** من صفحة [Profiles](https://developer.apple.com/account/resources/profiles) أنشئ profile من نوع
   **App Store Connect**، واختر له التطبيق والشهادة. اجعل اسمه `MyApp_AppStore_Profile` واحفظ الملف على جهازك.
3. **التطبيق في App Store Connect:** إذا لم يكن تطبيقك موجودا في [App Store Connect](https://appstoreconnect.apple.com)،
   فأنشئه هناك. بعدها افتح صفحة App Information واحتفظ برقم **Apple ID**، وهو رقم التطبيق وليس حسابك.

## 4. إنشاء مفتاح الرفع

يستخدم Azure هذا المفتاح لرفع التطبيق إلى Apple.

1. في App Store Connect افتح **Users and Access ← Integrations ← App Store Connect API**.
2. أنشئ مفتاحا للفريق بصلاحية **App Manager**.
3. احفظ الملف `AuthKey_XXXXXXXXXX.p8` على جهازك فورا، لأن Apple تسمح بتنزيله مرة واحدة فقط.
4. احتفظ بقيمتي **Key ID** و**Issuer ID**.

## 5. إعداد Azure DevOps

**الملفات السرية:** افتح **Pipelines ← Library ← Secure files** وارفع هذه الملفات:

- ملف الشهادة: `distribution.p12`
- ملف التوقيع: `MyApp_AppStore_Profile.mobileprovision`
- مفتاح الرفع: `AuthKey_XXXXXXXXXX.p8`، من دون تغيير اسمه

**المتغيرات:** افتح **Pipelines ← Library** وأنشئ مجموعة متغيرات (variable group) باسم `ios`، ثم أضف إليها:

| الاسم | القيمة |
|---|---|
| `CERT_PASSWORD` | كلمة مرور ملف `p12`. اضغط رمز القفل لإخفائها |
| `APPLE_TEAM_ID` | رقم الفريق (Team ID) من صفحة Membership في حساب Apple Developer |
| `BUNDLE_ID` | `com.example.myapp` |
| `ASC_APP_ID` | رقم Apple ID للتطبيق، من الخطوة 3 |
| `ASC_API_KEY_ID` | قيمة Key ID، من الخطوة 4 |
| `ASC_API_ISSUER_ID` | قيمة Issuer ID، من الخطوة 4 |

**حماية ملفات التوقيع:** أي شخص يستطيع رفع branch إلى المشروع قد يصل إلى ملفات التوقيع. لمنع ذلك، اسمح باستخدامها من branch
الإصدار فقط:

1. افتح مجموعة المتغيرات `ios`، ثم **Approvals and checks**.
2. أضف **Branch control** واكتب فيه `refs/heads/release`، أو اسم branch الإصدار في مشروعك.
3. كرر ذلك لكل ملف في Secure files.

## 6. إضافة الملفات إلى المشروع

1. انسخ الملفات الثلاثة إلى أماكنها المذكورة في أول الدليل.
2. في `ExportOptions.plist` اكتب Team ID وbundle ID واسم الـ profile. المطلوب هو **الاسم** الظاهر في موقع Apple، وليس اسم الملف.
3. في `azure-pipelines.yml` اكتب اسم branch الإصدار، وإصدار Flutter الذي تستخدمه، واسم ملف الـ profile، واسم ملف مفتاح
   الرفع (`AuthKey_XXXXXXXXXX.p8`).
4. تأكد أن bundle ID في `ios/Runner.xcodeproj` مطابق لما كتبته. هذا أكثر خطأ يسهل الوقوع فيه.
5. في Azure DevOps افتح **Pipelines ← New pipeline**، ثم اختر مشروعك وملف `azure-pipelines.yml` الموجود فيه.

في أول تشغيل سيتوقف Azure ويطلب إذنك لاستخدام المتغيرات والملفات. افتح صفحة التشغيل واضغط **Permit**.

## 7. إصدار نسخة جديدة

1. ارفع رقم الإصدار في `pubspec.yaml`، مثل `version: 1.2.1+1`. يظهر لدى Apple الرقم `1.2.1` فقط. أما ما بعد `+` فلا يستخدمه
   iOS هنا، لأن رقم البناء يأتي من رقم التشغيل في Azure.
2. ارفع التعديل إلى branch الإصدار، وسيبدأ التشغيل تلقائيا.
3. بعد انتهاء التشغيل تحتاج Apple إلى بعض الوقت لمعالجة النسخة، ثم تظهر في App Store Connect تحت **TestFlight**.

النسخة الآن على TestFlight فقط. لنشرها في المتجر، أرسلها للمراجعة من App Store Connect.

## أخطاء شائعة

**خطآن واجهتهما فعلا:**

| الخطأ | السبب والحل |
|---|---|
| `Provisioning profile "..." has app ID "...", which does not match the bundle ID "..."` | الـ bundle ID في مشروع Xcode مختلف عن المسجل في الـ profile. إذا كان تطبيقك منشورا، فلا تغير الـ bundle ID الأصلي، لأن Apple ستعده تطبيقا جديدا. |
| `A required agreement is missing or has expired. (403)` أو `FORBIDDEN.REQUIRED_AGREEMENTS_MISSING_OR_EXPIRED` | المشكلة ليست في الـ pipeline. على **Account Holder** قبول آخر اتفاقية من [developer.apple.com/account](https://developer.apple.com/account) أو من صفحة **Business** في App Store Connect، وبعدها أعد التشغيل. |

**أخطاء أخرى قد تواجهك:**

| الخطأ | السبب والحل |
|---|---|
| `MAC verification failed` عند تثبيت الشهادة | كلمة المرور خاطئة، أو أنك أنشأت ملف `p12` من دون الخيارات الثلاثة في الخطوة 2. |
| `No signing certificate "iOS Distribution" found` | استخدم شهادة **Apple Distribution**، واكتب الاسم نفسه في `ExportOptions.plist`. |
| توقف التشغيل بعد 60 دقيقة | هذا هو الحد في خطة Azure المجانية. احذف الخطوات البطيئة أو اشتر parallel job. |

## متطلبات Apple

| | الآن | من أبريل 2027 |
|---|---|---|
| أدوات البناء | Xcode 26 وiOS 26 SDK | Xcode 27 وiOS 27 SDK |
| أقل إصدار iOS يدعمه التطبيق | iOS 13 | iOS 15 |

أخذت متطلبات 2027 من تحذيرات ظهرت عند الرفع في ديسمبر 2026، لذلك راجع
[صفحة المتطلبات القادمة](https://developer.apple.com/news/upcoming-requirements/) لدى Apple قبل الاعتماد عليها.

عندما يتوفر Xcode 27 على أجهزة Azure سيختاره الـ pipeline تلقائيا، وقد تحتاج إلى `vmImage` أحدث.

## الصيانة الدورية

- **الشهادة والـ profile:** لكل منهما تاريخ انتهاء، والشهادة الجديدة تحتاج إلى profile جديد. أنشئ البديل قبل الموعد الذي أضفته إلى
  تقويمك، ثم ضع الملفات الجديدة في Azure مكان القديمة.
- **اشتراك Apple:** إذا انتهى الاشتراك توقف الرفع.
- **إصدار Flutter:** بعد كل تحديث على جهازك، اكتب الإصدار الجديد في `flutterVersion`.

## ما جربته وما لم أجربه

- **نجح في 28 ديسمبر 2026:** اختيار Xcode وتثبيت Flutter والتوقيع اليدوي والبناء والتصدير والرفع إلى TestFlight.
- **لم أجربه بعد:** الملفات بصيغتها الحالية، فقد عدلتها بعد ذلك التشغيل:
  - حذفت رسائل الفحص وبعض خطوات التنظيف. ومنها خطوة كانت تحذف `Podfile.lock`، فإذا كان هذا الملف في مشروعك فسيستخدمه البناء.
  - أوقفت البناء من الـ pull requests.
  - اختصرت خطوات تثبيت Flutter وغيرت أسماء المتغيرات.
  - أصبح رقم الـ profile يأتي من مهمة في Azure، وكنت أكتبه يدويا في متغير.
- **أوامر الشهادة:** جربتها على Windows مع OpenSSL 3.5 وشهادة تجريبية. أما التشغيل الناجح فكان بشهادة موجودة من قبل.
- **خطوة قد لا تحتاجها:** ينفذ الـ pipeline الأمر `flutter build ios` مرتين، كما في النسخة التي نجحت. ربما يوفر حذف المرة الأولى
  بعض الوقت، لكنني لم أجرب ذلك.

وجدت مشكلة أو طريقة أسهل؟ افتح Issue.

الترخيص: [MIT](LICENSE)

</div>
