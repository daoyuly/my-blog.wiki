运行flutter的时候显示警告Waiting for another flutter command to release the startup lock
复制代码当项目异常关闭，或者android studio用任务管理器强制关闭，下次启动就会出现上面的一行话，
此时需要打开 flutter/bin/cache/lockfile，删除就行了
或者直接用下面的命令：rm ./flutter/bin/cache/lockfile

作者：GabrielPanda
链接：https://juejin.im/post/5cedf2c9e51d45777b1a3d15
来源：掘金
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
