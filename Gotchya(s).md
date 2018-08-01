# iOS Build Error - The 'Pods-Runner' target has transitive dependencies that include static binaries
* creating a flutter project with `--ios-language swift` (objective-c projects work fine)
* workaround; comment `use_frameworks!` in `ios/Podfile`
* https://github.com/flutter/flutter/issues/14161
* https://github.com/apptreesoftware/flutter_google_map_view/issues/82

# Error 0xe8000022: The service is invalid. AMDeviceStartService(device, CFSTR("com.apple.debugserver"), &gdbfd, NULL) Could not install build/ios/iphoneos/Runner.app on ...
* when first running on a device
* installs but won't connect with the debugger, can launch without debugging