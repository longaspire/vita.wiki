生成器的使用说明

![软件配色](https://github.com/longaspire/vita/blob/master/docs/wiki/images/gui-design.jpg)
  
1. 在生成器使用之前，需要确保 IFC 空间模型的数据库已经建立，否则会报数据库不存在的错误。因此，在运行 VITA 之前，需要先执行 datagen.database 中的 DB_Main 产生 moovework 数据库。**同时还需要确保postgis_sample_21已经在对应的postgresql中建立，具体过程可参照[链接](page-setup-cn)中postgis的配置。**
  
2. 进入界面后，先选择要上传的地图（可以在源代码的/test-files中找到），然后 import 到数据库中，注意导入到数据库中后，会生成 13 张表，其中 12 张为 IFC 文件中的空间数据，另一张为 spatial database 的数据库模板。
  
3. import 后便可选择图进入 DrawMap 界面。
  
4. 在 DBI Processor 界面可选择地图的楼层，对地图的元素删除，分解等等
  
5. 在 UCL 界面可以选择设备的类型，分布的方式，设备在房间中的最大数目，扫描范围等等，也可选择移动物体的类型，导出的数据格式，分布方式，移动速度等等，还可选择使用的定位算法的属性等。在界面中还有相应的按钮对移动物体，station，定位算法等进行控制的按钮。

![gui](https://github.com/longaspire/vita/blob/master/docs/wiki/images/gui.png)

具体可以参见demo视频[video](http://www.tudou.com/programs/view/html5embed.action?type=0&code=NnpQO_3Rz8k&lcode=&resourceId=379281148_06_05_99)
