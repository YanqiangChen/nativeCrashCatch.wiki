# 通过编译BreakPad实现native Crash的监控，生成dump文件。
## 1.什么是breakpad:
breakpad是google提供的跨平台的崩溃捕获，分析工具。
https://github.com/google/breakpad
## 2.breakpad的监控原理：
通过注册linux进程异常信号处理函数，当异常产生时，执行对应的函数进行异常的捕获。
## 3.breakpad编译
这里使用cmake进行编译

1.首先创建个nativec++工程

2.copy break项目目录下的src目录的文件到我们创建的工程breakpad目录下

<img width="536" alt="image" src="https://user-images.githubusercontent.com/18739805/210173222-4dd16651-b09e-4473-946d-7b5ca016ed21.png">


3.参考breakpad android google_breakpad目录下的mk文件，配置工程的CMakeLists.txt文件（详细看下项目）

4.编译过程中出现了thrid_party/lss/linux_syscall_support.h找不到的情况，可以从https://chromium.googlesource.com/external/linux-syscall-support/+/refs/heads/master 下载，copy到对应的目录（breakpad/DEPS文件有对应的依赖url）

## 3.breakpad使用
1.breakpad/android/sample_app/jni/test_breakpad.cpp文件详细使用步骤，项目nativecrash.cpp也演示了使用步骤（详细参考项目）
google_breakpad::MinidumpDescriptor descriptor(path);   //patch传入生成dump文件的目录
static google_breakpad::ExceptionHandler eh(descriptor, NULL, DumpCallback,NULL, true, -1);   //传入对应的回调

2.测试代码
volatile int* a = reinterpret_cast<volatile int*>(NULL);
    *a = 1;  生产一个报错

3.此时会在nativecrash目录下生成对应的dump文件

<img width="322" alt="image" src="https://user-images.githubusercontent.com/18739805/211181944-27727765-84da-416b-8c34-2af8d174f362.png">


## 4.dump文件的解析

Android studo安装目录自带了一份minidump_stackwalk自带的minidump_stackwalk可以在mac上直接运行 解析dmp文件
/Applications/Android Studio.app/Contents/bin/lldb/bin/minidump_stackwalk
或者/Applications/Android\ Studio.app/Contents/plugins/android-ndk/resources/lldb/bin/minidump_stackwalk 


minidump_stackwalk aaa.dmp > crash.txt
输出文件显示崩溃日志信息，根据日志的寄存器地址信息，有符合信息的so，使用工具 /Users/chenyanqiang/Library/Android/sdk/ndk/21.4.7075529/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-addr2line把寄存器地址转换为对应的符号


arm-linux-androideabi-addr2line -C -f -e SOPATH Address


-C -f           //打印错误行数所在的函数名称
  -e                //打印错误地址的对应路径及行数
  SOPATH       //so库路径 
  Address       //需要转换的堆栈错误信息地址，可以添加多个，但是中间要用空格隔开









