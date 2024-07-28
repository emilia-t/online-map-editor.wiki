## synopsis 简介

这是地图渲染地图元素的组件，其中包含了1个mixCanvas和众多svg图像组件，其渲染模式是canvas与svg混合渲染的，当元素处于未操作模式时元素会弹入mixCanvas中渲染，当元素被操作时会弹出mixCanvas交由svg渲染与编辑。

## data 数据

|属性名称	|属性类型	|属性说明|
|---|---|---|
|theData	|Object	|存放一些移动地图时的缓存数据|
|showDetailsId	|Number	|存放当前要显示地图元素属性的元素id|
|mixCanvas	|Object	|存放实例化的mixCanvas|
|mixPipeLine	|Object	|存放mixCanvas相关的配置数据|
|svgPointData	|Array	|存放点元素数据|
|svgLineData	|Array	|存放线段元素数据|
|svgAreaData	|Array	|存放区域元素数据|
|svgCurveData	|Array	|存放曲线元素数据|

## flow 工作流程

1. getBrowserConfig() 获取浏览器配置信息
2. getScreenCenter() 获取屏幕中心点
3. mapMoveStart()、mapMoveIng()、mapMoveEnd() 、mapMoveOut() 添加移动鼠标的监听器
4. visualAngleScale() 添加鼠标滚轮的监听器
5. listenMousePos() 添加实时获取鼠标位置的监听器
6. listenBrowserSize() 添加浏览器窗口大小监听器
7. listenClearSelect() 添加点击空白区域的监听器
8. listenMouseClick() 添加鼠标点击监听器
9. listenMouseUpSvg()、listenMouseDownSvg、listenElementDataClick()添加鼠标左键在svg上的监听器
10. initialMapData() 初始化地图数据
11. setMixCanvas() 创建mixCanvas