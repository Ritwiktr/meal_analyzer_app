# API Setup Guide

## Google Gemini AI API Configuration

This guide will help you set up the Google Gemini AI API for the Meal Analyzer app.

### Step 1: Get Google AI Studio Account

1. Visit [Google AI Studio](https://makersuite.google.com/)
2. Sign in with your Google account
3. Accept the terms of service

### Step 2: Create API Key

1. In Google AI Studio, navigate to "Get API Key"
2. Click "Create API Key"
3. Choose your Google Cloud project or create a new one
4. Copy the generated API key

### Step 3: Configure API Key in App

**Option 1: Direct Configuration (Current Setup)**
The API key is already configured in `lib/constants/api_constants.dart`:
```dart

```

**Option 2: Environment Variables (Recommended for Production)**
1. Create a `.env` file in the project root:
```env
GEMINI_API_KEY=your_api_key_here
```

2. Add `flutter_dotenv` to your dependencies:
```yaml
dependencies:
  flutter_dotenv: ^5.1.0
```

3. Update `api_constants.dart`:
```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

class ApiConstants {
  static String get geminiApiKey => dotenv.env['GEMINI_API_KEY'] ?? '';
  // ... other constants
}
```

4. Load the environment in `main.dart`:
```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

void main() async {
  await dotenv.load(fileName: ".env");
  runApp(const MealAnalyzerApp());
}
```

### Step 4: Test API Connection

1. Run the app: `flutter run`
2. Navigate to the "Analyze" tab
3. Take a photo of a meal
4. Check if the analysis completes successfully

### API Usage Limits

- **Free Tier**: 15 requests per minute
- **Paid Tier**: Higher limits available
- **Rate Limiting**: The app includes basic error handling for rate limits

### Troubleshooting

**Common Issues:**

1. **API Key Invalid**
   - Verify the key is correct
   - Check if the key has proper permissions
   - Ensure no extra spaces or characters

2. **Rate Limit Exceeded**
   - Wait a few minutes before trying again
   - Consider upgrading to a paid plan

3. **Network Errors**
   - Check internet connection
   - Verify API endpoint is accessible
   - Check firewall settings

**Error Messages:**
- `Failed to analyze meal: 401` - Invalid API key
- `Failed to analyze meal: 429` - Rate limit exceeded
- `Failed to analyze meal: 500` - Server error

### Security Best Practices

1. **Never commit API keys to version control**
2. **Use environment variables for production**
3. **Implement API key rotation**
4. **Monitor API usage and costs**
5. **Use HTTPS for all API calls**

### Cost Management

- Monitor your API usage in Google AI Studio
- Set up billing alerts
- Consider implementing caching to reduce API calls
- Use batch processing when possible

### Support

For API-related issues:
- Check [Google AI Documentation](https://ai.google.dev/docs)
- Visit [Google AI Studio Support](https://support.google.com/aistudio)
- Review the app's error handling in `lib/services/gemini_service.dart`
