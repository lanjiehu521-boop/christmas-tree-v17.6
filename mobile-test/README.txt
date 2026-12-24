圣诞树｜手机手势试用版 V2
2026-12-24

试用方法
  通过 HTTPS 打开试用版地址。电脑本机可以在解压目录运行 python -m http.server 8090 --bind 127.0.0.1
  然后在电脑浏览器打开 http://127.0.0.1:8090/ 。不要直接双击 index.html。
  手机上请访问部署后的 HTTPS 地址，从微信进入时也可以在 Safari 对照试用。
  点左上角「开启手势」或底栏「手势」，由本人确认相机权限。授权前可以直接用触屏。
  等待「识别就绪」，完整露出一只手，张掌散开、握拳聚合。散开时向两侧移手可旋转。
  把照片转到画面中心附近，捏合拇指与食指可尝试抓取。点击「关闭」会停止相机。
  如果加载失败，屏幕会提示失败的步骤。切换网络后按「重试手势」。触控始终可以单独使用。

网络较慢时
  点击开启手势后会分别显示模型与引擎下载进度。若进度仍在增加，请保持页面在前台。
  两个主要文件合计下载约 8.5 MB。逐段下载、逐段校验，传输有进度时没有整份文件的固定时限。
  单段连接停滞约 22 秒时会自动重试，连续失败可按「重试手势」继续。
  同一个页面可复用已通过校验的分段。浏览器允许缓存时刷新后也可复用。换浏览器需要重新下载。

试用范围
  本目录为原项目的独立试用副本，照片、音乐和祝福语使用单独的浏览器本地存储名称。
  页面按需启用前置相机，不申请麦克风，相机画面在页面内处理。收回到后台会停止相机。
  组件、模型和场景素材都通过试用版自己的地址读取，首次仍需在线下载。
  识别库使用 CPU，视频输入缩放时保留宽高比。判姿参考关节距离比例，并确认连续帧。
  触屏操作优先。手势开启、正常识别、启动失败、停止四种状态分开显示。
  实测环境为 Windows 上的 Chrome 移动视口及 WebKit 模拟输入，使用真实的识别模型。
  尚未在 iPhone 微信或 Safari 的真实相机上验证。捏合抓图受照片位置影响。

来源
  本试用版基于用户 fork 的 Hwescon/christmas-tree-v17.6，原始页面版本 v17.6.5。
  上游 https://github.com/Hwescon/christmas-tree-v17.6
  上游 README 记载代码来自飞书文档《12.13号圣诞树代码🎄V17.6版本》，原作者不明。
  上游项目没有标明开源许可，仅作个人调试与非商业展示，著作权归原权利人所有。
  three 0.160.0，MIT，详见 assets/THREE-LICENSE.txt。配套模块的导入路径改为相对路径。
  @mediapipe/tasks-vision 0.10.3，Apache-2.0，详见 assets/MEDIAPIPE-LICENSE.txt。
  vision_mobile.js 基于上述库改动，通过 wasmBinary 传入本地已校验的运行库。分段为模型和运行库的无损压缩副本。
  兼容解压使用 fflate 0.8.2，MIT，详见 assets/FFLATE-LICENSE.txt。
  手势模型使用原网页指定的 MediaPipe Hand Landmarker float16/1 文件。
  https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
  手势模型 SHA-256 为 fbc2a30080c3c557093b5ddfc334698132eb341044ccee322ccf8bcf3607cde1。
