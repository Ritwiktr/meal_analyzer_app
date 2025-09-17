# 🍽️ AI Meal Analyzer & Planner

A Flutter app powered by Google Gemini AI that analyzes food images and generates personalized meal plans.

## ✨ Features

- **📸 Food Image Analysis**: Take photos of meals to get detailed nutritional information
- **🤖 AI-Powered Detection**: Uses Google Gemini AI to identify food and non-food items
- **📊 Nutritional Insights**: Get comprehensive nutrition data including calories, protein, carbs, fat, etc.
- **🍽️ Meal Planning**: Generate personalized daily meal plans based on your preferences
- **📈 Analytics Dashboard**: Track your nutrition trends and meal history
- **🎨 Modern UI**: Beautiful, responsive design with dark/light mode support
- **📱 Cross-Platform**: Works on Android, iOS, and Web

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (3.6.1 or higher)
- Dart SDK
- Android Studio / Xcode (for mobile development)
- Google Gemini API key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/meal_analyzer_app.git
   cd meal_analyzer_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Set up API key**
   - Create a `.env` file in the project root
   - Add your Gemini API key:
     ```
     GEMINI_API_KEY=your_actual_api_key_here
     ```
   - Get your API key from: https://makersuite.google.com/app/apikey

4. **Run the app**
   ```bash
   flutter run
   ```

## 🔧 Building APK

### For Development
```bash
flutter build apk --debug
```

### For Production
```bash
# Using build script (recommended)
export GEMINI_API_KEY="your_api_key_here"
./build_apk.sh

# Or manually
flutter build apk --release --dart-define=GEMINI_API_KEY=your_api_key_here
```

### APK Location
- Debug: `build/app/outputs/flutter-apk/app-debug.apk`
- Release: `build/app/outputs/flutter-apk/app-release.apk`

## 🏗️ Project Structure

```
lib/
├── config/           # API configuration
├── constants/        # App constants
├── models/          # Data models
├── providers/       # State management
├── screens/         # UI screens
├── services/        # API services
├── theme/           # App theming
├── utils/           # Utility functions
└── widgets/         # Reusable widgets
```

## 🛠️ Technologies Used

- **Flutter**: Cross-platform UI framework
- **Dart**: Programming language
- **Google Gemini AI**: Food analysis and meal planning
- **Provider**: State management
- **SQLite**: Local data storage
- **HTTP**: API communication
- **Camera**: Image capture
- **Charts**: Data visualization

## 🔐 Security

- API keys are stored securely using environment variables
- No hardcoded secrets in source code
- `.env` files are excluded from version control
- HTTPS endpoints for all API calls

## 📱 Screenshots

- **Food Analysis**: Take photos and get instant nutritional analysis
- **Meal Planning**: Generate personalized meal plans based on preferences
- **Analytics**: Track your nutrition trends and meal history
- **Settings**: Customize your dietary preferences and goals

## 🚀 Deployment

### Android
1. Build release APK with API key
2. Sign the APK for production
3. Upload to Google Play Store

### iOS
1. Configure iOS settings in Xcode
2. Build and archive the app
3. Upload to App Store Connect

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues:
1. Check the troubleshooting section
2. Search existing issues
3. Create a new issue with detailed information

## 🔄 Version History

- **v1.0.0**: Initial release with core features
  - Food image analysis
  - Meal planning
  - Analytics dashboard
  - Cross-platform support

## 📞 Contact

- **Developer**: Your Name
- **Email**: your.email@example.com
- **GitHub**: [@yourusername](https://github.com/yourusername)

---

Made with ❤️ using Flutter and Google Gemini AI