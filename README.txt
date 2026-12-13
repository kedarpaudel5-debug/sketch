APK बनाउने तरिका (दुई मध्ये एक)

तरिका १: GitHub (कम्प्युटरमा केही install नगरी)
1. github.com मा नयाँ repository बनाउनुहोस् र यो folder का सबै फाइल (.github folder सहित) upload गर्नुहोस्।
2. Actions tab > "Build APK" चल्न दिनुहोस् (३-५ मिनेट)।
3. सकिएपछि त्यही run को तल Artifacts बाट app-debug.apk डाउनलोड गर्नुहोस्।

तरिका २: आफ्नो कम्प्युटर (Node.js, JDK 17, Android Studio चाहिन्छ)
1. npm install
2. npx cap add android
3. npx cap sync android
4. npx cap open android > Build > Build APK(s)
   वा: cd android && ./gradlew assembleDebug
   APK: android/app/build/outputs/apk/debug/app-debug.apk

तरिका ३ (सबैभन्दा छिटो): www/index.html लाई Median.co वा WebIntoApp जस्ता online converter मा upload गर्नुहोस्।
