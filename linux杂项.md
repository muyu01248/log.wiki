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