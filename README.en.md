<h1 align="center">Noël</h1>

<p align="center">Open your hand to scatter a Christmas tree into particles, or use the slider without a camera.</p>

<p align="center">
  <a href="https://xuyuanbao666.github.io/noel-tree/">Open the tree</a> &nbsp;·&nbsp; <a href="https://github.com/xuyuanbao666/noel-tree/actions/workflows/preview.yml">Preview workflow</a> &nbsp;·&nbsp; <a href="THIRD_PARTY_NOTICES.txt">Credits</a> &nbsp;·&nbsp; <a href="README.md">简体中文</a>
</p>

<p align="center">
  <a href="https://xuyuanbao666.github.io/noel-tree/"><img src="docs/manual.gif" width="84%" alt="Particles gather and scatter in manual mode."></a>
</p>

## Try it without a camera

Drag the bottom slider to break the tree into stars. Stop halfway to hold the shape, then bring the particles together. The interface is in Chinese.

| Action | Control |
| --- | --- |
| Gather or scatter | Slider or left and right arrows |
| Rotate the scene | Drag, then move the pointer to attract particles |
| Fireworks | Select the top star or press `F` |
| Workshop | Press `T` to try another shape or switch to gentle mode |

Gentle mode slows the snow and disables automatic fireworks and the open-palm flash.

## Gestures and sharing

On HTTPS or localhost, choose **开启手势** to enable hands. Keep a full hand in view and slowly open a fist. Frames are processed locally. Select **关闭手势** to stop. If camera access is unavailable, the slider still works.

Recipients can see the name and message included in a shared greeting. Review the text before sharing.

## Preview locally

This repository hosts a built static site. Keep [assets](assets/), [models](models/) and [WebAssembly files](wasm/) together with [index.html](index.html).

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Open <http://127.0.0.1:8080/>. The first model load may take a moment. [Third-party notices](THIRD_PARTY_NOTICES.txt) cover the bundled resources.

## License

This repository contains a built site. Its original particle effects, gesture controls and greeting-card logic are covered by the [MIT License](LICENSE).

Three.js, Vue, MediaPipe, models, fonts and icons retain their own terms. See the [third-party notices](THIRD_PARTY_NOTICES.txt). The demo animation, separate media assets and user-written greetings are outside this software grant.
