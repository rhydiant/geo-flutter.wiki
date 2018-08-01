# iOS
Get a list of available simualtors:

    $ xcrun simctl list | grep iPhone\ 8
    iPhone 8 (7DE38F7F-E661-4819-94CC-4E4888EE8DC4) (Shutdown)
    iPhone 8 (11.2) (A85C1B33-DEF1-4617-88DC-DE79D2B340D0) (Shutdown)
    ...

Choose a simulator and boot:

    $ xcrun simctl boot DB1A362F-3501-41A5-888F-6AD472333046

Open the simulator app:

    $ open -a simulator

# Android
Add android sdk tools to your path:

    # android
    export ANDROID_HOME=/Users/[user]/Library/Android
    export PATH=$ANDROID_HOME/sdk/tools:$ANDROID_HOME/sdk/platform-tools/:$PATH

List available emulators:

    $ emulator -list-avds
    Pixel_API_26

Launch an emulator:

    $ emulator -avd Pixel_API_26

See [emulator command-line docs](https://developer.android.com/studio/run/emulator-commandline)

**NOTE:-** if you get the following error:

    $ emulator -avd Pixel_API_26
    [140735953220544]:ERROR:./android/qt/qt_setup.cpp:28:Qt library not found at ../emulator/lib64/qt/lib
    Could not launch '../emulator/qemu/darwin-x86_64/qemu-system-i386': No such file or directory

Try launching from the tools directory, directly;

    cd $(dirname $(which emulator)) && ./emulator -avd Pixel_API_26