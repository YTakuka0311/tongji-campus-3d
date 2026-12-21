# 同济双校区三维志

在四平路，沿爱校路看两排樱花在头顶交会。在嘉定，站上桃李桥，隔水望向艺嘉楼。这个个人项目用 Blender 记录同济大学两个校区的建筑、道路和水岸，也保留了教室、礼堂、图书馆和食堂里的日常细节。

| 四平路 · 校门 | 嘉定 · 桃李桥望艺嘉楼 |
| :---: | :---: |
| ![四平路校门](previews/siping-gate.jpg) | ![桃李桥望艺嘉楼](previews/jiading-art.jpg) |
| **四平路 · 爱校路樱花** | **嘉定 · 蝴蝶桥** |
| ![盛放的樱花](previews/siping-sakura.jpg) | ![蝴蝶桥](previews/jiading-bridge.jpg) |

<details>
<summary>展开查看两校区全景、大礼堂和图书馆</summary>

| 四平路 · 校区全景 | 嘉定 · 济海与校园轴线 |
| :---: | :---: |
| ![四平路校区全景](previews/siping-overview.jpg) | ![嘉定校区济海与校园轴线](previews/jiading-overview.jpg) |
| **四平路 · 大礼堂正门** | **嘉定 · 图书馆中庭** |
| ![大礼堂正门](previews/siping-hall.jpg) | ![图书馆中庭](previews/jiading-library.jpg) |

</details>

以上均为非官方模型的渲染图。地图数据 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)。

## 下载模型

两个校区各有一份可独立打开的 Blender 工程，贴图已打包。原创内容采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)。欢迎署名后非商业分享原作或改版。商业使用请事先向作者[申请授权](https://github.com/YTakuka0311/tongji-campus-3d/issues/new?template=permission.md)。

| 校区 | 模型中的部分地点 | 下载最新版 |
| --- | --- | --- |
| 四平路 | 校门、图书馆双塔、大礼堂、三好坞、爱校路 | [tongji-siping.blend](https://github.com/YTakuka0311/tongji-campus-3d/releases/latest/download/tongji-siping.blend) |
| 嘉定 | 大学桥、桃李桥、艺嘉楼、济海、图书馆、蝴蝶桥 | [tongji-jiading.blend](https://github.com/YTakuka0311/tongji-campus-3d/releases/latest/download/tongji-jiading.blend) |

可下载同一版本的 [SHA-256 校验清单](https://github.com/YTakuka0311/tongji-campus-3d/releases/latest/download/SHA256SUMS)，核对所选文件。

## 自由浏览

用 [Blender](https://www.blender.org/download/) 打开下载的 `.blend` 文件。两个工程均用 Blender 5.3.1 保存和验证，首次载入大型场景可能需要一些时间。

将指针移到 3D 视图内，使用 Blender 默认键位操作。

- **环顾校园**　按住鼠标中键拖动来旋转视图，按住 `Shift` 和鼠标中键拖动来平移，滚动滚轮缩放。
- **细看建筑**　单击选中建筑的一部分，按小键盘 `.` 聚焦所选物体，再围绕它旋转观察。
- **回到全景**　按 `Home` 将全部可见物体纳入视图。

<details>
<summary>通过 Git LFS 获取两个工程与校验文件</summary>

请先安装 [Git LFS](https://git-lfs.com/)，然后执行以下命令。

```sh
git lfs install
git clone https://github.com/YTakuka0311/tongji-campus-3d.git
cd tongji-campus-3d
git lfs pull
cd models
shasum -a 256 -c SHA256SUMS
```

Linux 也可用 `sha256sum -c SHA256SUMS`。如果下载的文件只有几行文字，说明拿到的是 LFS 指针。请在仓库中执行 `git lfs pull`，或直接下载 [Releases](https://github.com/YTakuka0311/tongji-campus-3d/releases) 中的模型附件。

</details>

## 帮忙把校园画得更准

希望在校的同学、老师、校友和熟悉同济的朋友，能一起补全这些场景。欢迎[提交校园资料或指出模型差异](https://github.com/YTakuka0311/tongji-campus-3d/issues/new?template=campus.md)。一张侧面照、一段楼梯走向的描述，甚至一句「这面墙后来开了一道门」，都能帮上忙。

- **实景照片**　楼宇背面、门厅、连廊、屋顶轮廓、架空层、桥下和庭院等，尤其欢迎同一地点不同方向、不同年代的记录。
- **楼宇结构资料**　欢迎提供有权公开分享的楼宇结构图、平面图、立面图、剖面图、公开校园地图或手绘示意图。请注明来源及可使用的范围。
- **现场校对**　请尽量标明校区、楼名、朝向、楼层和拍摄年月。如果有对应的模型对象名，也可以一并写上，方便定位。

Issue 和附件会公开显示。请仅提交有权公开的材料，先移除定位信息并遮挡人脸、车牌等个人信息。请勿上传内部图纸、门禁安防细节或私人生活资料。可只提供公开来源链接，也欢迎说明希望如何署名。

## 还原范围与资料

建筑轮廓、道路和水系参考了公开地图及校方资料。楼高、立面细节、室内陈设和绿化含估绘，部分楼宇只制作了代表性楼层或房间。不同年份的校园面貌会同时出现在模型中，商铺与道路也可能已有变化。请勿将本项目用作测绘、施工或现场通行依据。

- 校区位置和楼名可对照同济大学发布的[四平路校区地图](https://www.tongji.edu.cn/media/xiaoqu.pdf)、[嘉定校区地图](https://www.tongji.edu.cn/media/jiading.pdf)和[嘉定校区地图栏目](https://jiading.tongji.edu.cn/xqdt/list.htm)。
- 部分位置与周边环境参考了 [Esri World Imagery](https://www.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9)、高德地图公开地点信息和校方公开报道。仓库不附带原始影像、校方图纸或参考照片。
- 地图数据 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。可机读的轮廓、道路和坐标说明见 [geodata](geodata/README.md)。

## 授权与署名

© 2026 [YTakuka0311](https://github.com/YTakuka0311) · 本项目的原创模型、材质、场景、渲染图和文档采用[知识共享署名－非商业性使用 4.0 国际许可协议（CC BY-NC 4.0）](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)。可查阅[中文法律文本](https://creativecommons.org/licenses/by-nc/4.0/legalcode.zh-hans)和[仓库中的许可原文](LICENSE)。

**非商业使用**　欢迎复制、分享、修改并公开发布改版。比如，你可以把熟悉的楼宇补全，给校园换上冬景，或用模型制作非商业的校园短片。分享时请按协议合理署名，保留适用的版权、许可和免责声明，附上来源和许可链接，标明你的修改并保留已有修改记录。请勿暗示原作者为你的使用背书。

**商业使用**　如拟用于商业宣传、收费游戏、付费交付等，请事先向作者[申请单独授权](https://github.com/YTakuka0311/tongji-campus-3d/issues/new?template=permission.md)。商业性取决于使用的主要目的是否为获取商业优势或金钱报酬。即使成品免费提供，仍可能属于商业使用。法律规定的例外与限制不受影响。

**署名示例**　可以按实际使用情况调整以下文字。

> [《同济双校区三维志》](https://github.com/YTakuka0311/tongji-campus-3d) © 2026 YTakuka0311 · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) · 原作未修改。地图数据 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。

> 本作品基于 YTakuka0311 的[《同济双校区三维志》](https://github.com/YTakuka0311/tongji-campus-3d)（© 2026，[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)）改编，补绘了图书馆西侧立面并调整了树木分布。地图数据 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。

地图数据另依其许可使用。校名、校徽、商标、建筑设计及其他第三方作品的相关权利归各权利人所有，作者仅就自己拥有的权利授予许可。
