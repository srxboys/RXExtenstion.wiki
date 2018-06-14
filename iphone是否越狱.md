   判断是否越狱的条件
 
> 判断是否越狱的条件 
- 1、 判定常见的越狱文件
```sh
     /Applications/Cydia.app
     /Library/MobileSubstrate/MobileSubstrate.dylib
     /bin/bash
     /usr/sbin/sshd
     /etc/apt
```
- 2、 判断`cydia`的URL scheme
- 3、 读取系统所有应用的名称 `/User/Applications/`
- 4、 使用stat方法来判定cydia是否存在  `/Applications/Cydia.app`
- 5、 读取环境变量 `DYLD_INSERT_LIBRARIES`
- 6、 新增路径
```sh
     /Applications/Cydia.app
     /private/var/lib/apt/
```