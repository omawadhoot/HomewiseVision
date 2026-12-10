# HomewiseVision

```[![Live Demo](https://img.shields.io/badge/Live_Demo-View_Application-blue)](https://homewise-vision-prod.vercel.app/)```

**HomewiseVision** is an augmented reality application designed to help users visualize, configure, and evaluate residential building concepts before construction begins.

The application uses marker-based augmented reality to place interactive 3D house models in the physical environment. Users can navigate around the models, customize architectural elements, arrange furniture, estimate construction costs, and retain account activity and history through Firebase.

## Overview

HomewiseVision provides an accessible digital environment for early-stage home planning. By combining 3D visualization, marker-based scanning, and real-time cost estimation, the application enables users to explore design decisions and assess spatial arrangements before committing to physical construction.

**More information:** https://homewise-vision-prod.vercel.app/

## Key Features

- Marker-based augmented reality visualization for 3D house models
- Interactive movement and inspection from multiple viewpoints
- Drag-and-drop furniture placement
- Customization of house models and architectural elements
- Real-time construction cost estimation
- Firebase email/password authentication
- User profiles and activity history stored in Cloud Firestore
- Password recovery support
- Dedicated landing, cost estimation, blueprint, about, and history screens

## Technology Stack

- **Engine:** Unity 2022.3.55f1
- **Programming Language:** C#
- **AR Framework:** Unity XR Foundation
- **Marker Tracking:** Vuforia/QCAR
- **Authentication:** Firebase Authentication
- **Database:** Cloud Firestore
- **User Interface:** Unity UI with TextMesh Pro
- **3D Assets:** Prefabs, house models, materials, and shaders

## Project Structure

```text
Assets/
├── AR-Targets/                  Marker and target assets
├── Cost-Estimation-Models/      Building prefabs used for estimation views
├── House-Models/                3D house and building models
├── Models/                      Additional 3D models
├── Prefabs/                     Reusable Unity prefabs
├── Scenes/                      Application scenes
├── Scripts/                     C# gameplay and application logic
├── StreamingAssets/             Runtime assets and AR data
├── Images/                      Image assets
├── Sprites/                     UI sprites
└── Materials/                   Materials and shaders

ProjectSettings/                  Unity project configuration
QCAR/                             Vuforia/QCAR data
```

## Getting Started

### Prerequisites

- Unity Hub
- Unity Editor **2022.3.55f1**
- An Android or iOS device that supports AR and the required platform frameworks
- A Firebase project for authentication and persistent user data

### Open the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/omawadhoot/HomewiseVision.git
   cd HomewiseVision
   ```

2. Open Unity Hub.
3. Select **Add project from disk** and choose the cloned repository folder.
4. Open the project with Unity **2022.3.55f1**.
5. Allow Unity to import all required packages and assets.

### Firebase Configuration

Firebase Authentication and Cloud Firestore provide account and data services for the application. To configure a new backend:

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register an Android or iOS application in the Firebase project.
3. Enable **Email/Password** authentication.
4. Enable **Cloud Firestore**.
5. Download the appropriate Firebase configuration files and place them in the project according to the Firebase Unity SDK setup.
6. Verify that the application package name matches the registered Firebase application.

> Never commit private keys or service credentials unless they are intended for public use and properly secured.

## Running the Application

1. Open `Assets/Scenes/Authentication.unity` as the initial scene.
2. Connect an AR-capable mobile device.
3. Open **Build Settings** and switch the target platform to **Android** or **iOS**.
4. Configure the required player, XR, camera, and Firebase settings.
5. Build and run the project on the device.

## Application Workflow

1. Create an account or sign in.
2. Open the landing page.
3. Select a house model or blueprint.
4. Scan the configured marker.
5. Navigate around or inspect the 3D model.
6. Open the customization interface to modify elements or place furniture.
7. Review the estimated cost based on carpet area and cost per square foot.

## Cost Estimation

The cost calculator currently applies the following formulas:

```text
Total carpet area = number of slabs × carpet area
Total cost = total carpet area × cost per square foot
```

The result is displayed in Indian rupees (INR). This estimate is intended for early planning and should not replace a professional construction quotation.

## Contributing

Contributions that improve functionality, usability, documentation, or AR support are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Implement and test your changes carefully, with particular attention to Unity scenes and prefabs.
4. Open a pull request containing a clear description of the update.

When submitting Unity changes, include the target platform and detailed steps to reproduce or verify the behavior.

## Related Repositories

- [Current repository](https://github.com/omawadhoot/HomewiseVision)
- [Original project](https://github.com/bhargavgajare1479/HomewiseVision)

## Important Note

This repository contains a Unity application rather than a standalone web application. The linked live demo is separate from the native Unity AR build.
