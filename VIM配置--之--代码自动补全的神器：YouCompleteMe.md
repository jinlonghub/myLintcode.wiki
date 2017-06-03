参考： http://blog.miskcoo.com/2015/12/vim-plugin-youcompleteme

YouCompleteMe 是一款非常强大的代码自动补全插件。

自动补全过程是没有使用任何快捷键的，那些提示框的出现完全是自动的。你还会发现，YouCompleteMe 识别关键字的方法不是基于字串，而是基于子序列。而且，在 C++ 中写了 .  -> 或者 :: 这样的运算符之后，它会提示你这里面有什么成员，甚至提示这个函数有什么参数！

我们来说说怎么去安装它，YouCompleteMe（后面我们就写成YCM）和其它 Vim 插件有些不同，它在下载完之后是需要手动编译的，由于我的系统是 Linux，因此我在这里只介绍在 Linux 上的安装方法：

1.安装准备
确保 Vim 版本高于 7.3.584，并且有 python2 支持（注意不是 python3）。可以运行 vim --version 来查看，如果有 python2 支持的话会有 +python 的标志，否则需要重新编译你的 Vim；
安装 Vundle 插件，这是一个用于管理 Vim 插件的插件；
安装 cmake；
安装 ctags.

2.安装
1)首先需要在 .vimrc 里添加如下代码
`Bundle 'Valloric/YouCompleteMe'`

2)然后打开 vim(即在命令行直接输入vim)（如果你刚刚用 vim 编辑的那需要退出后再打开），在正常模式输入:
`:BundleInstall`

3)现在你需要等 Vundle 下载完 YCM，这可能会花比较久的时间，请耐心等待,
接着在下载完了后开始编译:
`cd ~/.vim/bundle/YouCompleteMe`

`git submodule update --init --recursive`

`./install.py --clang-completer`
