There are 2 main ways to create the project workspace

- create-react-native-app ...
- react-native init ...

### Create React Native App

```
$ create-react-native-app ProjectName
```
- does not require iOS or Android tooling
- limited to components available and included with the Expo app
- ideal for wholly javascript applications that won't have to integrate custom written native components
- can be converted to a standard React Native application

### React Native CLI

```
$ react-native init ProjectName
```

- requires iOS and Android tooling
- can include custom written native components
- cannot be converted to Expo only application
