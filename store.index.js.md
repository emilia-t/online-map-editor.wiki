## 简介

VueX的入口文件

该脚本存放了大部分的配置、数据、以及 Class

## classList

#### realisticTile

真实地图底图类，这是用于显示底图、以及坐标转换的关键类，其接受两个参数用于构建底图：

1.mountDocument ，要挂载显示底图的canvas dom节点

2.baseMapOptions ，底图的所有选项和配置

>mountDocument 

    挂载的dom节点，请注意不是传入 canvas 的 id 属性，最好使用 ref 选择canvas

>baseMapOptions 

    重要属性

    1.defaultX , 默认的中心点经度，当用户打开地图时会默认到这个地方

    2.defaultY , 默认的中心点纬度，当用户打开地图时会默认到这个地方

    3.maxZoom & minZoom，最大、最小缩放层级

    4.defaultZoom，默认缩放层级

    5.baseMapUrl，底图url链接
