# 通过编译BreakPad实现native Crash的监控，生成dump文件。
## 1.什么是breakpad:
breakpad是google提供的跨平台的崩溃捕获，分析工具。
https://github.com/google/breakpad
## 2.breakpad的监控原理：
通过注册linux进程异常信号处理函数，当异常产生时，执行对应的函数进行异常的捕获。
