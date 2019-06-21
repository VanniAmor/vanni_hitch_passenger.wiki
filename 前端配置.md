# 关于前端的配置
项目使用MUI + Vue来架构，MUI负责业务逻辑和事件的处理，而Vue进行数据的绑定和渲染
使用到的第三方技术有百度地图、GoEasy

## 百度地图
需要创建一个浏览器端的应用
替换多个JS文件中的百度ak

![创建百度地图应](https://note.youdao.com/yws/api/personal/file/072018C2CAAB425693BF94C5D0413D36?method=download&shareKey=b1d3d3bba928ccdd1ddc2a7b232f331d)

【注意】
- 创建应用这里记得勾选JsApi
- 项目中使用到的Api版本并不是一致的，更改版本可能会导致定位不准，路线无法显示等问题

## GoEasy应用

创建一GoEasy的应用即可
既能在后端调用，也能使用JS调用
替换多个JS文件中的appkey

[附上创建应用的链接][附上创建应用的链接]

![创建GoEasy应用](https://note.youdao.com/yws/api/personal/file/WEB6fcff396779768aeaaf446867037519d?method=download&shareKey=4971de30d46e767ce02f7ab9cd4adaa5)

同理，后续继续创建需要的应用

## 配置修改

只有三个配置项需要更改，但更改的页面比较多
1. 修改pages目录下文件中的百度AK
2. 修改pages目录下文件中的GoEasy的appkey
3. 修改js目录下config.js文件中的baseURL选项，这个是你的后台地址

![修改配置文件](https://note.youdao.com/yws/api/personal/file/3D4EDB76BF7944D98C2DAFEF0E77EBC9?method=download&shareKey=bfe41bc7d6498c185a54b3e42fc563d5)

[附上创建应用的链接]: https://center.goeasy.io/user/freeapplication/form