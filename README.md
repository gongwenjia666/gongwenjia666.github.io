# gongwenjia666.github.io

浏览器端工具站（GitHub Pages 用户站）。全部工具在本地浏览器运行，结果可下载，不上传任何数据。

## 站点结构

```
index.html            首页（工具入口）
tsubunova/            TsubuNova 3D 特效编辑器（静态构建产物）
.nojekyll             关闭 Jekyll 处理
```

线上地址：

- 首页 <https://gongwenjia666.github.io/>
- TsubuNova <https://gongwenjia666.github.io/tsubunova/>
- Game-Art-Tools（独立仓库）<https://gongwenjia666.github.io/Game-Art-Tools/>

## TsubuNova

上游：<https://github.com/HarukiExplorer/TsubuNova>（MIT）。这里的 `tsubunova/` 是它的
静态 demo 构建（`node scripts/build-demo.mjs`），并做了两处修改，详见 `tsubunova/NOTICE.md`：

1. 语言只保留 **简体中文** 和 **English**，默认 **简体中文**，日语、韩语已移除；
2. 所有资源路径改为相对路径，以便部署在子目录 `/tsubunova/`。

重新构建（在 TsubuNova 源码副本里打同样的修改后）：

```bash
npm ci
node scripts/build-demo.mjs          # 产物在 .build/demo-*/public
cp -r .build/demo-*/public/. <本仓库>/tsubunova/
rm -f <本仓库>/tsubunova/_headers    # Cloudflare 专用，GitHub Pages 不需要
```

## 许可

`tsubunova/` 下的代码与素材遵循上游 MIT 许可，见 `tsubunova/LICENSE`；音频素材署名见
`tsubunova/SOUND-CREDITS.txt`。
