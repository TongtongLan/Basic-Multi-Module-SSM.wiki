# Ubuntu shell 中的复制粘贴
## 方法一：
> “选择＝复制，中键单击＝粘贴”。
> “Ctrl＋Shift＋C＝复制，Ctrl＋Shift＋V＝粘贴”、
## 方法二：
> gconftool-2 -t str -s /apps/gnome-terminal/keybindings/copy “c”

> gconftool-2 -t str -s /apps/gnome-terminal/keybindings/paste “v”

上述设置后即可采用 > Ctrl+C, Ctrl+V