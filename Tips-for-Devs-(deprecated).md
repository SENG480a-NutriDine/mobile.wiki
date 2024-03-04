# Architecture
NutriDine is built using React Native, Typescript, and Firebase BaaS, and it is available on Web, iOS and Android devices.

## Accounts
- [Firebase Console](https://console.firebase.google.com/project/nutridine/overview): 
  - For backend services. View Data, modify data, adjust DB settings
  - You must be on the NutriDine dev team to view. Login in with the email, please.
- [Expo](https://expo.dev/accounts/startupprogramming2024)
  - For builds and deploys. 
  - Login with credentials shared in slack
- [Figma](https://www.figma.com/file/XpjvIXe2ayLp133RbAH30Q/NutriDine?type=design&node-id=0-1&mode=design&t=uEXPlUQ5kvko7Ar8-0)
  - For mockups and theme assets
- [Google Drive](https://drive.google.com/drive/folders/1nRabmRnCpPbu4vAxlvexlqEzcribJUxO)
  - For docs, presentations, and hour logging



## Getting Started
To see the app running, you need to set up an emulator or simulator. Below are my findings from the Expo setup procedure.

1. Download Expo Go on your mobile device. https://expo.dev/client
2. Checkout the Expo requirements for your machine. https://docs.expo.dev/get-started/installation/#requirements
3. You might want to install the Expo Tools VSCode extension. https://marketplace.visualstudio.com/items?itemName=expo.vscode-expo-tools
4. Run `npx expo start` (might need `--tunnel`) inside `/app` to start a dev server, then scan the generated QR code with the Expo Go mobile app.
   - You might need to first run ` npx expo prebuild`.
   - Windows users need to set an env variable path (C:\Users\\{username}\AppData\Local\Android\Sdk\platform-tools) to get the emulator to work
   - There are many options for simulators/emulators - I found this step tricky.. Good luck!

# Quick commands
| Command | Description |
|----|----|
|`npm expo start` | run the dev server|
|`npx expo run:ios` (or `android`) |to build on your simulator and test the dev build |

