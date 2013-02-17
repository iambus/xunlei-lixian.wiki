Q. SSH连接断掉关闭后，后续下载任务未执行。

A. 参考issue #24, #51, #68, #151, #177。因为链接断掉之后，lx进程就被杀掉了。建议使用[GNU Screen](http://www.gnu.org/software/screen/)来运行脚本。

Q. 如何多线程或者多任务下载？

A. TODO

Q. 下载总是404错误，无法下载。

A. TODO

Q. 下载出错自动重试.

A. #43, #139

Q. 设置配置文件的路径

A. #61
