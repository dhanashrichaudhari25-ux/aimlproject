# GFM Calling - Android APK

## 1. Server chalu kara (computer var)
    cd gfm_app && python app.py

## 2. Server IP set kara
`app/build.gradle` madhe `SERVER_URL` badla:
    buildConfigField "String", "SERVER_URL", '"http://<tumcha-computer-IP>:5000"'
(Windows: `ipconfig`, Mac/Linux: `ifconfig` / `ip a`). Phone ani computer same Wi-Fi var hava.

## 3. APK banva
Android Studio ughada -> File > Open -> `gfm_apk` folder -> Gradle sync.
Build > Build Bundle(s)/APK(s) > Build APK(s). Output:
`app/build/outputs/apk/debug/app-debug.apk`
Ha file phone var copy karun install kara (Settings madhe "Install unknown apps" allow kara).

## Notes
- Call Parent button dabavlyavar phone dialer aapoaap ughadto.
- Word/Excel download Downloads folder madhe jato.
- Ha debug APK aahe. Play Store sathi release APK / signing lagel.

## GitHub var APK banavaa (Android Studio shivay)
1. GitHub var free account banva, navin repository banva (Private chalel).
2. Ha `gfm_apk` folder repository madhe upload kara (Add file > Upload files).
3. Repository > **Actions** tab > "Build GFM APK" > **Run workflow**.
4. 5-10 minutes nantar run green zala ki run var click kara, khali **Artifacts** madhun `GFM-Calling-APK` download kara.
5. Zip unzip kelyavar `app-debug.apk` milel. Ha file faculty la WhatsApp var pathva.
