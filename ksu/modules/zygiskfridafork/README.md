# ZygiskFridaFork

[Frida](https://frida.re/) is a dynamic instrumentation toolkit for developers, reverse-engineers, and security researchers

[Zygisk](https://github.com/topjohnwu/Magisk) is Magisk's mechanism for running code in Android application processes. Compatible Zygisk implementations can also provide this capability on other root solutions such as KernelSU.

## Introduction

[ZygiskFridaFork](https://github.com/MoRanYue/ZygiskFridaFork/blob/3bc3e7a5d6bcc2cc4bfc045fadbf2a1259cc68c3/README.md) is a fork of [ZygiskFrida](https://github.com/lico-n/ZygiskFrida) and a zygisk module
allowing you to inject frida gadget in Android applications in a
more stealthy way.

- The gadget is not embedded into the APK itself. So APK Integrity/Signature checks will still pass.

- The process is not being ptraced like it is with frida-server. Avoiding ptrace based detection.

- Control about the injection time of the gadget.

- Allows you to load multiple arbitrary libraries into the process.

## How to use the module

### Prerequisites

- Rooted device or emulator

- A Zygisk implementation enabled for your root solution:

- On Magisk, enable the built-in Zygisk.

- On KernelSU, install and enable a Zygisk implementation that supports Zygisk API v5. KernelSU does not provide Zygisk by itself.

### Quick start

- Download the latest Zygisk module ZIP from the [Release Page](https://github.com/MoRanYue/ZygiskFridaFork/releases).

- Transfer the ZIP to your device and install it with your root manager:

- **Magisk:** install the ZIP as a Magisk module.

- **KernelSU:** after enabling a compatible Zygisk implementation, install the ZIP as a KernelSU module.

- Reboot after install

- Create the config file and adjust the package name to your target app (replace `your.target.application` in the commands)

```
adb shell 'su -c cp /data/local/tmp/re.zyg.fri/config.json.example /data/local/tmp/re.zyg.fri/config.json'
adb shell 'su -c sed -i s/com.example.package/your.target.application/ /data/local/tmp/re.zyg.fri/config.json'

```

- Launch your app. It will pause at startup allowing you to attach
f.e. `frida -U -N your.target.application` or `frida -U -n Gadget`

This assumes that you don't have any other frida server running (f.e. by using MagiskFrida).
You can still run it together with frida-server but you would have to configure the gadget
to use a different port.

### Configuration

This module also supports adding a start up delay that can delay injection of the gadget to
avoid checks run at startup time, loading arbitrary libraries and child gating.

Please take a look at the [configuration guide](https://github.com/MoRanYue/ZygiskFridaFork/blob/3bc3e7a5d6bcc2cc4bfc045fadbf2a1259cc68c3/docs/advanced_config.md) for this.

## How to build

- Requirements: JDK 17 or newer and the Android SDK with NDK `28.2.13676358` installed

- Checkout the project

- Run `./gradlew :module:assembleRelease`

- The build magisk module should then be in the `out` directory.

You can also build and install the module to your device directly with `./gradlew :module:flashAndRebootZygiskRelease`

## Caveats

- For emulators this will start the gadget in native realm. This means that you will be able to hook Java but not native functions.

## Credits

- Fork maintained by [MoRanYue](https://github.com/MoRanYue)

- Original project: [https://github.com/lico-n/ZygiskFrida](https://github.com/lico-n/ZygiskFrida)

- Inspired by [https://github.com/Perfare/Zygisk-Il2CppDumper](https://github.com/Perfare/Zygisk-Il2CppDumper)

- [https://github.com/hexhacking/xDL](https://github.com/hexhacking/xDL)
