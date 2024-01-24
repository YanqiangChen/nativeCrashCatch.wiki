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

`
<img width="724" alt="image" src="https://github.com/YanqiangChen/nativeCrashCatch/assets/18739805/74961982-ddf9-452e-896d-a058f518066b">
`
minidump_stackwalk aaa.dmp > crash.txt
输出文件显示崩溃日志信息，根据日志的寄存器地址信息，有符合信息的so，使用工具 /Users/chenyanqiang/Library/Android/sdk/ndk/21.4.7075529/toolchains/aarch64-linux-android-4.9/prebuilt/darwin-x86_64/bin/aarch64-linux-android-addr2line把寄存器地址转换为对应的符号
`Operating system: Android
                  0.0.0 Linux 4.14.116 #1 SMP PREEMPT Mon Apr 17 12:57:46 CST 2023 aarch64
CPU: arm64
     8 CPUs

Crash reason:  SIGSEGV
Crash address: 0x0
Process uptime: not available

Thread 0 (crashed)
 0  libnativecrash.so + 0x27d24
     x0 = 0x0000007d612f3980    x1 = 0x0000007fc8bf4544
     x2 = 0x0000007d612108b0    x3 = 0x0000007de6cf9020
     x4 = 0x0000000000000004    x5 = 0x0000007de695147e
     x6 = 0x0000007fc8bf47a0    x7 = 0x0000007d61210800
     x8 = 0x0000000000000000    x9 = 0x0000000000000001
    x10 = 0x0000000000430000   x11 = 0x0000007d611ce000
    x12 = 0x0000007de4daf740   x13 = 0x7b685b6d331e28ef
    x14 = 0x0000000000000006   x15 = 0xffffffffffffffff
    x16 = 0x0000007cf3ecbd08   x17 = 0x0000007de4b65f80
    x18 = 0x0000007de7340000   x19 = 0x0000007d61210800
    x20 = 0x0000000000000000   x21 = 0x0000007d61210800
    x22 = 0x0000007fc8bf47b0   x23 = 0x0000007de695147b
    x24 = 0x0000000000000000   x25 = 0x0000007de6cf9020
    x26 = 0x0000007d612108b0   x27 = 0x0000000000000000
    x28 = 0x0000007fc8bf4540    fp = 0x0000007fc8bf4540
     lr = 0x0000007d60d15354    sp = 0x0000007fc8bf4500
     pc = 0x0000007cf3ecbd24
    Found by: given as instruction pointer in context
 1  libart.so + 0x151350
     fp = 0x19ee496000000001    lr = 0x6572622f65686361
     sp = 0x0000007fc8bf4550    pc = 0x0000007d60d15354
    Found by: previous frame's frame pointer`

arm-linux-androideabi-addr2line -C -f -e SOPATH Address


-C -f           //打印错误行数所在的函数名称
  -e                //打印错误地址的对应路径及行数
  SOPATH       //so库路径 
  Address       //需要转换的堆栈错误信息地址，可以添加多个，但是中间要用空格隔开









