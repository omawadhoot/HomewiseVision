# HomewiseVision

**HomewiseVision** is an augmented reality application for exploring, customizing, and estimating the cost of residential designs before construction begins.

The app uses marker-based AR scanning to place interactive 3D house models in the real world. Users can move through an environment, customize house elements, place furniture, save their history, and calculate an initial construction estimate.

**More Information:** https://homewise-vision-prod.vercel.app/

## Features

- Marker-based augmented reality house visualization
- Free-roam movement around 3D models
- Furniture placement and dragging
- House and model customization
- Real-time construction cost estimation
- Firebase email/password authentication
- User profiles and activity/history through Firebase Firestore
- Password reset support
- Landing, cost, blueprint, about, and history screens

## Technology

- Unity 2022.3.55f1
- C#
- Unity AR/XR Foundation
- Vuforia/QCAR marker assets
- Firebase Authentication
- Firebase Firestore
- TextMesh Pro

## Project Structure

```text
Assets/
├── AR-Targets/                  Marker and target assets
├── Cost-Estimation-Models/      Building prefabs for estimation views
├── House-Models/                3D house and building models
├── Models/                      Additional 3D models
├── Prefabs/                     Reusable Unity prefabs
├── Scenes/                      Application scenes
├── Scripts/                    C# gameplay and application logic
├── StreamingAssets/             Runtime asset bundles and AR data
├── Images/                      Image assets
├── Sprites/                     UI sprites
└── Materials/                   Materials and shaders

ProjectSettings/                 Unity project configuration
QCAR/                            Vuforia/QCAR data
```

## Getting Started

### Prerequisites

- Unity Hub
- Unity Editor **2022.3.55f1**
- Android or iOS device that supports AR and the required AR frameworks
- A Firebase project (for authentication and saved user data)

### Open the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/omawadhoot/HomewiseVision.git
   cd HomewiseVision
   ```

2. Open **Unity Hub**.
3. Select **Add project from disk** and choose the cloned repository folder.
4. Open the project using Unity **2022.3.55f1**.
5. Wait for Unity to import packages and assets.

### Firebase Setup

Firebase Authentication and Firestore are used by the app. If you are creating your own Firebase backend:

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android or iOS app for that project.
3. Enable **Email/Password** authentication.
4. Enable **Cloud Firestore**.
5. Download and place your Firebase configuration files in the project as required by Firebase Unity SDK setup.
6. Ensure your app's package name and Firebase project configuration match.

> Never commit private keys or service credentials that are not intended for public use.

## Running in Unity

1. Open `Assets/Scenes/Authentication.unity` as the first scene.
2. Connect an AR-capable mobile device in Unity's build settings.
3. Switch the platform to **Android** or **iOS**.
4. Configure the required player, XR, camera, and Firebase settings.
5. Build and run the project on the device.

## Application Flow

1. Create an account or sign in.
2. Open the landing page.
3. Select a house or blueprint to view in AR.
4. Scan the configured marker.
5. Move around or inspect the model.
6. Open the customization screen to modify the experience or place furniture.
7. Review the estimated cost based on carpet area and cost per square foot.

## Cost Estimation

The cost calculator currently uses:

```text
Total carpet area = number of slabs × carpet area
Total cost = total carpet area × cost per square foot
```

The result is displayed in Indian rupees (INR). This estimate is intended for early planning and should not replace a professional construction quotation.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make your changes in Unity and commit scene or prefab changes carefully.
4. Open a pull request describing the update.

When submitting Unity changes, include platform details and steps to reproduce or verify the behavior.

## Repository

- GitHub: https://github.com/omawadhoot/HomewiseVision
- Original project: https://github.com/bhargavgajare1479/HomewiseVision

## Note

This repository is a Unity project, not a standalone web application. The linked live demo is separate from the Unity AR build.
