<h1 align="center">Noël · 星愿圣诞</h1>

<p align="center">握拳让星光聚成树，张掌让它散开。也可以用滑块控制每一个瞬间。</p>

<p align="center">
  <a href="https://xuyuanbao666.github.io/noel-tree/">点亮圣诞树</a> &nbsp;·&nbsp; <a href="https://github.com/xuyuanbao666/noel-tree/actions/workflows/preview.yml">演示记录</a> &nbsp;·&nbsp; <a href="THIRD_PARTY_NOTICES.txt">资源声明</a> &nbsp;·&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://xuyuanbao666.github.io/noel-tree/"><img src="docs/manual.gif" width="84%" alt="手动模式下，粒子聚成圣诞树、散开，再回到树形。"></a>
</p>

## 第一次打开

先拖动下方滑块，从树形过渡到满屏光点，在中间停住就能保留半散状态。喜欢这个效果，可以在「圣诞工坊」里切换雪晶、心形和配色。想用手势时，再点「开启手势」。

## 手动操作

| 想做什么 | 操作 |
| --- | --- |
| 聚合或散开 | 拖动下方滑块，或按左右方向键，中间位置能保持半散状态 |
| 旋转和牵引 | 拖动画面旋转，移动鼠标或指尖牵动星光 |
| 放烟花 | 点树顶星星或按 F |
| 换布景 | 按 T 打开工坊。对闪光敏感时开启轻柔模式，减慢飘雪并关闭自动烟花和张掌闪光 |

## 手势和隐私

在 HTTPS 或本机 localhost 页面选择「开启手势」，按浏览器提示授权。把一只手放进镜头，握拳后慢慢张掌，手离开时保持当前进度。摄像头画面在本机处理，点「关闭手势」即可停止使用。相机忙或授权失败时仍可用滑块。

分享前检查姓名和祝福语，收到链接的人可以看到这些内容。建议只填写适合公开的文字。

## 本地预览与目录

仓库包含可直接运行的网页、字体、手势模型和 WebAssembly 文件。保持目录结构，在仓库根目录运行

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

访问 <http://127.0.0.1:8080/>。首次加载模型可能需要稍等。[第三方资源说明](THIRD_PARTY_NOTICES.txt) · [手动模式录制](https://github.com/xuyuanbao666/noel-tree/actions/workflows/preview.yml)

| 文件 | 用途 |
| --- | --- |
| [首页](index.html) 与 [资源目录](assets/) | 已构建的页面、样式、脚本与字体 |
| [模型](models/) 和 [WebAssembly](wasm/) | 在浏览器内识别手势 |
| [演示动画](docs/manual.gif) | 手动模式下的聚散过程 |

此仓库发布可直接托管的静态文件。预览时请保留目录层级。

## 许可范围

本仓库发布的是静态网站构建产物。作者在其中编写的粒子效果、手势交互和贺卡功能代码采用 [MIT 许可证](LICENSE)。

Three.js、Vue、MediaPipe、模型、字体及图标等按 [第三方声明](THIRD_PARTY_NOTICES.txt) 和各自适用的条款使用。演示动图、独立素材与用户填写的贺卡内容不在此次软件授权内。
