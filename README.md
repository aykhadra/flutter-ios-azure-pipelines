# Ship a Flutter iOS app to TestFlight from Windows

[العربية](README.ar.md)

You don't need a Mac. You create the signing certificate on Windows, and Azure DevOps builds, signs and uploads the app
on a Mac that Microsoft hosts.

```mermaid
flowchart LR
    A["Windows PC<br/>push your code"] --> B["Azure DevOps<br/>starts the pipeline"]
    B --> C["Mac hosted by Microsoft<br/>build and sign"]
    C --> D["TestFlight<br/>testers install the app"]
    K["Signing files<br/>and upload key"] -. "stored once in Azure" .-> B
```

**Last tested: 28 December 2026** on a real production app: macOS 26.7, Xcode 26.6, Flutter 3.32.8. The run took
47 minutes, 37 of them building and signing. [What was tested, exactly](#what-was-tested).

## What's here

| File | Copy it to |
|---|---|
| `azure-pipelines.yml` | the root of your Flutter project |
| `setup_flutter.yml` | the root of your Flutter project |
| `ios/ExportOptions.plist` | your project's `ios` folder |

## 1. What you need

- An **Apple Developer Program** membership (paid, yearly).
- The **Account Holder** or **Admin** role in it. Without one, you'll need to ask someone who has it for steps 2 to 4.
- An **Azure DevOps** organization and project, with your Flutter code in it. A new organization may first have to
  [request the free hosted agents](https://learn.microsoft.com/azure/devops/pipelines/licensing/concurrent-jobs).
- On Windows: Flutter, and **OpenSSL**. Git for Windows already includes OpenSSL, so run the commands below in
  **Git Bash**.

## 2. Create the certificate on Windows

Make a folder outside your project for these files.

**Create a private key and a certificate request:**

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout private.key -out ios.certSigningRequest
```

It asks for a name, email and country. Leave the challenge password empty.

**Get the certificate from Apple:** go to [Certificates](https://developer.apple.com/account/resources/certificates),
press **+**, choose **Apple Distribution**, upload `ios.certSigningRequest`, and download the result as
`distribution.cer`.

> Apple allows one Apple Distribution certificate per team. If your team already has one, don't revoke it: ask for its
> `.p12` file and password, and skip to step 3.

**Download Apple's intermediate certificate** (Worldwide Developer Relations, **G3**) from
[Apple's certificate authority page](https://www.apple.com/certificateauthority/) as `AppleWWDRCAG3.cer`.

**Combine everything into a `.p12` file:**

```bash
openssl x509 -inform DER -in distribution.cer -out distribution.pem
openssl x509 -inform DER -in AppleWWDRCAG3.cer -out AppleWWDRCAG3.pem

openssl pkcs12 -export -inkey private.key -in distribution.pem -certfile AppleWWDRCAG3.pem \
  -macalg sha1 -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES \
  -name "Apple Distribution" -out distribution.p12
```

Choose a password when it asks. The three options on the middle line matter: without them, OpenSSL 3 uses newer
encryption that the Mac's keychain can refuse with "MAC verification failed".

**Check the file and see when the certificate expires:**

```bash
openssl pkcs12 -in distribution.p12 -info -noout
openssl x509 -in distribution.pem -noout -enddate
```

Put the expiry date in your calendar. Keep `private.key` and the `.p12` somewhere safe, and never in Git.

## 3. Set up the app at Apple

1. **App ID:** in [Identifiers](https://developer.apple.com/account/resources/identifiers), register your bundle ID,
   for example `com.example.myapp`, with the capabilities your app uses.
2. **Provisioning profile:** in [Profiles](https://developer.apple.com/account/resources/profiles), create an
   **App Store Connect** profile for that App ID and certificate. Name it `MyApp_AppStore_Profile` and download it.
3. **App record:** in [App Store Connect](https://appstoreconnect.apple.com), create the app if it doesn't exist. Note
   its numeric **Apple ID** under App Information.

## 4. Create the upload key

In App Store Connect, open **Users and Access → Integrations → App Store Connect API** and generate a team key with
the **App Manager** role. Download `AuthKey_XXXXXXXXXX.p8` straight away, because Apple lets you download it only once.
Note the **Key ID** and the **Issuer ID**.

## 5. Azure DevOps setup

**Secure files:** in **Pipelines → Library → Secure files**, upload:

- `distribution.p12`
- `MyApp_AppStore_Profile.mobileprovision`
- `AuthKey_XXXXXXXXXX.p8` (keep the original file name)

**Variable group:** in **Pipelines → Library**, create a variable group called `ios`:

| Name | Value |
|---|---|
| `CERT_PASSWORD` | the `.p12` password. Press the lock icon to make it secret |
| `APPLE_TEAM_ID` | your Team ID, from the Apple Developer membership page |
| `BUNDLE_ID` | `com.example.myapp` |
| `ASC_APP_ID` | the app's numeric Apple ID (step 3) |
| `ASC_API_KEY_ID` | the Key ID (step 4) |
| `ASC_API_ISSUER_ID` | the Issuer ID (step 4) |

The first run stops and asks for permission to use the group and the files. Open the run and press **Permit**.

**Protect the signing files:** anyone who can push a branch can change the pipeline in it. So on the variable group and
on each secure file, open **Approvals and checks**, add **Branch control**, and allow only `refs/heads/release` (your
release branch).

## 6. Add the files to your project

1. Copy the three files from the table at the top.
2. In `ExportOptions.plist`, set your Team ID, your bundle ID and the profile's **name**.
3. In `azure-pipelines.yml`, set your release branch, your Flutter version, and the file names of the profile and
   the upload key (`AuthKey_XXXXXXXXXX.p8`).
4. Check that the bundle ID in `ios/Runner.xcodeproj` is the same one. This mismatch is the easiest mistake to make.
5. In Azure DevOps, choose **Pipelines → New pipeline**, pick your repository, and select the existing
   `azure-pipelines.yml`.

## 7. Release

1. Raise the version in `pubspec.yaml`, for example `version: 1.2.1+1`. Apple sees `1.2.1` as the version. The build
   number comes from the pipeline run, so the part after `+` isn't used for iOS.
2. Push to your release branch. The pipeline starts by itself.
3. When it finishes, wait for Apple to process the build. It then appears in App Store Connect under **TestFlight**.

This doesn't publish the app. You still submit it for review in App Store Connect.

## Common errors

**These two came up in the real runs:**

| Error | Cause and fix |
|---|---|
| `Provisioning profile "..." has app ID "...", which does not match the bundle ID "..."` | The bundle ID in the Xcode project isn't the one the profile was made for. If the app is already in the App Store, keep its original bundle ID, because a new ID means a new app. |
| `A required agreement is missing or has expired. (403)` or `FORBIDDEN.REQUIRED_AGREEMENTS_MISSING_OR_EXPIRED` | Your pipeline is fine. The **Account Holder** must accept the latest agreement, at [developer.apple.com/account](https://developer.apple.com/account) or under **Business** in App Store Connect. Then run the pipeline again. |

**Others to know about:**

| Error | Cause and fix |
|---|---|
| `MAC verification failed` when the certificate is installed | Wrong password, or the `.p12` was made without the three options in step 2. |
| `No signing certificate "iOS Distribution" found` | Use an **Apple Distribution** certificate, and the same words in `ExportOptions.plist`. |
| The job stops at 60 minutes | That's the limit on Azure's free tier. Remove slow steps or buy a parallel job. |

## What Apple requires

| | Now | From April 2027 |
|---|---|---|
| Built with | Xcode 26, iOS 26 SDK | Xcode 27, iOS 27 SDK |
| Minimum iOS version your app supports | iOS 13 | iOS 15 |

The 2027 column comes from the warnings Apple returned for the December 2026 upload. Check
[Apple's upcoming requirements](https://developer.apple.com/news/upcoming-requirements/) before you rely on it.

The pipeline picks Xcode 27 by itself once the agent image has it. You may need a newer `vmImage`.

## Keeping it working

- **Certificate and profile:** both expire. Renew them before the date from step 2, then replace the files in Azure.
  A new certificate needs a new profile too.
- **Apple membership:** if it lapses, uploads stop.
- **Flutter:** when you upgrade locally, change `flutterVersion` too.

## What was tested

I'd rather be exact about this:

- **Ran successfully on 28 December 2026:** choosing Xcode, Flutter install, manual signing, archive, export, and the
  upload to TestFlight.
- **Changed since that run:** I removed debug output and extra clean-up (including deleting `Podfile.lock`, so if you
  commit one, it's used), turned off pull request builds, shortened the Flutter install, and renamed
  the variables. The profile ID now comes from the Azure task instead of a variable I kept by hand. These exact files haven't had their own run yet.
- **Certificate commands:** checked on Windows with OpenSSL 3.5 and a dummy certificate. The successful run used a
  certificate that already existed.
- **Probably not needed:** the pipeline runs `flutter build ios` twice, as the tested one does. Removing the first may
  save time, but I haven't tried it.

Found a problem or an easier way? Open an issue.

Licence: [MIT](LICENSE)
