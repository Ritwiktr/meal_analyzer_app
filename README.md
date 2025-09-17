# AI-Powered Meal Analyzer & Planner

A Flutter mobile application that leverages Google Gemini AI to analyze meal photos and generate personalized meal plans. This app provides comprehensive nutrition tracking, meal planning, and analytics features with a modern, responsive design.

## 🎯 Features

### 📸 Meal Photo Analysis
- **Camera Integration**: Take photos of your meals using the device camera
- **AI Analysis**: Send images to Google Gemini 2.5 API for intelligent meal analysis
- **Meal Identification**: Display identified meal names and descriptions
- **Nutritional Breakdown**: Show calories, protein, carbs, fat, fiber, and other nutrients
- **Ingredients List**: Display detected ingredients in the meal
- **Save Functionality**: Store analyzed meals for future reference

### 🍽️ Meal Planning Assistant
- **User Preferences**: Input dietary preferences and restrictions
- **Goal Setting**: Set daily calorie targets and macro goals
- **AI Meal Planning**: Use Gemini AI to generate complete daily meal plans
- **Customization**: Specify meal types (breakfast, lunch, dinner, snacks)
- **Nutritional Summary**: Show total daily nutrition for generated plans

### 📊 History & Analytics
- **Meal History**: Display previously analyzed meals
- **Nutrition Tracking**: Show daily/weekly nutrition summaries
- **Progress Visualization**: Charts and graphs showing nutrition trends
- **Responsive Design**: Optimized for mobile, tablet, and desktop screens

## 🎨 Design Features

- **Modern Material Design 3**: Clean, intuitive interface
- **Dark/Light Mode**: Automatic theme switching with user preference
- **Poppins Typography**: Consistent, readable font throughout the app
- **Responsive Layout**: Adapts to different screen sizes
- **Smooth Animations**: Enhanced user experience with fluid transitions
- **Minimalistic Design**: Clean, focused interface

## 🛠️ Technical Stack

### Core Technologies
- **Flutter SDK**: Latest stable version (3.6.1+)
- **Dart**: Modern programming language
- **Material Design 3**: Latest design system

### State Management
- **Provider**: Reactive state management
- **ChangeNotifier**: Efficient UI updates

### API Integration
- **Google Gemini AI**: Advanced AI for meal analysis and planning
- **HTTP Client**: Dio for robust API communication
- **Error Handling**: Comprehensive error management

### Local Storage
- **SQLite**: Local database for meal data persistence
- **SharedPreferences**: User preferences and settings storage

### UI/UX
- **Google Fonts**: Poppins typography
- **FL Chart**: Data visualization and analytics
- **Image Picker**: Camera and gallery integration
- **Responsive Design**: MediaQuery-based responsive layouts

## 📱 Screenshots

### Meal Analysis
- Camera interface for photo capture
- AI-powered meal identification
- Detailed nutritional breakdown
- Ingredients detection and display

### Meal Planning
- User preference settings
- AI-generated meal plans
- Nutritional goal tracking
- Customizable meal types

### Analytics
- Weekly nutrition summaries
- Interactive charts and graphs
- Meal history tracking
- Progress visualization

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.6.1 or higher)
- Dart SDK (3.6.1 or higher)
- Android Studio / VS Code
- Android device or emulator (API level 21+)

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
   
   **Option 1: Environment Variable (Recommended)**
   ```bash
   export GEMINI_API_KEY="your_gemini_api_key_here"
   flutter run
   ```
   
   **Option 2: Build-time Configuration**
   ```bash
   flutter run --dart-define=GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

### API Key Setup

1. **Get Google Gemini API Key**
   - Visit [Google AI Studio](https://makersuite.google.com/)
   - Create a new project
   - Generate an API key
   - Copy the API key

2. **Configure the API Key**
   - Set the `GEMINI_API_KEY` environment variable
   - Or use the build-time configuration method
   - The app will automatically use the secure configuration

## 🏗️ Project Structure

```
lib/
├── config/
│   └── api_config.dart          # Secure API configuration
├── constants/
│   └── api_constants.dart       # API endpoints and constants
├── models/
│   ├── meal_analysis.dart       # Meal analysis data model
│   ├── meal_plan.dart          # Meal plan data model
│   └── *.g.dart                # Generated JSON serialization
├── providers/
│   ├── meal_analysis_provider.dart
│   ├── meal_planning_provider.dart
│   ├── analytics_provider.dart
│   └── theme_provider.dart
├── screens/
│   ├── main_screen.dart         # Main navigation screen
│   ├── meal_analysis_screen.dart
│   ├── meal_planning_screen.dart
│   └── analytics_screen.dart
├── services/
│   ├── gemini_service.dart      # AI API integration
│   └── database_service.dart    # Local database operations
├── theme/
│   └── app_theme.dart          # App theming and styling
├── utils/
│   └── responsive.dart         # Responsive design utilities
├── widgets/
│   ├── meal_analysis_card.dart
│   ├── meal_plan_card.dart
│   ├── nutrition_chart.dart
│   ├── preferences_dialog.dart
│   └── camera_bottom_sheet.dart
└── main.dart                   # App entry point
```

## 🔧 Configuration

### Environment Variables
- `GEMINI_API_KEY`: Your Google Gemini API key

### Build Configuration
The app supports both environment variables and build-time configuration for the API key.

### Database
The app uses SQLite for local data storage. The database is automatically created and managed by the app.

## 📱 Platform Support

- **Android**: API level 21+ (Android 5.0+)
- **iOS**: iOS 11.0+ (planned)
- **Web**: Responsive web support (planned)
- **Desktop**: Windows, macOS, Linux (planned)

## 🎯 Usage

### Analyzing Meals
1. Open the app and navigate to the "Analyze" tab
2. Tap the camera button to take a photo or select from gallery
3. Wait for AI analysis to complete
4. View detailed nutritional information and ingredients
5. Save the analysis for future reference

### Planning Meals
1. Navigate to the "Plan" tab
2. Set your dietary preferences and goals
3. Generate personalized meal plans using AI
4. View nutritional summaries and adjust as needed
5. Save plans for future reference

### Viewing Analytics
1. Go to the "Analytics" tab
2. View weekly nutrition summaries
3. Check progress charts and trends
4. Review recent meal history

## 🔒 Security

- **API Key Protection**: Secure API key management with environment variables
- **Local Data**: All user data stored locally on device
- **No Cloud Storage**: Privacy-focused design
- **Secure Communication**: HTTPS for all API calls

## 🐛 Troubleshooting

### Common Issues

1. **API Key Error**
   - Ensure your Gemini API key is correctly set
   - Check that the API key has proper permissions
   - Verify the key is not expired

2. **Camera Not Working**
   - Check camera permissions in device settings
   - Ensure the app has camera access
   - Try restarting the app

3. **Database Issues**
   - Clear app data and restart
   - Check device storage space
   - Reinstall the app if necessary

### Debug Mode
Run the app in debug mode to see detailed error messages:
```bash
flutter run --debug
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Google Gemini AI for powerful meal analysis capabilities
- Flutter team for the excellent framework
- Material Design team for the design system
- Open source community for various packages

## 📞 Support

For support, email support@mealanalyzer.app or create an issue in the repository.

## 🔮 Future Enhancements

- [ ] Barcode scanning for packaged foods
- [ ] Weekly meal planning
- [ ] Shopping list generation
- [ ] Social sharing of meal plans
- [ ] Offline functionality with sync
- [ ] Custom recipe creation and storage
- [ ] Multi-language support
- [ ] Apple Health integration
- [ ] Wearable device support

---

**Made with ❤️ using Flutter and Google Gemini AI**