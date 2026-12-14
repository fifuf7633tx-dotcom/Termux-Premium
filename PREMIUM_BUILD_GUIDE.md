# Termux Premium — GitHub দিয়ে APK বিল্ড

1. GitHub-এ নতুন repository খুলুন (যেমন `termux-premium`)।
2. এই প্রজেক্টের সব ফাইল push করুন:
   ```
   git init && git add . && git commit -m "Premium design"
   git branch -M main
   git remote add origin https://github.com/<আপনার-ইউজারনেম>/termux-premium.git
   git push -u origin main
   ```
3. repository-র **Actions** ট্যাবে `Premium APK Build` workflow নিজে চলবে (বা **Run workflow** চাপুন)।
4. বিল্ড শেষে run-এর নিচে **Artifacts → termux-premium-debug-apks** থেকে APK ডাউনলোড করুন।
   সাধারণ ফোনের জন্য `universal` বা `arm64-v8a` APK ব্যবহার করুন।

## প্রিমিয়াম টার্মিনাল কালার
`docs/premium/colors.properties` ফাইলটি ফোনে `~/.termux/colors.properties` হিসেবে কপি করে
`termux-reload-settings` চালান।

## নোট
- ডিজাইন পরিবর্তন: `app/src/main/res/values/colors.xml` ও `themes.xml` — এখান থেকে রঙ বদলানো যায়।
- নিজের package name/app name বদলাতে `app/build.gradle` ও `TermuxConstants.java` দেখুন (বদলালে আসল Termux প্লাগইন/bootstrap কাজ নাও করতে পারে)।
