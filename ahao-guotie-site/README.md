# 啊豪锅贴 · 取餐页 部署说明

## 怎么用
把 **整个 deploy 文件夹**（含 mediapipe/ 子目录）原样上传到任意静态托管，
保持目录结构不变，打开 index.html 的地址即可。

- Vercel / Netlify：把文件夹拖进控制台，自动给 https 链接
- GitHub Pages：整包推到仓库，Settings → Pages 选分支根目录
- 腾讯云 COS / 阿里云 OSS：开“静态网站”功能，把 index.html 设为默认首页，上传整包

## 三个注意点
1. **必须 https（或 localhost）**。直接双击 index.html 用 file:// 打开，浏览器
   不给摄像头权限，手势揭盖用不了，只能拖拽。http 的普通域名也不行。
2. **整个文件夹一起传**。手势识别引擎在 mediapipe/ 里，缺了它会退化成触摸模式。
3. 首屏约 10MB（锅盖模型已内嵌在 index.html 里），第一次打开会慢几秒。

## 离线能力
除字体（Noto Serif/Sans SC）走公共字体服务外，页面不依赖任何外部资源；
字体加载失败会自动回落到设备自带字体，功能不受影响。
