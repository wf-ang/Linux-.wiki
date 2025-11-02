Welcome to the Linux- wiki!
Ubuntu常见问题处理
1. ubuntu商店更新失败snap store被占用无法更新：snap-store --quit && sudo snap refresh snap-store

https://askubuntu.com/questions/1411104/unable-to-update-snap-store-cannot-refresh-snap-store-snap-snap-store-ha
<img width="642" height="307" alt="image" src="https://github.com/user-attachments/assets/e6f73cc0-1eb7-49f7-b662-0166ebf0cb3a" />

2.多python版本管理，参考：https://www.cnblogs.com/lshan/p/16579671.html

3.切换python版本导致apt-pkg模块损坏处理办法：https://www.cnblogs.com/ArsenalfanInECNU/p/16931991.html

4.设置丢失问题：https://www.cnblogs.com/KoiC/p/17110953.html

5.更新python后terminator打不开：https://stackoverflow.com/questions/53273815/no-module-named-cairo-python-and-pip
sudo ln -s /usr/lib/python3/dist-packages/cairo/_cairo.cpython-310-x86_64-linux-gnu.so /usr/lib/python3/dist-packages/cairo/_cairo.cpython-311-x86_64-linux-gnu.so
