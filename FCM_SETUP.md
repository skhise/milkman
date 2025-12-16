# FCM (Firebase Cloud Messaging) Setup Guide

This guide will help you set up Firebase Cloud Messaging for push notifications in the Milkman app.

## Backend Setup

### 1. Install Firebase Admin SDK

```bash
cd api
npm install firebase-admin
```

### 2. Get Firebase Service Account

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project (or create a new one)
3. Go to Project Settings > Service Accounts
4. Click "Generate new private key"
5. Save the JSON file

### 3. Configure Environment Variable

Add to `api/.env`:

```env
FIREBASE_SERVICE_ACCOUNT='{"type":"service_account","project_id":"...","private_key_id":"...","private_key":"...","client_email":"...","client_id":"...","auth_uri":"...","token_uri":"...","auth_provider_x509_cert_url":"...","client_x509_cert_url":"..."}'
```

Or use a file path (you'll need to modify the code):

```env
FIREBASE_SERVICE_ACCOUNT_PATH=./path/to/service-account-key.json
```

### 4. Run Database Migration

```bash
cd api
npm run migrate
```

This will add `fcm_token` and `fcm_token_updated_at` columns to the `users` table.

## Mobile App Setup

### 1. Install React Native Firebase

```bash
cd milkman
npm install @react-native-firebase/app @react-native-firebase/messaging
```

### 2. Android Setup

1. Download `google-services.json` from Firebase Console
2. Place it in `android/app/google-services.json`
3. Update `android/build.gradle`:
   ```gradle
   buildscript {
     dependencies {
       classpath 'com.google.gms:google-services:4.4.0'
     }
   }
   ```
4. Update `android/app/build.gradle`:
   ```gradle
   apply plugin: 'com.google.gms.google-services'
   ```

### 3. iOS Setup

1. Download `GoogleService-Info.plist` from Firebase Console
2. Place it in `ios/GoogleService-Info.plist`
3. Update `ios/Podfile`:
   ```ruby
   pod 'Firebase/Messaging'
   ```
4. Run:
   ```bash
   cd ios
   pod install
   ```

### 4. Initialize FCM in App

Update `milkman/src/utils/fcmSetup.ts` to uncomment the FCM initialization code, or integrate it directly in your `App.tsx` or after user login.

Example usage in `App.tsx`:

```typescript
import { initializeFCM } from './utils/fcmSetup';
import { useAuth } from './context/AuthContext';

// After user logs in:
useEffect(() => {
  if (user?.id) {
    initializeFCM(user.id);
  }
}, [user?.id]);
```

## Testing

1. **Backend**: Check logs for "Firebase Admin initialized successfully"
2. **Mobile**: Check that FCM token is registered in the database
3. **Send Test Notification**: Use the `/notifications` POST endpoint to send a test notification

## API Endpoints

- `GET /notifications/:userId` - List notifications
- `GET /notifications/:userId/unread-count` - Get unread count
- `POST /notifications/:userId/read/:notificationId` - Mark as read
- `POST /notifications/:userId/read-all` - Mark all as read
- `POST /notifications/:userId/fcm-token` - Update FCM token
- `POST /notifications` - Send notification (admin/seller only)

## Notes

- FCM tokens are automatically refreshed when they change
- Notifications are saved to the database even if FCM fails
- The notification screen shows all notifications with read/unread status
- Unread notifications are highlighted with a blue border and dot indicator

