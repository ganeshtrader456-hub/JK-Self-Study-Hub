J.K. SELF STUDY HUB - ANDROID WRAPPER PROJECT

यह Android Studio project आपके दिए हुए Google Apps Script URL को WebView में खोलता है।
मौजूदा Apps Script / Google Sheets app में कोई बदलाव नहीं करता।

जरूरी:
- Android Studio और Android SDK install करें।
- इस ZIP को extract करें।
- Android Studio > Open > extracted JK_Self_Study_Hub_Android_Wrapper folder चुनें।
- Gradle Sync पूरा होने दें और जरूरत पड़ने पर Android SDK Platform 35 install करें।
- Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
- APK app/build/outputs/apk/debug/app-debug.apk में बनेगी।
- Debug APK personal testing/install के लिए है। आगे share/Play Store के लिए release signing करें।

App URL MainActivity.java में set है।
Student ID proof upload के लिए file picker support शामिल है।
Android WebView और Google Apps Script redirect behavior को अपने फोन पर test करें।
