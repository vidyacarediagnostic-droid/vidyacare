VIDYACARE FIELD MANAGER - ANDROID PROJECT

Yeh Android Studio project hai. Is environment mein Android SDK/Gradle build tools maujood nahi hain, isliye yahan se compiled APK banana possible nahi hua. Project mein APK build karne ka GitHub Actions workflow diya gaya hai.

APK banane ka aasan tareeqa:
1. ZIP ko extract karein.
2. Is poore folder ko apne GitHub account mein ek nayi repository (naam: vidyacare-field-manager) mein upload karein.
3. Repository ke Actions tab mein 'Build Android APK' workflow kholen.
4. 'Run workflow' dabayen (ya main branch par push ke baad automatic build chalega).
5. Build complete hone par workflow ke neeche Artifacts mein 'VidyaCare-Field-Manager-APK' download karein.
6. ZIP artifact ko extract karke app-debug.apk phone mein bhejein aur install karein. Android pooche to is source se install ki permission dein.

App offline local data use karta hai. Cloud sync/login nahi hai. Backup/Restore manually karein. Alag phones par live sync nahi hota.

Android features: local WebView app, doctor visit/photo records, cash/UPI income-expense, print-to-PDF through Android print service, JSON backup export/import.
