# ComfyUI 工作流节点备份（17 个）

本仓库是 ComfyUI 工作流所用自定义节点的**集中备份**，在 Kaggle Notebook 内批量 clone 后统一推送到单一私有仓库。节点来源、作者、commit 全部可追溯。

- **节点数**：17 个（不含 ComfyUI 核心，核心单独管理）
- **当前快照大小**：约 0.41 GB（GitHub tree 统计的实际文件体积）
- **备份时间**：2026-12-22
- **备份方式**：Kaggle Notebook → `git clone --depth 1` → 一次性 push

## 一、节点清单（17 个）

| # | 节点目录名 | 作者 | 类型/用途 | 大小 | 原始来源 | commit |
|---|---|---|---|---|---|---|
| 1 | `Bjornulf_custom_nodes` | Bjornulf | 综合工具集 | 147.51 MB | [justUmen/Bjornulf_custom_nodes](https://github.com/justUmen/Bjornulf_custom_nodes) | `f43bce3` |
| 2 | `Goohaitools-comfyui` | goohai 孤海 | 图像/视频工具 | 92.22 MB | [goohai/Goohaitools-comfyui](https://github.com/goohai/Goohaitools-comfyui) | `bf748a8` |
| 3 | `ComfyUI_LayerStyle` | chflame163 | 图像合成/图层处理 | 64.47 MB | [chflame163/ComfyUI_LayerStyle](https://github.com/chflame163/ComfyUI_LayerStyle) | `51063f7` |
| 4 | `ComfyUI-enricos-nodes` | erosDiffusion | 综合工具 | 29.83 MB | [erosDiffusion/ComfyUI-enricos-nodes](https://github.com/erosDiffusion/ComfyUI-enricos-nodes) | `e875226` |
| 5 | `ComfyUI_StringOps` | MeeeyoAI | 字符串处理 | 22.32 MB | [MeeeyoAI/ComfyUI_StringOps](https://github.com/MeeeyoAI/ComfyUI_StringOps) | `d683188` |
| 6 | `ComfyUI-Easy-Use` | yolain | 流程简化/综合 | 10.68 MB | [yolain/ComfyUI-Easy-Use](https://github.com/yolain/ComfyUI-Easy-Use) | `f552f40` |
| 7 | `ComfyUI-Apt_Preset` | cardenluo | 预设/批处理（含 `create_any_batch`） | 9.23 MB | [cardenluo/ComfyUI-Apt_Preset](https://github.com/cardenluo/ComfyUI-Apt_Preset) | `fa51815` |
| 8 | `rgthree-comfy` | rgthree | 性能优化/流程控制 | 6.73 MB | [rgthree/rgthree-comfy](https://github.com/rgthree/rgthree-comfy) | `274be26` |
| 9 | `ComfyUI-Impact-Pack` | ltdrdata | 检测/遮罩/上采样 | 6.20 MB | [ltdrdata/ComfyUI-Impact-Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) | `cefd6ec` |
| 10 | `Dapao-Toolbox` | paolaoshi 炮老师 | 综合工具 | 4.74 MB | [paolaoshi/Dapao-Toolbox](https://github.com/paolaoshi/Dapao-Toolbox) | `c52e5dd` |
| 11 | `ComfyUI_BiRefNet_ll` | lldacing | 抠图（BiRefNet） | 4.55 MB | [lldacing/ComfyUI_BiRefNet_ll](https://github.com/lldacing/ComfyUI_BiRefNet_ll) | `5443a2a` |
| 12 | `ComfyUI-EditUtils` | lrzjason | 图像编辑工具 | 4.35 MB | [lrzjason/ComfyUI-EditUtils](https://github.com/lrzjason/ComfyUI-EditUtils) | `f516798` |
| 13 | `ComfyUI-Text_Image-Composite` | ZHO-ZHO-ZHO | 图文合成/透明 PNG | 4.25 MB | [ZHO-ZHO-ZHO/ComfyUI-Text_Image-Composite](https://github.com/ZHO-ZHO-ZHO/ComfyUI-Text_Image-Composite) | `47c1531` |
| 14 | `ComfyUI_Comfyroll_CustomNodes` | Suzie1 | 综合工具 | 3.28 MB | [Suzie1/ComfyUI_Comfyroll_CustomNodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) | `d78b780` |
| 15 | `ComfyUI-KJNodes` | kijai | 视频/图像综合 | 3.19 MB | [kijai/ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | `01cec8f` |
| 16 | `ComfyUI-FeiHou-Toolbox` | FX-FeiHou 肥猴 | 综合工具 | 0.71 MB | [FX-FeiHou/ComfyUI-FeiHou-Toolbox](https://github.com/FX-FeiHou/ComfyUI-FeiHou-Toolbox) | `8ba4700` |
| 17 | `ComfyUI_essentials` | cubiq | 基础工具 | 0.25 MB | [cubiq/ComfyUI_essentials](https://github.com/cubiq/ComfyUI_essentials) | `9d9f4be` |

## 二、按用途分类

| 类别 | 节点 | 说明 |
|---|---|---|
| 综合工具集 | Bjornulf、Easy-Use、enricos-nodes、Apt_Preset、Comfyroll、FeiHou-Toolbox、Dapao-Toolbox、essentials、KJNodes | 覆盖通用流程、批处理、预设 |
| 图像合成/编辑 | LayerStyle、Text_Image-Composite、EditUtils、Goohaitools | 图层、透明 PNG、图文合成 |
| 检测/抠图 | Impact-Pack、BiRefNet_ll | 遮罩、主体检测、背景移除 |
| 流程控制/优化 | rgthree-comfy、StringOps | 性能优化、字符串处理 |

## 三、按作者中文别名

| 作者 | 中文别名 | 节点 |
|---|---|---|
| goohai | 孤海 | Goohaitools-comfyui |
| FX-FeiHou | 肥猴 | ComfyUI-FeiHou-Toolbox |
| paolaoshi | 炮老师 | Dapao-Toolbox |

## 四、备份说明

- **Commit 追溯**：每个节点使用 `git clone --depth 1` 拉取当时的默认分支 HEAD，commit 短哈希记录在上方表格。
- **目录结构**：每个节点一个顶层目录，来源 URL 即该目录的原始仓库。
- **图片保留**：按本次备份要求，含内置示例图片的节点一并保留（Bjornulf、LayerStyle、Goohaitools 等体积较大的目录即因此）。
- **不含模型权重**：本仓库只含节点代码与随仓库的资源文件，不含外部模型文件。
- **单仓库策略**：本仓库为 Kaggle 环境下的 monorepo 备份；本地网络环境仍按「一个节点一个仓库」的规则处理，两种策略并列。

## 五、恢复方式

在 ComfyUI 环境中，将所需节点目录复制到 `ComfyUI/custom_nodes/` 下即可。例如：

```bash
cp -r ComfyUI_LayerStyle /path/to/ComfyUI/custom_nodes/
```

需要恢复原始 git 历史时，按上表来源 URL 重新 clone 对应 commit。
