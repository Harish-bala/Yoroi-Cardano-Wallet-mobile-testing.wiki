# Install Yoroi-Cardano-Wallet 
Install Yoroi-Cardano-Wallet app available on [Google Play](https://play.google.com/store/apps/details?id=com.emurgo) for Android and 
[Apple Store](https://apps.apple.com/us/app/emurgos-yoroi-cardano-wallet/id1447326389) for ios Devices.

# Test Cases for login functionality
App should be installed without any errors on the mobile device.

## Default Login Test case 
1. Default login method for any device should be by device biometric data.
2. And biometric data will be either fingerprint or faceId as same as device biometric data.

### Fingerprint
1. If device login is fingerprint biomertic, on launch of Yoroi-Cardano-Wallet "Authorize with your biometrics" option should display on screen.
1. on sucessesful fingerprint authorization "My Wallet" should open on screen.
1. If fingerprint does not maches by any chance "No Match" error should display on Authorization popup window.

### FaceId
1. If device login is faceid biomertic, on launch of Yoroi-Cardano-Wallet on successfull Authorization"My Wallet" should open on screen.
1. If face biometrics does not maches by any chance "Face Not Matching" error should display on screen.

## No Biometric on Device
if there is no biometric on a device or it is switched off, then the PIN log-in method should be enabled.

## Change Login Method Test case
The log-in method can be changed in the application settings.
After sucessfull login user should be able to change default login method to PIN login method.

### Disable signin with your biometrics
1. on clicking settings "WALLET" and "APPLICATION" options should display on top of the screen.
1. Select "APPLICATION" tab, Applicaion page should load without any error
1. Under "Security", "Cange PIN" and "Signin with your biometrics" should be displayed
1. By default "Signin with your biometrics" should be enabled.

### SET PIN
1. To change login method disable "Signin with your biometrics" 
1. To disable, Biometrics Authorization should popup
1. After sucessful Authorization, Set PIN screen should display
1. ON Set PIN screen "Enter the PIN" should display
1. Should able to Set new login PIN and 
1. login Method should be changed to PIN Method from Device biometrics

