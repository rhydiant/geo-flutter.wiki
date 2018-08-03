## UI Limitations
Flutter renders its own UI, it doesn't use components provided by iOS/Android SDK's. A couple of limitations arise from this:
* missing UI components, the most natable being [Maps](https://github.com/flutter/flutter/issues/73) and inline [Web views](https://github.com/flutter/flutter/issues/730)
  * we can use plugins to open native maps/ web views, but these are presented in a separate view controller (iOS)/ activity (Android), which may not align with your design requirements
* limited number of Cupertino widgets
  * probably as expected, the Material design components are far more mature that their iOS counterparts
  * this is an issue if you want to build an app that closely conforms to the iOS look and feel
  * also, the current widget implementations aren’t pixel perfect replicas of those provided by the iOS SDK’s
* when the OS updates its UI, the flutter team (or open source community) need to play catchup
  * e.g. when Safe areas were introduced in iOS
* we can’t use the vast array of open source Swift/Java UI components, within the flutter canvas

