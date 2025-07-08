flutter clean
flutter pub get
flutter build apk --release

flutter doctor

gh release create v1.1.0 build/app/outputs/flutter-apk/app-release.apk --title "Version 1.1.0" --notes "Added back button for preview of wallpaper page"

flutter clean
flutter pub get
flutter build apk --release --split-per-abi

gh release upload v1.1.0 \
build/app/outputs/flutter-apk/app-arm64-v8a-release.apk \
build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk \
build/app/outputs/flutter-apk/app-x86_64-release.apk

git add .
git commit -m "flutter doctor fix"
git push origin main

../flutter/bin/flutter pub add change_app_package_name

../flutter/bin/flutter pub run change_app_package_name:main com.wallora.app
../flutter/bin/flutter pub run flutter_launcher_icons:main