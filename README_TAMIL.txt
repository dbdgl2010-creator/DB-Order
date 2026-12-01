DEAR BABY – Android WebView App Project

இந்த project, நீங்கள் கொடுத்த Google Apps Script Web App URL-ஐ Android app-க்குள் திறக்கும்.
ஏற்கனவே உள்ள Apps Script / Google Sheets code-ஐ இது மாற்றாது.

Android Studio இல்லாமல் APK உருவாக்கும் முறை (GitHub Actions):
1. GitHub.com-ல் உங்களுக்கான account-ல் sign in செய்யவும்.
2. New repository உருவாக்கவும். பெயர்: dear-baby-android
3. இந்த ZIP-ஐ extract செய்து உள்ளே உள்ள கோப்புகள் அனைத்தையும் repository-க்கு upload செய்யவும். .github folder-ஐயும் கட்டாயம் upload செய்யவும்.
4. GitHub repository-ல் Actions tab திறக்கவும்.
5. இடது பக்கத்தில் “Build DEAR BABY APK” என்பதைத் தேர்ந்தெடுக்கவும்.
6. “Run workflow” அழுத்தி மீண்டும் “Run workflow” உறுதிப்படுத்தவும்.
7. Build முடிந்து பச்சை நிற check வந்ததும் அதே workflow run-ஐத் திறக்கவும்.
8. கீழே Artifacts பகுதியில் “DEAR-BABY-APK” என்பதை Download செய்யவும்.
9. ZIP-ஐ extract செய்தால் app-debug.apk கிடைக்கும். அதை Android phone-க்கு அனுப்பி install செய்யலாம்.

குறிப்புகள்:
- GitHub account மற்றும் internet connection தேவை.
- இந்த project-ல் GitHub Actions workflow சேர்க்கப்பட்டுள்ளது; APK உருவாகியதாக இதுவரை உறுதிப்படுத்தப்படவில்லை. Build-ஐ GitHub Actions-ல் இயக்க வேண்டும்.
- Apps Script deployment-ல் access permission சரியாக இருக்க வேண்டும்.
- Internet connection அவசியம்.
- இது debug APK. Play Store வெளியீட்டிற்கு signed release build தேவை.
