# Plotme Backend

This folder contains the FastAPI backend for the Plotme event listing app.

## Firebase Authentication Integration

- Place your Firebase service account JSON in the backend directory (default: `firebase_service_account.json`).
- Or set the environment variable `FIREBASE_CREDENTIALS_PATH` to the path of your service account file.
- The backend verifies Firebase ID tokens sent from the frontend for authentication. 

Absolutely! Here’s a step-by-step guide for enabling Firebase Auth (Google Sign-In, Email/Password, Phone) with your own developer account, followed by the Flutter integration steps.

---

## 1. Enable Firebase Auth in Your Developer Account

### A. Create a Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/).
2. Click **Add project** and follow the prompts (name, analytics, etc).

### B. Register Your App(s)
- For Android:  
  1. Click **Add app** > **Android**.
  2. Enter your app’s package name (e.g., `com.example.plotme`).
  3. Download the `google-services.json` file when prompted.
- For iOS:  
  1. Click **Add app** > **iOS**.
  2. Enter your iOS bundle ID.
  3. Download the `GoogleService-Info.plist` file.
- For Web:  
  1. Click **Add app** > **Web**.
  2. Register and copy the config snippet.

### C. Enable Authentication Providers
1. In the Firebase Console, go to **Build > Authentication**.
2. Click **Get started**.
3. Under **Sign-in method**, enable:
   - **Google** (configure consent screen if prompted)
   - **Email/Password**
   - **Phone** (set up phone numbers for testing if needed)

### D. Download/Copy Config Files
- For Android: Place `google-services.json` in `android/app/`.
- For iOS: Place `GoogleService-Info.plist` in `ios/Runner/`.
- For Web: You’ll use the config snippet in your Flutter project.

---

## 2. Flutter Integration Steps

### A. Add Firebase Dependencies to `pubspec.yaml`
```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^2.24.2
  firebase_auth: ^4.16.0
  google_sign_in: ^6.2.1
  # Optionally for phone/email: no extra package needed, just use firebase_auth
```

### B. Generate `firebase_options.dart`
1. Install the Firebase CLI:  
   ```sh
   dart pub global activate flutterfire_cli
   ```
2. Configure your project:  
   ```sh
   flutterfire configure
   ```
   - This will generate `lib/firebase_options.dart` with your project’s config.

### C. Initialize Firebase in `main.dart`
```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const PlotmeApp());
}
```

### D. Implement Google Sign-In (and Email/Phone if desired)
- Use `firebase_auth` and `google_sign_in` to sign in and get the ID token:
```dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:google_sign_in/google_sign_in.dart';

Future<String?> signInWithGoogle() async {
  final GoogleSignInAccount? googleUser = await GoogleSignIn().signIn();
  if (googleUser == null) return null;
  final GoogleSignInAuthentication googleAuth = await googleUser.authentication;
  final credential = GoogleAuthProvider.credential(
    accessToken: googleAuth.accessToken,
    idToken: googleAuth.idToken,
  );
  final userCredential = await FirebaseAuth.instance.signInWithCredential(credential);
  return await userCredential.user?.getIdToken();
}
```
- For Email/Password and Phone, use `FirebaseAuth.instance.signInWithEmailAndPassword` and `signInWithPhoneNumber`.

### E. Send the ID Token to Your Backend
- After login/signup, call your backend endpoint:
```dart
import 'package:http/http.dart' as http;

Future<void> sendIdTokenToBackend(String idToken) async {
  final response = await http.post(
    Uri.parse('http://localhost:8000/auth/login'),
    headers: {'Content-Type': 'application/json'},
    body: '{"id_token": "$idToken"}',
  );
  // Handle response...
}
```

---

## Summary

1. **Set up Firebase project and enable Auth providers.**
2. **Download config files and add to your Flutter project.**
3. **Add dependencies, generate `firebase_options.dart`, and initialize Firebase.**
4. **Implement sign-in and send the ID token to your backend.**

---

**Ready to proceed with the Flutter code changes for this integration?**  
Let me know if you want to start with Google Sign-In only, or include Email/Phone as well! 

---

**To resolve this, please do the following manually:**

1. **Create the file:**  
   Open a terminal and run:
   ```sh
   echo "FIREBASE_CREDENTIALS_PATH=../plotme-b54f1-firebase-adminsdk-fbsvc-e8794e9941.json" > backend/.env
   ```

   Or, open `backend/.env` in your editor and add:
   ```
   FIREBASE_CREDENTIALS_PATH=../plotme-b54f1-firebase-adminsdk-fbsvc-e8794e9941.json
   ```

2. **Re-run Docker Compose:**  
   From your project root, run:
   ```sh
   docker-compose up --build
   ```

---

Once you do this, your backend will have the required environment variable and Docker Compose will run without the missing `.env` error.

Let me know when this is done or if you need help with the next step (database setup, migrations, or testing)! # plo
