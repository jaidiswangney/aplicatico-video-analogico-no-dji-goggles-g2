# Third-party components

Original application code uses the MIT license in LICENSE. Dependencies keep their own licenses.

- **UVCAndroid 1.0.13** by shiyinghan/hansy and contributors: Apache License 2.0. Published as `com.herohan:UVCAndroid:1.0.13`. Repository and corresponding source: https://github.com/shiyinghan/UVCAndroid . Maven source archive: https://repo.maven.apache.org/maven2/com/herohan/UVCAndroid/1.0.13/UVCAndroid-1.0.13-sources.jar . Its code and native libraries have not been modified in this project.
- UVCAndroid incorporates work from **saki4510t/UVCCamera** and native dependencies including **libuvc**, **libusb**, **libjpeg-turbo**, and **libyuv**. Those components retain their upstream notices and licenses. Native source and build files are available in the UVCAndroid repository under `libuvccamera/src/main/jni`. They are dynamically packaged as Android native libraries; this source project permits replacing the dependency/build with rebuilt libraries. See the exact upstream files for the license applicable to each component.
- The complete unmodified UVCAndroid 1.0.13 source archive, including native source and upstream license headers, accompanies this project in `third_party/UVCAndroid-1.0.13-source.zip`, pinned to commit `6018c7f20238832929cf61427427bb7828056260`. License texts are also bundled in the APK under `assets/licenses/`.
- **AndroidX** components: Apache License 2.0, https://android.googlesource.com/platform/frameworks/support/ .
- **Hutool Core 5.8.35** (UVCAndroid transitive dependency): Mulan PSL v2; https://github.com/dromara/hutool .
- **JUnit 4.13.2**, test tooling only: Eclipse Public License 1.0. https://github.com/junit-team/junit4 .
- **Gradle wrapper**: Apache License 2.0; https://github.com/gradle/gradle .
- **USBTV007 protocol/register tables**, Copyright (c) 2013,2016 Lubomir Rintel: used under the permissive redistribution option stated in the file header. The notice is retained in `app/src/main/cpp/utv_regs.h`, `third_party/usbtv-linux-v6.12/LICENSE` and APK assets. Source reference: Linux v6.12 `drivers/media/usb/usbtv/usbtv-video.c`. The app's bounded userspace frame assembler and JNI USB transport are independent implementations, with full source provided. No Arksine GPL Android driver code is included.

No GogglePlayer or GoggleCast application code or FFmpeg binary is bundled. The transport-stream muxer and UPnP client in this project are independent implementations. FFmpeg is only used externally for optional development verification.
