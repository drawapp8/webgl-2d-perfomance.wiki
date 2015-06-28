WebGL性能真相

HTML5的Canvas提供了两种Graphic Context：一种是"2d"用于绘制二维矢量图，另外一种时”webgl"用于绘制三维图形。二维矢量图API提供的函数非常人性化，10分钟时间就能入门，所以cantk当初选择了使用二维矢量图API。”webgl"的接口和OpenGL ES 2.0差不多，用起来相当繁琐（我折腾了以整天才搞清除怎么画一张图）。

大家都知道”webgl"是硬件加速的，我和很多人一样认为”webgl"会比”2d"快。[http://jsperf.com/](http://jsperf.com/canvas-drawimage-vs-webgl-drawarrays/6)也有证据证明这种想法，”webgl"的drawArrays比”2d"的drawImage快一个数量级。前段时间我决定用webgl实现一套"2d"接口，让cantk不做修改的利用webgl的性能优势。

在github也找到了webgl实现"2d"API的库，不过在chrome上用不了，它也几年没有更新了，所以决定趁此机会学习一下WebGL,自己动手写这样一个库。在软件性能方面我做过不少工作，通常失望的时候比较多，所以在实现drawImage后，先做一下性能测试，免得做完性能比预期相差太大。

测试结果让人惊讶，仔细一想又在预料之中：

* 1.对于Android 4.4之前的手机,"2d" API没有硬件加速，webgl的实现性能有明显优势。

* 2.对于Android 4.4的低端手机（如红米）,



一直都以为WebGL性能很高，