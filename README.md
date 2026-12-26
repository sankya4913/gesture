name: APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: "8.9" }
      - run: unzip GestureController.zip && cd GestureController && gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: apks
          path: "GestureController//build/outputs/apk/debug/.apk"
