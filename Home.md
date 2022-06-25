# Yoroi-Cardano-Wallet-mobile-testing

## Intro: 
we are creating a light client for the Cardano blockchain that is available on [Google Play](https://play.google.com/store/apps/details?id=com.emurgo) store and on [Apple Store](https://apps.apple.com/us/app/emurgos-yoroi-cardano-wallet/id1447326389).
## Requirements: 
The app has two options to log in the app by app PIN and by device biometric data (fingerprint/faceId). The log-in method can be
changed in the application settings.
If a user uses login by device biometric he/she can switch ON the option “Easy transaction confirmation“.
### Additional info: 
The PIN log-in method by default on Android. The biometrics log-in method by default on iOS if there is no biometric on a device
or it is switched off the PIN log-in method is used.
### Tasks: 
Create test cases for log-in functionality.