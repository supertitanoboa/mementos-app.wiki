Mementos utilizes the <a href="http://ionicframework.com/">Ionic framework</a> & <a href="http://cordova.apache.org/">Apache Cordova</a> to build a native iOS application using Javascript, HTML, and CSS.

This wiki details the steps necessary to setup your environment to build and deploy the Mementos application to iOS.

## iOS Developer Program Setup

The following blog posts provide step-by-step tutorials on how to set up an iOS development environment.  You will need to be enrolled in the <a href="https://developer.apple.com/programs/ios/">iOS Developer Program</a> in order to build the Mementos iOS application.

The first half of this <a href="http://www.pubnub.com/blog/converting-your-javascript-app-to-an-ios-app-w-phonegap/">blog post</a> helps with:

* iOS developer program registration
* iOS developer device registration
* iOS developer certifications
* Downloading and setting up Xcode

This <a href="http://blogs.telerik.com/appbuilder/posts/13-10-23/how-to-create-an-app-id-for-your-ios-app">blog post</a> helps with:

* iOS developer Application IDs

## Building and Deploying to iOS:

After setting up your iOS development environment, you can now deploy the Mementos application to iOS.

First you need to compile the Javascript, HTML, and CSS into native iOS application code.

From within the root directory:

```sh
npm install
bower install
```

From within the client directory:

```sh
ionic add platform ios
cordova platform add ios
ionic build ios
```

After these tasks have been performed, the second half of this <a href="http://www.pubnub.com/blog/converting-your-javascript-app-to-an-ios-app-w-phonegap/">blog post</a> helps with:

* Deploying the application to iOS through Xcode