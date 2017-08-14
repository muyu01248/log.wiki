[root 登陆GDM提示错误]Error found when loading /root/.profile stdin: is no a tty.
As a result the session will not be configured corrently.

/root/.profile
# mesg n
tty -s && mesg n

init 6



安装桌面GNOME
apt-get install init
apt-get install gdm/kdm/xdm  (gnome/kde/xface)
apt-get install ubuntu-desktop
kpkg -reconfig gdm

假设所有人都是好人，你会发现一个好人也没有。假设所有人都是坏人，你会发现也许不是那么坏。自娱自乐。少一写同情心。有的时候善业有善报，有时相反。




用户登陆不上，提示用户目录不存在
chmod 777 /home/ubuntu





安装vim-gnome,可以共享系统剪切板，复制粘帖[http://blog.csdn.net/haidonglin/article/details/54616486]
apt-get install vim-gnome

vim配置[https://github.com/ma6174/vim/blob/master/README.md][http://blog.csdn.net/haidonglin/article/details/54616486]
.vimrc