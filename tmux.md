Welcome to the tmux wiki!
mux 是一个与 GNU screen 类似的程序，可作为后者的替代品使用。tmux 采用 BSD 许可授权。



如上图所示，启动 tmux 后，在窗口底部有状态行显示，其中包括已创建的窗口列表、当前窗口（使用 * 表示）等。

与 GNU screen 相似，tmux 也使用快捷键来执行相关操作。要创建一个新的窗口，可以按 C-b c，即先按 Ctrl-b，再按 c。在各个窗口间切换可使用下列快捷键：

C-b n 切换到下一个窗口
C-b p 切换到上一个窗口
C-b 0、C-b 1……C-b n 切换到第 n 个窗口
分离会话可执行 C-b d 。

通过man tmux可以获得更详尽的 tmux 使用指南。![](http://www.oschina.net/uploads/img/200812/03221722_29zS.png)