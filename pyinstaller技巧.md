* 图标，去除cmd命令行窗口，等
pyinstaller wui.py -F -i t.ico -w
-w可用--noconsole 代替，-i可用--icon代替

* win10下，用pyinstaller打包wxpython程序，图标无法及时刷新的问题及解决：
1)问题：更新图标后，再次生成exe文件，图标还是未改变
2)原因说明：https://github.com/pyinstaller/pyinstaller/issues/2714#
3)清空图标缓存方法：

> cd /d %userprofile%\AppData\Local\Microsoft\Windows\Explorer<br/>
> taskkill /f /im explorer.exe<br/>
> attrib -h thumbcache_*.db<br/>
> del thumbcache_*.db /a<br/>
> start explorer<br/>
> pause<br/>