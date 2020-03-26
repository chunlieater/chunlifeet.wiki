* 贴图不能重复，将图片属性中的WrapMode改为Repeat。
* 导入的Fbx模型如果骨骼有扭曲错误的现象，说明导出时骨骼没选全。
* 如果发现animator.play不起作用，检查一下执行该语句时物体是否被隐藏显示。
* 如果打包后发现黑屏，多半是加载数据库失败，原因估计是没有把数据文件放在特殊文件夹里进行打包，比如resource文件夹。
* unity的组件最好不要用new，也不要把创建gameobject命令写在组件类的构造函数里，会报错。创建组件用addcomponent或者gatcomponent，
  另外可以把组件类的构造函数声明成私有的，unity的addcomponent命令依然可以创建该组件。