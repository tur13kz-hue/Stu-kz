name: Build Stu kz iOS

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build-ios:
    runs-on: macos-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24

      - name: Install dependencies
        run: npm install

      - name: Add and sync iOS platform
        run: |
          npm install @capacitor/ios @capacitor/cli @capacitor/core
          npx cap add ios || true
          npx cap sync ios

      - name: Install CocoaPods
        working-directory: ios/App
        run: pod install
