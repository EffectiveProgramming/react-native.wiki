There are 2 main ways to create the project workspace

- create-react-native-app ...
- react-native init ...


# React Native CLI

```
$ react-native init ProjectName
```

- requires iOS and Android tooling
- can include custom written native components
- cannot be converted to Expo only application

# Create React Native App

```
$ create-react-native-app ProjectName
```
- does not require iOS or Android tooling
- limited to components available and included with the Expo app
- ideal for wholly javascript applications that won't have to integrate custom written native components
- can be converted to a standard React Native application

# Running The Application 

`$ npm start`
- Starts the development server so you can open your app in the Expo app on your phone.

`$ npm run ios`
- (Mac only, requires Xcode)
- Starts the development server and loads your app in an iOS simulator.

`$ npm run android`
- (Requires Android build tools)
- Starts the development server and loads your app on a connected Android device or emulator.

`$ npm test`
- Starts the test runner.

`$ npm run eject`
- Removes this tool and copies build dependencies, configuration files and scripts into the app directory. If you do this, you can’t go back!
