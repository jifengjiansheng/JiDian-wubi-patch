# JiDian-Wubi-patch 极点五笔-小功能修复
## 前言
基于极点五笔7.15十周年纪念版的修改，我自己使用的过程中唯一不满意的地方是没有取消“四码唯一自动上屏”设置，在专家模式下有对应的参数，但是设置之后依然不起作用。

最近借助Muse修改了一下极点的程序，让他支持“取消‘四码唯一自动上屏’”的功能。

另外还有两个小地方的修改，分别是：
+ 使用ctrl+数字调整词序后，在候选列表里会多出一个“调整过词序的词”的复制，修改为不再重复显示
+ 多出来的这个词的复制原本没有逐码提示，修改为显示逐码提示
## 使用方法
### 安装软件
+ 下载安装极点五笔
+ 下载 freeime.ime 和 freeime64.ime
+ 把 freeime.ime 和 freeime64.ime 替换到软件根目录
+ 替换之后还需要根据系统做以下设置
  #### 64 位 Windows：
  + freeime64.ime 改名为 freeime.ime 替换到 C:\Windows\System32\freeime.ime
  + freeime.ime 替换到 C:\Windows\SysWOW64\freeime.ime
  #### 32 位 Windows：
  + freeime.ime 替换到 C:\Windows\System32\freeime.ime
+ 如果不生效可尝试注销或重启
### 修改配置
+ 状态栏点击右键-设置-专家设置模式
  + AutoSelect=0 四码唯一不再自动上屏，候选留在窗口里，空格/数字键选择，或继续输入第五码顶屏；
  + AutoSelect=1 行为与原版一致。
### 其他
+ jidian.ini是我自己使用的配置，可以按需下载替换到'安装目录/conf'目录下
## 测试
+ 64位win7测试通过
+ 64位win10 ltsc 21h2 测试通过
## 已知问题
+ win7系统下 千牛客户端会提示软件不兼容
+ win10系统下 在sublime text窗口，右键点击输入法状态栏-输入法设置，sublime窗口会闪退
## 后记
如果还在使用xp、win7系统，极点五笔依然是高性能离线输入法

如果已经使用win10、win11，可以考虑其他更现代的输入法

## 问题截图
#### 千牛提示软件兼容问题：

!['千牛提示软件兼容问题'](./snapshot/qianniu.png)
