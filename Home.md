PixelForce是原力在线（[https://pixel.hiforce.net](https://pixel.hiforce.net)）提供的在线AI绘图软件。基于PixelForce可以帮助您，对指定的商品实现真人模特穿搭、背景重绘、模特换脸、去除背景等。

PixelForce除了提供在线图形化操作界面外，还提供了Open API方式，以方便被集成到您的应用中。目前，PixelForce 提供的OpenAPI包含以下功能：
* 背景重绘：保留人物、物体主体不变，将背景进行替换重新绘制
* 留衣重绘：保留人物衣服不变，将人物以及背景进行替换重新绘制
* 文生图：根据文字描述的关键词，生成图像
* 高质量去除背景(TBD)：
* 高质量白底图(TBD)：

**使用Open API进行绘图的步骤：**
1. 首先需要登录原力道场（[https://www.hiforce.net](https://www.hiforce.net)） 注册账号，并开通GPU容器，镜像需要选择 ComfyUI 类型
2. 在原力道场的账号管理中，生成用于API访问的Access Key以及 Access Secret凭证
3. 创建Java工程，并在pom.xml中，引入PixelForce客户端包
4. 参考我们提供的样例，进行API调用

下面的视频是一个简单的背景重绘的API调用过程：

<iframe width="560" height="315" src="https://www.youtube.com/embed/5bj3YOE-9vE?si=IbZCZ3VZiZqy70Oq" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/253db8c1-6582-48c4-8b01-3366aa4c5a43)

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/eafa173a-2c94-495c-9463-159b182ea6ec)

