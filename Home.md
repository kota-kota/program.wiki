# AddressSanitizer
1. build.gradleを変更する。

    ・cppFlagsに、"-g -fsanitize=address -fno-omit-frame-pointer"を追記。

    ```
    externalNativeBuild {
        cmake {
            cppFlags "-std=c++11 -g -fsanitize=address -fno-omit-frame-pointer"
        }
    }
    ```
1. AddressSanitizerの共有ライブラリをプロジェクトにコピーする。

    ```
    コピー先
        app/src/main/jniLibs/...
            x86/libclang_rt.asan-x86_64-android.so
            x86_64/libclang_rt.asan-x86_64-android.so
            armeabi-v7a/
            arm64-v8a/libclang_rt.asan-aarch64-android.so

    コピー元
        <SDKパス>\ndk-bundle\toolchains\llvm\prebuilt\windows-x86_64\lib64\clang\6.0.2\lib\linux
    ```