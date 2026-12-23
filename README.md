# Helbreath 地图资源合集

Helbreath（精灵）客户端的完整地图文件合集：老版 `.amd`、新版 `.nmd`、中文服专属 `.amd`，以及 109 张渲染好的高清 PNG 大图。

适合用于地图查看器、服务端/客户端开发、地图数据分析、Wiki 配图或二次创作。

## 目录结构

| 目录 | 内容 | 文件数 | 体积 |
| --- | --- | ---: | ---: |
| `amd地图/` | 原版地图（AMD 格式） | 136 | 约 51 MB |
| `nmd地图/` | 新版地图（NMD 格式） | 91 | 约 32 MB |
| `中文amd地图/` | 中文服自定义地图（AMD 格式） | 13 | 约 3.3 MB |
| `高清png/` | 全彩高清渲染图（PNG） | 109 | 约 2.1 GB |

## 文件格式

### `.amd`

纯 ASCII 文本头 + 二进制格数据：

- **文件头**：固定 256 字节，以文本形式记录地图尺寸，例如：

  ```text
  MAPSIZEX =   80
  MAPSIZEY =   80
  TILESIZE = 10
  FINEGRID= 1
  ```

- **格数据**：紧接文件头，每格固定 10 字节，共 `MAPSIZEX × MAPSIZEY × 10` 字节。

因此文件总大小恒等于 `256 + MAPSIZEX × MAPSIZEY × 10`。例如 `arena2.amd`（80×80）= `256 + 80 × 80 × 10` = 64256 字节。

### `.nmd`

新版地图格式，命名与 `.amd` 一一对应。同样为 `256 字节头 + 每格 10 字节` 的结构，但整体为二进制编码，不包含可读文本头。

### `高清png/`

由 `.amd` 地图数据渲染的全彩俯视图，文件名与地图名一致（如 `city.png` 对应 `city.amd`）：

- 分辨率约为 **32 像素/格**（例：`arefarm` 250×250 → 8000×8000，`arena2` 80×80 → 2560×2560）；
- 超大尺寸地图统一封顶为 **8192×8192**（如 `city`、`village`、`BTField`）。

## 地图分类速览

| 类型 | 代表地图 |
| --- | --- |
| 主城 / 城镇 | `city`, `aresden`, `elvine`, `village`, `DruncnCity` |
| 野外 / 狩猎区 | `middleland`, `huntzone1-6`, `arefarm`, `elvfarm`, `BTField` |
| 副本 / 迷宫 | `dglv2-4`, `Toh1-3`, `Abaddon`, `maze`, `GodH`, `icebound` |
| 竞技场 / 战场 | `arena1-9`, `fightzone1-9`, `BTField`, `fightmap` |
| 活动地图 | `eventmap`, `eventdk`, `evento13-14`, `avaevent`, `xmaswrkshp`, `hween2013` |
| 中文服专属 | `阿国月卡区`, `爱国月卡区`, `爱芬月卡B区`, `冰雪祭坛`, `城堡之地`, `地狱龙巢`, `兽王谷`, `遗忘之地`, `战争之地` 等 |

## 使用说明

- 仓库包含大量二进制大文件（`高清png/` 单张最大约 91 MB，整个仓库约 2.2 GB）。克隆时如只需部分内容，可使用稀疏检出（sparse checkout）：

  ```bash
  git clone --filter=blob:none --sparse https://github.com/exiuge/helbreathmap.git
  cd helbreathmap
  git sparse-checkout set amd地图 nmd地图 中文amd地图
  ```

- 如需提交或更新大文件，建议配合 Git LFS 使用，避免仓库体积持续膨胀。

## 说明

- 所有地图文件版权归 Helbreath 原作者及相应运营方所有，本仓库仅作资源整理、研究与学习交流之用。
- 如发现地图缺失或渲染有误，欢迎提交 Issue 或 PR 补充。