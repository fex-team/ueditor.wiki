#### 问题按照时间顺序由新到旧排列

1.
* 问题描述：[最新版 Google Chrome 浏览器，点击上传图片时，等待非常久（重复点击会出现N个文件浏览对话框）](https://github.com/fex-team/ueditor/issues/2983)
* 解决方案：`通过js创建input file元素的时候accept属性为"image/*",这个地方修改为"image/jpeg,image/png"就可以正常弹出了`

2.
* 问题描述：[输入中文字符时，不触发contentChange事件无法实现统计字数；看到有相关issue，但无解决办法，期待反馈](https://github.com/fex-team/ueditor/issues/2982)
* 解决方案：参见 ISSUE 中结论

3.
* 问题描述：UBuilder 无法下载 
* 解决方案：正在解决中，预计9月底之前会重新开放。

4.
* 问题描述：UEditor 1.4.3.3 的版本会过滤掉很多元素和属性
* 解决方案：修改 config.js 里的 xssFilter 配置，但目前视频和音频的过滤不能通过修改配置生效，这个问题，将会在 1.5 版本中修复。

5.
* 问题描述：能否加个bower安装
* 解决方案：这个问题不要再提了，不会提供 `bower` 安装支持的。

6.
* 问题描述：[bootStrap摸态框 UEditor全屏问题](https://github.com/fex-team/ueditor/issues/2938)
* 解决方案：参考 ISSUE 中提供的方案

7.
* 问题描述：简单文件上传完成后未触发contentchange 事件
* 解决方案：修改[simpleUploder.js](https://github.com/fex-team/ueditor/blob/dev-1.5.0/_src/plugins/simpleupload.js#L77)

8.
* 问题描述：UEditor 将 embed 转换为 img。
* 解决方案：参看 [ISSUE](https://github.com/fex-team/ueditor/issues/2922)

9.
* 问题描述：多图上传功能出现图片顺序错乱bug 
* 解决方案：参看[https://github.com/fex-team/ueditor/pull/2659/commits/714fa0f0dc031d7555e0b194c87444ec685753af](https://github.com/fex-team/ueditor/pull/2659/commits/714fa0f0dc031d7555e0b194c87444ec685753af)

10.
* 问题描述：能支持amd模块吗？
* 解决方案：有计划，但目前没有时间支持，可以自行找amd包装器包装一下。

11.
* 问题描述：ueditor.parse.js:930字义了全局样式的li引起样式错误. 
* 解决方案：参看 [ISSUE](https://github.com/fex-team/ueditor/issues/2906)

12.
* 问题描述：Spring 配置的问题
* 解决方案：目前没有人力支持 Spring 的问题，因此如果要引入 Spring，请自行解决问题。

13.
* 问题描述：从word中复制的图片粘贴到UEditor中以后不能正常显示，work图片转存的按钮也不可用。
* 解决方案：参看 [ISSUE](https://github.com/fex-team/ueditor/issues/2883)

14.
* 问题描述：图片焦点的问题，
* 解决方案：暂时没有时间解决，会在 1.5 版本中解决，注意不是现在的 dev-1.5 版本。

15.
* 问题描述：地图相关问题
* 问题解决：目前地图的 api 有较大的升级改动，而 UEditor 中没有升级，因此暂时没有解决办法，该问题也会在 1.5 版本中解决。

未完待续。。。。