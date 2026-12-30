<a href="https://delermanboy.github.io/voxel-world/"><img width="100%" src="reel/cover.jpg" alt="体素世界"></a>

<p align="center"><a href="https://delermanboy.github.io/voxel-world/"><img width="32.8%" src="reel/open.svg" alt="进入世界"></a><a href="https://delermanboy.github.io/voxel-world/reel/#demo"><img width="32.8%" src="reel/play.svg" alt="搭建浮岛"></a><a href="https://delermanboy.github.io/delermanboy/watch/voxel-world/"><img width="32.8%" src="reel/watch.svg" alt="短片 00:13"></a></p>

在浏览器里探索方块地形，选择创造、生存或冒险模式。

## 搭一块自己的浮岛

选择材质，在等距方块上搭建或拆除。 [打开交互演示 ↗](https://delermanboy.github.io/voxel-world/reel/#demo)

<a href="https://delermanboy.github.io/voxel-world/reel/#demo"><img width="100%" src="reel/interaction.gif" alt="搭一块自己的浮岛"></a>

<sub>这是二维搭建示意，完整游戏建议用电脑打开。</sub>

## 飞过方块森林

进入创造模式，把镜头升到林冠上方。短片使用游戏引擎实时渲染，飞行视角由演示脚本控制。 [观看 13 秒实录 ↗](https://delermanboy.github.io/voxel-world/reel/#film)

<a href="https://delermanboy.github.io/voxel-world/reel/#film"><img width="100%" src="reel/live.gif" alt="选择创造模式 · 升到林冠之上 · 从空中观察方块地形"></a>

## 选一个世界开始

| 创造 | 生存 | 冒险 |
| --- | --- | --- |
| 自由飞行与搭建 | 收集资源、合成装备 | 迷宫逃脱、僵尸围城与首领挑战 |

<details>
<summary>展开原始界面截图</summary>

| 创造模式 | 模式选择 |
| :---: | :---: |
| [![创造模式](showcase/detail.jpg)](showcase/detail.jpg) | [![模式选择](showcase/home.jpg)](showcase/home.jpg) |

</details>

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。

首次加载需要联网获取 Three.js。建议使用支持 WebGL 的桌面浏览器。

## 功能特性

- **无限世界**：Chunk 分块动态加载/卸载，程序化地形生成
- **方块系统**：18 种方块（草、泥土、石头、矿石、木头、树叶、水、玻璃等）
- **像素纹理**：Canvas 生成 16x16 像素风格纹理图集
- **日夜循环**：天空渐变、太阳/月亮、云层漂移
- **物理引擎**：AABB 碰撞、平滑移动、台阶攀爬、摔落伤害
- **生物 AI**：猪、鸡、牛、羊（被动）、僵尸、骷髅（敌对），行走动画
- **合成系统**：16 个配方
- **存档系统**：LocalStorage 自动保存/加载
- **掉落物**：3D 旋转物品实体，自动拾取

## 操作说明

| 按键 | 功能 |
|------|------|
| WASD | 移动 |
| 空格 | 跳跃/上浮 |
| Shift | 冲刺 |
| 鼠标 | 视角 |
| 左键(按住) | 破坏方块 |
| 右键 | 放置方块 |
| E | 打开或关闭背包 |
| C | 合成台 |
| 双击空格 | 在创造模式切换飞行 |
| 1-9 | 切换快捷栏 |
| F3 | 调试信息 |
| ESC | 暂停 |

## 技术栈

- [Three.js](https://threejs.org/) - 3D 渲染引擎
- 纯 HTML/CSS/JavaScript，无构建工具

---

<sub>[作品放映室](https://delermanboy.github.io/delermanboy/)　 /　 [全部 14 部短片](https://delermanboy.github.io/delermanboy/#works)　 ·　 接着看　[菌邻城下 ↗](https://delermanboy.github.io/delermanboy/watch/gut-city/)</sub>
