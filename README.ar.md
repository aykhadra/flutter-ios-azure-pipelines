<div dir="rtl">

# رفع تطبيق Flutter على TestFlight من Windows

[English](README.md)

لا تحتاج إلى جهاز Mac. تُنشئ شهادة التوقيع على Windows، ثم يتولى Azure DevOps بناء التطبيق وتوقيعه ورفعه على جهاز Mac
تستضيفه Microsoft.

</div>

```mermaid
flowchart RL
    A["جهازك Windows<br/>كتابة الكود ورفعه"] --> B["Azure DevOps<br/>يبدأ التشغيل"]
    B --> C["جهاز Mac من Microsoft<br/>البناء والتوقيع"]
    C --> D["TestFlight<br/>تثبيت التطبيق وتجربته"]
    K["الشهادة والـ profile<br/>ومفتاح الرفع"] -. "تُحفظ مرة واحدة في Azure" .-> B
```

<div dir="rtl">

**آخر تجربة: 28 ديسمبر 2026** على تطبيق حقيقي منشور، باستخدام macOS 26.7 وXcode 26.6 وFlutter 3.32.8. استغرق التشغيل 47
دقيقة، منها 37 للبناء والتوقيع. التفاصيل في قسم «ما الذي جُرّب فعلًا» آخر الصفحة.

## الملفات

| الملف | أين تضعه |
|---|---|
| `azure-pipelines.yml` | في المجلد الرئيسي لمشروع Flutter |
| `setup_flutter.yml` | في المجلد الرئيسي لمشروع Flutter |
| `ios/ExportOptions.plist` | في مجلد `ios` داخل مشروعك |

## 1. ما تحتاجه قبل البدء

- اشتراك في **Apple Developer Program** (مدفوع سنويًا).
- صلاحية **Account Holder** أو **Admin** في هذا الاشتراك. إن لم تكن لديك، فاطلب من صاحبها تنفيذ الخطوات من 2 إلى 4.
- حساب ومشروع على **Azure DevOps** فيه كود التطبيق. قد تحتاج الحسابات الجديدة أولًا إلى
  [طلب الأجهزة المجانية](https://learn.microsoft.com/azure/devops/pipelines/licensing/concurrent-jobs).
- على Windows: برنامج Flutter و**OpenSSL**. يأتي OpenSSL مع Git for Windows، لذلك نفّذ الأوامر التالية في **Git Bash**.

## 2. إنشاء الشهادة على Windows

أنشئ مجلدًا لهذه الملفات خارج مجلد المشروع.

**أنشئ المفتاح الخاص وطلب الشهادة:**

</div>

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout private.key -out ios.certSigningRequest
```

<div dir="rtl">

سيسألك الأمر عن الاسم والبريد والدولة. اترك خانة challenge password فارغة.

**احصل على الشهادة من Apple:** افتح صفحة [Certificates](https://developer.apple.com/account/resources/certificates)
واضغط **+** ثم اختر **Apple Distribution**. ارفع الملف `ios.certSigningRequest` ونزّل الشهادة باسم `distribution.cer`.

> تسمح Apple بشهادة Apple Distribution واحدة لكل فريق. إن كانت لدى فريقك شهادة فلا تُلغها، بل اطلب ملف `p12` الخاص بها
> وكلمة مروره، وانتقل إلى الخطوة 3.

**نزّل شهادة Apple الوسيطة** (Worldwide Developer Relations، الإصدار **G3**) من
[صفحة شهادات Apple](https://www.apple.com/certificateauthority/) باسم `AppleWWDRCAG3.cer`.

**اجمع كل ذلك في ملف `p12` واحد:**

</div>

```bash
openssl x509 -inform DER -in distribution.cer -out distribution.pem
openssl x509 -inform DER -in AppleWWDRCAG3.cer -out AppleWWDRCAG3.pem

openssl pkcs12 -export -inkey private.key -in distribution.pem -certfile AppleWWDRCAG3.pem \
  -macalg sha1 -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES \
  -name "Apple Distribution" -out distribution.p12
```

<div dir="rtl">

اختر كلمة مرور عندما يطلبها الأمر. الخيارات الثلاثة في السطر الأوسط مهمة: من دونها يستخدم OpenSSL 3 تشفيرًا أحدث قد يرفضه
جهاز Mac برسالة `MAC verification failed`.

**تأكد من الملف واعرف تاريخ انتهاء الشهادة:**

</div>

```bash
openssl pkcs12 -in distribution.p12 -info -noout
openssl x509 -in distribution.pem -noout -enddate
```

<div dir="rtl">

سجّل تاريخ الانتهاء في تقويمك. احفظ `private.key` وملف `p12` في مكان آمن، ولا تضعهما في Git أبدًا.

## 3. إعداد التطبيق عند Apple

1. **App ID:** من صفحة [Identifiers](https://developer.apple.com/account/resources/identifiers) سجّل bundle ID لتطبيقك،
   مثل `com.example.myapp`، مع الصلاحيات التي يستخدمها.
2. **Provisioning profile:** من صفحة [Profiles](https://developer.apple.com/account/resources/profiles) أنشئ ملفًا من نوع
   **App Store Connect** لهذا التطبيق وهذه الشهادة. سمّه `MyApp_AppStore_Profile` ونزّله.
3. **سجل التطبيق:** أنشئ التطبيق في [App Store Connect](https://appstoreconnect.apple.com) إن لم يكن موجودًا، واحفظ رقم
   **Apple ID** الخاص به من صفحة App Information.

## 4. إنشاء مفتاح الرفع

في App Store Connect افتح **Users and Access ← Integrations ← App Store Connect API** وأنشئ مفتاحًا للفريق بصلاحية
**App Manager**. نزّل الملف `AuthKey_XXXXXXXXXX.p8` فورًا، لأن Apple تسمح بتنزيله مرة واحدة فقط. واحفظ قيمتي **Key ID**
و**Issuer ID**.

## 5. إعداد Azure DevOps

**الملفات السرية:** من **Pipelines ← Library ← Secure files** ارفع:

- `distribution.p12`
- `MyApp_AppStore_Profile.mobileprovision`
- `AuthKey_XXXXXXXXXX.p8` (بالاسم الأصلي للملف)

**المتغيرات:** من **Pipelines ← Library** أنشئ variable group باسم `ios` وأضف إليها:

| الاسم | القيمة |
|---|---|
| `CERT_PASSWORD` | كلمة مرور ملف `p12`. اضغط رمز القفل لتصبح سرية |
| `APPLE_TEAM_ID` | رقم الفريق Team ID من صفحة Membership في حساب Apple Developer |
| `BUNDLE_ID` | `com.example.myapp` |
| `ASC_APP_ID` | رقم Apple ID للتطبيق (الخطوة 3) |
| `ASC_API_KEY_ID` | قيمة Key ID (الخطوة 4) |
| `ASC_API_ISSUER_ID` | قيمة Issuer ID (الخطوة 4) |

سيتوقف أول تشغيل ليطلب إذنك باستخدام المتغيرات والملفات. افتح التشغيل واضغط **Permit**.

**احمِ ملفات التوقيع:** يستطيع أي شخص يرفع branch أن يعدّل الـ pipeline داخله. لذلك افتح **Approvals and checks** في الـ
variable group وفي كل ملف سري، وأضف **Branch control**، واسمح فقط بـ `refs/heads/release` (أو اسم branch الإصدار لديك).

## 6. إضافة الملفات إلى مشروعك

1. انسخ الملفات الثلاثة المذكورة في الجدول الأول.
2. في `ExportOptions.plist` ضع Team ID وbundle ID و**اسم** الـ profile كما يظهر في موقع Apple.
3. في `azure-pipelines.yml` ضع اسم branch الإصدار وإصدار Flutter الذي تستخدمه واسم ملف الـ profile.
4. تأكد أن bundle ID في `ios/Runner.xcodeproj` هو نفسه. هذا أسهل خطأ يمكن أن تقع فيه.
5. في Azure DevOps اختر **Pipelines ← New pipeline**، ثم اختر مشروعك وملف `azure-pipelines.yml` الموجود.

## 7. إصدار نسخة جديدة

1. ارفع رقم الإصدار في `pubspec.yaml`، مثل `version: 1.2.1+1`. ترى Apple الرقم `1.2.1`، أما رقم البناء فيأتي من رقم تشغيل
   الـ pipeline، لذلك لا يُستخدم ما بعد `+` في iOS.
2. ارفع التعديل إلى branch الإصدار، وسيبدأ التشغيل وحده.
3. بعد انتهائه انتظر حتى تعالج Apple النسخة، ثم ستظهر في App Store Connect تحت **TestFlight**.

هذا لا ينشر التطبيق في المتجر. عليك إرساله للمراجعة من App Store Connect.

## أخطاء شائعة

**خطآن ظهرا في التجارب الفعلية:**

| الخطأ | السبب والحل |
|---|---|
| `Provisioning profile "..." has app ID "...", which does not match the bundle ID "..."` | الـ bundle ID في مشروع Xcode يختلف عن الذي أُنشئ له الـ profile. إن كان تطبيقك منشورًا فأبقِ الـ bundle ID الأصلي، لأن تغييره يعني تطبيقًا جديدًا. |
| `A required agreement is missing or has expired. (403)` أو `FORBIDDEN.REQUIRED_AGREEMENTS_MISSING_OR_EXPIRED` | الـ pipeline سليم. على **Account Holder** قبول آخر اتفاقية من [developer.apple.com/account](https://developer.apple.com/account) أو من صفحة **Business** في App Store Connect، ثم أعد التشغيل. |

**أخطاء أخرى قد تواجهك:**

| الخطأ | السبب والحل |
|---|---|
| `MAC verification failed` عند تثبيت الشهادة | كلمة المرور خاطئة، أو أُنشئ ملف `p12` من دون الخيارات الثلاثة في الخطوة 2. |
| `No signing certificate "iOS Distribution" found` | استخدم شهادة **Apple Distribution**، واكتب الاسم نفسه في `ExportOptions.plist`. |
| توقف التشغيل عند 60 دقيقة | هذا حد الخطة المجانية في Azure. احذف الخطوات البطيئة أو اشترِ parallel job. |

## متطلبات Apple

| | الآن | من أبريل 2027 |
|---|---|---|
| البناء باستخدام | Xcode 26 وiOS 26 SDK | Xcode 27 وiOS 27 SDK |
| أقل إصدار iOS يدعمه تطبيقك | iOS 13 | iOS 15 |

مصدر عمود 2027 هو التحذيرات التي أعادتها Apple عند الرفع في ديسمبر 2026. راجع
[صفحة المتطلبات القادمة](https://developer.apple.com/news/upcoming-requirements/) قبل الاعتماد عليه.

سيختار الـ pipeline إصدار Xcode 27 تلقائيًا عندما يتوفر على الجهاز، وقد تحتاج إلى `vmImage` أحدث.

## للمحافظة على عمله

- **الشهادة والـ profile:** لكليهما تاريخ انتهاء. جدّدهما قبل التاريخ الذي سجلته في الخطوة 2، ثم استبدل الملفات في Azure.
  الشهادة الجديدة تحتاج إلى profile جديد أيضًا.
- **اشتراك Apple:** يتوقف الرفع إن انتهى الاشتراك.
- **Flutter:** عندما تحدّثه على جهازك، غيّر `flutterVersion` أيضًا.

## ما الذي جُرّب فعلًا

- **نجح في 28 ديسمبر 2026:** اختيار Xcode وتثبيت Flutter والتوقيع اليدوي والبناء والتصدير والرفع إلى TestFlight.
- **ما تغيّر بعد ذلك التشغيل:** حذفتُ رسائل الفحص وبعض خطوات التنظيف (ومنها حذف `Podfile.lock`، فإن كان في مشروعك فسيُستخدم)،
  وأوقفتُ البناء من الـ pull requests، واختصرتُ تثبيت Flutter، وغيّرتُ أسماء المتغيرات. ورقم الـ profile يأتي الآن من مهمة
  Azure بدل متغير كنت أحدّثه يدويًا. لم تُشغَّل هذه الملفات بصيغتها الحالية بعد.
- **أوامر الشهادة:** جُرّبت على Windows مع OpenSSL 3.5 وشهادة تجريبية. أما التشغيل الناجح فاستخدم شهادة موجودة من قبل.
- **خطوة قد لا تحتاجها:** ينفّذ الـ pipeline الأمر `flutter build ios` مرتين كما في النسخة المجرّبة. قد يوفّر حذف المرة الأولى
  بعض الوقت، لكنني لم أجرّب ذلك.

وجدت مشكلة أو طريقة أسهل؟ افتح Issue.

الترخيص: [MIT](LICENSE)

</div>
