# [All] Print text on TSP100III

Due to differences in printer capabilities, not all methods in [PrinterBuilder](https://star-m.jp/products/s_print/sdk/react-native-star-io10/manual/en/api-reference/star-xpand-command/printer-builder/index.html) class are available on every printer.
In particular, TSP100III series does not have built-in font data, so it is limited to printing graphically and does not support [actionPrintText()](https://star-m.jp/products/s_print/sdk/react-native-star-io10/manual/en/api-reference/star-xpand-command/printer-builder/action-print-text.html) method.

Instead, it will be needed to build up your document as images and add them to the print job with [actionPrintImage()](https://star-m.jp/products/s_print/sdk/react-native-star-io10/manual/en/api-reference/star-xpand-command/printer-builder/action-print-image.html) method.

Sample code for generating images from text on React Native can be accessed below. This sample is available for iOS and Android platforms.
[example/samples/printing_samples/Sample15_GraphicReceipt.tsx](https://github.com/star-micronics/react-native-star-io10/blob/d2d8fb65e8fcac4f069780284df30d41df4795bd/example/samples/printing_samples/Sample15_GraphicReceipt.tsx)

---

# [All] Expo CLI

**StarXpand SDK for React Native does not support Expo CLI.**
Instead, it is necessary to use React Native CLI.

StarXpand SDK for React Native uses the custom native modules format which can handle native iOS and Android code, but the custom native modules cannot be used with Expo CLI.

[Reference](https://reactnative.dev/docs/0.66/environment-setup)

---

# [All] Integer value of StarIO10ErrorCode

If you need to know the integer value of [StarIO10ErrorCode](https://star-m.jp/products/s_print/sdk/react-native-star-io10/manual/en/api-reference/star-io10-error-code/index.html) for debugging purposes, you can do so by referring to the [source code](https://github.com/star-micronics/react-native-star-io10/blob/42c87e74d5f555bf677a6d80c4cbb7a6c56b4d07/src/StarIO10ErrorCode.ts) of it.

---

# [Android] Error: Cannot access 'body': it is package-private in 'response'

By the specification changed of `OkHttpClient`, the implementation of [StarIO10ValueConverter](https://github.com/star-micronics/react-native-star-io10/blob/master/android/src/main/java/com/stario10module/StarIO10ValueConverter.kt) class has changed between `react-native-star-io10` ver. 1.0.0 and that of ver. 1.1.0 or later.

When using `okhttp` libraries below ver. 4 due to consistency with other libraries and `react-native-star-io10` ver. 1.1.0 or later, you need to change the below section to a method.


If it is used okhttp ver. 3.14.9, the `body` is available as a **method**.
implementation 'com.squareup.okhttp3:okhttp:3.14.9 in build.gradle.

``` Kotlin
// implementation 'com.squareup.okhttp3:okhttp:3.14.9' in build.gradle

val client   = OkHttpClient()
val request  = Request.Builder().url("ANY URL").build()
val response = client.newCall(request).execute()

val newString = response.body?.string()   // Cannot access 'body': it is package-private in 'Response'
val oldString = response.body()?.string() // Work fine
```

If that of ver. 4.0.0 or later, the `body` is available as a **property**.

``` Kotlin
// implementation 'com.squareup.okhttp3:okhttp:4.0.0' in build.gradle

val client   = OkHttpClient()
val request  = Request.Builder().url("ANY URL").build()
val response = client.newCall(request).execute()

val newString = response.body?.string()   // Work fine
val oldString = response.body()?.string() // Using 'body(): ResponseBody()' is an error. moved to val
```

---

# [Windows] Regarding the Discontinuation of Windows (UWP) Support

This module has supported the Windows environment via React Native for Windows.

However, with the release of React Native Windows version 0.82, the legacy "Paper" architecture has been completely removed, making the migration of all apps and modules to the "New Architecture" (Fabric) mandatory. Furthermore, the implementation language for native modules supported by the New Architecture is currently limited to C++; C#, which this module previously utilized, is not supported.

In light of these policy changes by React Native for Windows, and following careful internal deliberation, we have decided to discontinue Windows support for this module. Instead, we are providing a solution that runs on the .NET Framework. The new StarXpand SDK for Windows is available [here](https://github.com/star-micronics/Starlabs-StarXpand-SDK-Windows).