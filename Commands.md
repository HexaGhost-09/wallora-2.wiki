flutter clean
flutter pub get
flutter build apk --release

flutter doctor

gh release create v1.1.3 build/app/outputs/flutter-apk/app-release.apk --title "Version 1.1.3" --notes "UI changes"

flutter clean
flutter pub get
flutter build apk --release --split-per-abi

gh release upload v1.1.3 \
build/app/outputs/flutter-apk/app-arm64-v8a-release.apk \
build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk \
build/app/outputs/flutter-apk/app-x86_64-release.apk

git add .
git commit -m "v1.1.3"
git push origin main

../flutter/bin/flutter pub add change_app_package_name

../flutter/bin/flutter pub run change_app_package_name:main com.wallora.app
../flutter/bin/flutter pub run flutter_launcher_icons:main