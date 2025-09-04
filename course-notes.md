# React Native: The Big Picture Course Notes

## Overview
- Javascript + React --> Native IOS and Android app

## What is React Native
### Prerequisites
- JavaScript
- React
- React Native: Built using both JavaScript and React
- JSX (JavaScript expressions): Preprocessor step that adds XML syntax to JavaScript. React Native returns .jsx

### What is React Native?
- Written in JavaScript entirely
- One codebase for both IOS and Andriod apps
- Builts native IOS and native Android apps

### React Native Code
- React uses web components; whereas React Native uses native mobile components
```javascript
import {StyleSheet, Text, View} from "react-native";

export default function App() {
	return (
		<View style={styles.container}>
			<Text>React Native uses the React library</Text>
			<Text>Use native components like 'View' and 'Text', instead of web developments like 'div' and 'span'</Text>
		</View>
	);
}
```
	-  Instead of spans/divs --> Use Texts/Views
```javascript
import (StyleSheet) from "react-native";

const styles =
StyleSheet.create({
	container: {
		flex: 1,
		backgroundColor: '#fff',
		alignItems: 'center',
		justifyContent: 'center',
	},
});
```
	- No CSS needed and JavaScript is used for styling
	- Use flexbox for layout
	- Platform-specific styling available for IOS and Android

### Components in React Native
- **Components** represent small pieces of code that are organized together
	- Core Components: Come with the react-native package (View, Text, Image, Scrollview, Flatlist, etc.)
	- Community Components: Third-party
	- Custom Native Components

### Running a React Native Application
- Terminal
	- Code: npx create-expo-app MyFirstApp
- Run Emulator: npm run start

### Native Apps vs. React Native
| Native Apps | React Native |
| :---------- | :----------- |
|Objective-C/Swift for IOS and Java/Kotlin for Android| JavaScript using React for both IOS and Android|
|Multiple code bases and multiple teams to support IOS and Android|One codebase and one team for both IOS and Android|
|Time consuming deveopment across multiple code bases|Faster development with one codebase to maintain|
|High performance in native apps built for IOS/Android|Lower performance compared to native apps|

## Why React Native?
- Code in JavaScript (most popular)
- Uses React (most popular web framework)
	- Component-based architecture
	- Ease of Testing: Jest, React testing, Detox testing
	- Code Sharing
		- react-native-web library to share code across mobile and web
- Building React Native Apps
	- React Native CLI
	- Expo: Ecosystem of tools to develop, review, and deploy React Native apps
- Developer Experience
	- Over the Air (OTA) updates with Expo
		- Release hotfixes without going through App Store approval

## Why Not React Native
- Limited Components Out-of-the-box
	- Relies on third party libraries
	- Routing and other core SDKs are not in-built
- Performance Concerns
	- Slower than native apps
	- Not ideal for advanced graphics and complex animations
	- Availability of new JS engine - Hermes to boost performance
- Learning Curve
	- React, JavaScript, JSX, and CSS
	- Android knowledge (Kotlin, Android Studio)
	- IOS knowledge (Switch, Xcode)
	- Expo allows you to only use JS and React and there is no native coding or tooling necessary

## React Native Ecosystem
### Expo and Ignite
- Expo - Features
	- Push notifications, File system, Location, Camera (face detection / barcode scanning), Native graphics, Push OTA updates, etc.
- Ignite
	- Pattern library, API testing, Themes

### Testing
- **Unit Testing**: Testing smallest units of code (functions)
	- Jest
		- Written in JavaScript
		- Supports snapshot testing
			- Takes screenshot of previous image
			- Compare with reference image from the test
			- Pass if images are same, fail otherwise
- **Component Testing**:
	- JS tests running in node.js environment
	- Tests React Native component code
	- Does not test platform specific IOS or Android code
	- Library: **React Native Testing Library**
- **End-to-end Testing**
	- Emulates a user testing experience
	- Automated UI tests
	- Written in JavaScript
	- Libarires: Detox, Appium, and Maestro

### Push Notifications
- Services: Expo, OneSignal, Firebase Cloud Messaging, AWS Amplify

### Third-Party Libraries
- Accessing the Camera
	- Library: **React Native Vision Camera**
		- Photo/Video capture
		- Supports IOS and Android
- Biometic authentication to secure apps
	- Library: Expo LocalAuthentication
		- Allows to use Biometric Prompt, FaceID/TouchID, to authenticate user with a fingerprint or face scan
- Routing and Navigation
	- Library: React Navigation

### Deployments
- Over the Air (OTA) Updates: Bypass App Store/Google Playstore, while releasing and update
- Visual Studio App Center
	- Automate your built, test, and release pipeline
	- Find bugs on any device before release (Test app on any hosted device)
	- Promote validated builds to app stores
- Fastlane
	- Automated App Store deployments (tons of hours saved)
- Beta testing is important before submiting app to the store. Leverage tools for increased quality and testing
