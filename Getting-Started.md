## iOS SDK ##

##Getting Started Guide

### Introduction to the QWASI iOS SDK
Building an Application using the QWASI iOS SDK (PushKit.framework) requires several steps prior to coding. This document assumes all Apple iOS Developer accounts have been setup and established. We will guide you through:

*  Preparing the [iOS App ID](#creating-and-configuring-your-ios-app-id)

*  Creating the <a href='cert-hash' class='_same'>APNs Push Certificates</a> for Development and Production.

*  Creating the <a href='profile-hash' class='_same'>iOS Provisioning Profile</a>.

The next document will assist you in configuring your App and ensuring it has been initialized in Xcode and is ready for integration with the QWASI iOS SDK.  This document will provide the reader with a guide to the creation of a proper iOS provisioning profile, the setting of their application in the QWASI Developer Dashboard and the setting up of Xcode.

### Requirements

Knowledge of programming languages, the iOS SDK and an account with iOS developer access is required.

*  Apple: [https://developer.apple.com/programs/ios/](https://developer.apple.com/programs/ios/)

*  Xcode 5.1+

*  iOS 7.1+

###	Creating and Configuring your iOS App ID

> **_Please Note: If you have already provisioned an application, this section can be skipped._**

1. Open a browser to [https://developer.apple.com](https://developer.apple.com/membercenter) and login with a valid iOS Developer Account.

2. Follow the _Certificates, Identifiers, and Profiles_ link in **Developer Program Resources** section.<br><br> ![Developer Program Resources](images/iOSSDK/AppID_2.png)
