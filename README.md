# Dino Cal - Mobile App

This is the React Native (Expo) source code for the **Dino Cal** scientific calculator.

## 📱 Prerequisites

1. **Node.js**: Ensure you have Node.js installed.
2. **Expo CLI**: Install globally via `npm install -g expo-cli`.

## 🛠️ Setup

1. Open this folder in your terminal:

    ```bash
    cd dino-cal-mobile
    ```

2. Install dependencies:

    ```bash
    npm install
    ```

3. **Add Fonts**:
    - Download **Inter** font family (Regular, Medium, SemiBold) from Google Fonts.
    - Place the `.ttf` files in `assets/fonts/`:
        - `Inter-Regular.ttf`
        - `Inter-Medium.ttf`
        - `Inter-SemiBold.ttf`

## 🚀 generate APK (Android)

To generate an APK for Android, the easiest way is using **EAS Build** (Expo Application Services).

1. **Install EAS CLI**:

    ```bash
    npm install -g eas-cli
    ```

2. **Login to Expo**:

    ```bash
    eas login
    ```

3. **Configure Build**:

    ```bash
    eas build:configure
    ```

4. **Build APK**:

    ```bash
    eas build -p android --profile preview
    ```

    *Note: This will generate an installable APK link.*

## 🧪 Testing Locally

To test immediately on your phone without building an APK:

1. Run:

    ```bash
    npx expo start
    ```

2. Download **Expo Go** app on your Android/iOS device.
3. Scan the QR code shown in the terminal.

## 📁 Structure

- `src/screens`: Main calculator screen logic.
- `src/components`: UI components (Button, Display, HistoryPanel).
- `src/constants`: Colors and layout settings.
- `src/utils`: Calculator engine and history storage.

## 🌐 Connect to GitHub

This project is now initialized with **Git** locally. To connect it to GitHub:

1. **Create a new Repository** on [GitHub.com](https://github.com/new) (name it `dino-cal-mobile`).
2. **Run these commands** in your terminal inside this folder:

    ```bash
    git remote add origin https://github.com/YOUR_USERNAME/dino-cal-mobile.git
    git branch -M main
    git push -u origin main
    ```

    *(Replace `YOUR_USERNAME` with your actual GitHub username)*
