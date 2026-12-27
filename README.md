# Iris · V24

Iris 是一个可编辑的 Blender 角色工程，包含银白长发、格纹百褶裙、外套和独立配饰。V24 调整了胸廓、骨盆和大腿衔接处的网格，并重新分配了髋部骨骼权重。

## 工程文件

| 文件 | 用途 |
| --- | --- |
| [Iris-V24-Rigged.blend](Iris-V24-Rigged.blend) | 着装及绑定版，建议从这里开始查看完整角色和测试动作。 |
| [Iris-V24-Body.blend](Iris-V24-Body.blend) | 身体网格检查版，默认隐藏衣物，含交付后的本地修改。 |
| [Iris-V24-V15.blend](Iris-V24-V15.blend) | 基于 V15 的静态版本，便于查看和编辑造型。 |

## 打开工程

在 GitHub 文件页点击 **Download raw file** 下载 `.blend`，使用 Blender 5.3.1 打开。贴图已打包在工程中，按 `Z` 选择「材质预览」查看颜色。

## 调整体型和动作

在大纲视图中选择身体网格 `Iris | Taihou body (neutral)`，进入「物体数据属性 → 形态键」。三个以 `V24` 开头的形态键可分别调整胸廓下缘、骨盆与髋侧、髋前与大腿衔接。默认值为 1，调低可减弱对应修正。

绑定版包含第 1 至 61 帧的动作测试。第 21 和 51 帧可检查抬腿时的髋部变形。着装状态使用遮罩隐藏衣物下的部分身体网格。若要在 Blender 中检查完整网格，请先隐藏衣物，再关闭身体的 `Dressed visibility` 遮罩修改器。

## 素材说明

身体以 BaloonyBoi 的 `Taihou1.0` 模型为基础进行改造，头部及部分配件沿用 `JK_74M` 示例中的素材。模型、贴图等第三方材料保留各自的权利归属。本仓库的 [LICENSE](LICENSE) 不替代原素材的许可。

## 许可

© 2026 TANYA · [MITNC-1.0（MIT + NO CLAUDE）](https://github.com/tanyasys/investment-democracy/blob/main/LICENSE)

本许可仅适用于 TANYA 有权授权的部分。其他共有权人的权利及引用材料的原有权利归属不变。使用和再分发时请保留版权声明、许可声明及第 2 条的限制。
