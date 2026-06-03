# 红泰狮金鱼 Codex 桌面宠物

**当前版本：`v001-original`**  
**Pet metadata version: `v001`**

一条圆润可爱的红色泰狮金鱼，带着饱满头瘤、红橙色鳞片和飘逸尾鳍。它是独立 Codex pet，id 为 `red-taishi-goldfish`，不会覆盖原来的猫咪团团。

## English Intro

Red Taishi Goldfish is a cute red Thai lionhead goldfish for Codex Pets. It uses an independent pet id, `red-taishi-goldfish`, so it can live alongside other pets without replacing them.

![红泰狮金鱼挥鳍](assets/preview/waving.gif)

## 预览

| 待机 | 工作中 | 认真 review |
|---|---|---|
| ![idle](assets/preview/idle.gif) | ![running](assets/preview/running.gif) | ![review](assets/preview/review.gif) |

| 向右游 | 向左游 | 跳起来 |
|---|---|---|
| ![running right](assets/preview/running-right.gif) | ![running left](assets/preview/running-left.gif) | ![jumping](assets/preview/jumping.gif) |

| 等你一下 | 失败委屈 | 打招呼 |
|---|---|---|
| ![waiting](assets/preview/waiting.gif) | ![failed](assets/preview/failed.gif) | ![waving](assets/preview/waving.gif) |

完整精灵图总览：

![红泰狮金鱼精灵图总览](assets/contact-sheet.png)

## 安装

```bash
git clone https://github.com/JbBom/red-taishi-goldfish-codex-pet.git
cd red-taishi-goldfish-codex-pet

mkdir -p ~/.codex/pets
rm -rf ~/.codex/pets/red-taishi-goldfish
cp -R v001-original ~/.codex/pets/red-taishi-goldfish
```

安装后重启 Codex，在 **Settings -> Pets** 中选择 **红泰狮金鱼**。

## 宠物文件

```text
v001-original/
  pet.json
  spritesheet.webp

assets/
  contact-sheet.png
  preview/*.gif
```

`spritesheet.webp` 使用 Codex pet atlas 布局：

| 行 | 状态 | 帧数 |
|---|---|---:|
| 0 | `idle` | 6 |
| 1 | `running-right` | 8 |
| 2 | `running-left` | 8 |
| 3 | `waving` | 4 |
| 4 | `jumping` | 5 |
| 5 | `failed` | 8 |
| 6 | `waiting` | 6 |
| 7 | `running` | 6 |
| 8 | `review` | 6 |

## 许可证

[MIT](LICENSE) © JbBom
