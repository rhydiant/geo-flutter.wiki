# iOS Build Error - The 'Pods-Runner' target has transitive dependencies that include static binaries
* creating a flutter project with `--ios-language swift` (objective-c projects work fine)
* workaround; comment `use_frameworks!` in `ios/Podfile`
* https://github.com/flutter/flutter/issues/14161
* https://github.com/apptreesoftware/flutter_google_map_view/issues/82