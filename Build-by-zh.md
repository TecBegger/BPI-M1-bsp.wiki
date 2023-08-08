

# 1. 编译环境搭建问题
## 14.04 安装环境命令
    sudo apt-get install git-core swig python2.7-dev build-essential u-boot-tools bison flex texinfo vim ncurses-dev

接着还要报一个错误，说找不到binman.py,懒得折腾了，mv tools/binman/binman.py tools/binman/binman 强行解决。
实际上去看binman这个脚本，他就是直接调用了binman.py

# 2. vim异常的问题
在ubuntu下， vi 在编辑模式下使用方向键时没有移动光标，而是在出现 [A [B [C [D 之类的字母乱码。编辑错误的话，就连退格键(Backspace键)都使用不了，只能用Delete来删除。

## 方法一：编辑/etc/vim/vimrc.tiny文件

root权限下打开 /etc/vim/vimrc.tiny 文件，将“compatible”改成“nocompatible”非兼容模式：

set nocompatible

就可以解决方向键变ABCD的问题了。接下来要解决Backspace键的问题也很简单，在刚才那句话后面再加一句：

set backspace=2

就可以解决问题了。这个时候，无论对于哪个用户，使用vi都能很方便的按照我们的习惯去编辑文件了。

## 方法二：安装vim full版本

由于ubuntu预安装的是tiny版本，所以会导致我们在使用上的产生上述的不便。但是，我们安装了vim的full版本之后，键盘的所有键在vi下就很正常了。

首先，要先卸掉旧版的vi，输入以下命令：

    sudo apt-get remove vim-common

然后安装full版的vim，输入命令：

    sudo apt-get install vim

这样安装好了之后，我们在编辑文件的时候依然是使用“vi”命令来启动新装的vim，但是操作起来比tiny更加方便了。

# 3. 编译错误逐个排查

## 3.1 permission错误
可能是下载代码和编译时候的用户不一致所致
    sudo chgrp -R 当前用户 目录名称
    sudo chown -R 当前用户 目录名称

## 3.2 找不到GCC错误
    Makefile文件修改
    #K_CROSS_COMPILE=$(CROSS_COMPILE)
    K_CROSS_COMPILE=$(NEW_CROSS_COMPILE)

## 3.3 找不到compiler-gcc7.h
    cp linux-sunxi/include/linux/compiler-gcc5.h linux-sunxi/include/linux/compiler-gcc7.h
