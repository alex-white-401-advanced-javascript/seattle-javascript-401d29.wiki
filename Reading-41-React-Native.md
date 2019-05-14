# React Native

## Getting started 
Assuming that you have Node 10+ installed, you can use npm to install the Expo CLI command line utility:
````
npm install -g expo-cli
````

Then run the following commands to create a new React Native project called "AwesomeProject":
````
expo init AwesomeProject

cd AwesomeProject
npm start # you can also use: expo start
````
This will start a development server for you.

## The Basics

* React Native is like React, but it uses native components instead of web components as building blocks.

## Ejecting to ExpoKit
ExpoKit is an Objective-C and Java library that allows you to use the Expo platform and your existing Expo project as part of a larger standard native project -- one that you would normally create using Xcode, Android Studio, or `react-native init`
### What is this for?
If you created an Expo project and you want a way to add custom native modules, this guide will explain how to use ExpoKit for that purpose.
### Should I eject to ExpoKit?
#### You might want to eject if:
* Your Expo project needs a native module that Expo doesn't currently support. We're always expanding the Expo SDK, so we hope this is never the case. But it happens, especially if your app has very specific and uncommon native demands.
#### You should not eject if:
* All you need is to distribute your app in the iTunes Store or Google Play. Expo can build binaries for you in that case. If you eject, we can't automatically build for you anymore.
* You are uncomfortable writing native code. Ejected apps will require you to manage Xcode and Android Studio projects.
* You enjoy the painless React Native upgrades that come with Expo. After your app is ejected, breaking changes in React Native will affect your project differently, and you may need to figure them out for your particular situation.
* You require Expo's push notification services. After ejecting, since Expo no longer manages your push certificates, you'll need to manage your own push notification pipeline.
* You rely on asking for help in the Expo community. In your native Xcode and Android Studio projects, you may encounter questions which are no longer within the realm of Expo.

