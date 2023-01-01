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

## 4.dump文件的解析





