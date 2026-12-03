![短肽 cryo-EM 结构存档助手](assets/readme-banner.png)

# 短肽 cryo-EM 结构存档助手

**整理实验参数 → 准备 OneDep 表单 → 核对保存结果。**

面向化学合成线性短肽及其装配体的存档技能包，附只读参数检查器。支持单颗粒与螺旋重构的 **EMDB / PDB** 存档准备，也支持先提交地图、后关联模型。

[下载 v0.1.0 技能包](https://github.com/upcczy/cryoem-peptide-deposition/releases/download/v0.1.0/cryoem-peptide-deposition-0.1.0.zip) · [安装说明](INSTALL.md) · [便携手册](https://github.com/upcczy/cryoem-peptide-deposition/releases/download/v0.1.0/cryoem-peptide-deposition-0.1.0-handbook.md)

## 能帮你做什么

| 环节 | 主要功能 |
|---|---|
| 整理参数 | 读取 log、shottest、mdoc、MRC 头、FSC XML 和 PDB，提取信息并标记来源、缺项与冲突。 |
| 准备表单 | 整理序列、端基、制样、采集和重构信息，生成 OneDep 逐字段填写内容。 |
| 核对结果 | 按授权填写并普通保存页面，读回字段，交付实际保存值与来源的审核表。 |

## 开始使用

1. 下载并解压完整技能包，按 [安装说明](INSTALL.md) 配置；安装前检查同名技能。
2. 准备本批样品信息、采集记录、最终地图及处理结果。
3. 安装后调用：

```text
$cryoem-peptide-deposition
整理本批存档资料，列出拟填参数、来源和缺项；按我的授权填写并保存 OneDep，生成审核表。
```

网页操作需要当前环境提供浏览器工具和网站登录。没有浏览器时，输出可粘贴的表单内容；默认停在用户审核处，不执行正式提交。

## 只检查本地文件

Python 3.10+，仅使用标准库；读取原文件，输出 JSON：

```bash
python scripts/inspect_inputs.py --log actual.log --mdoc movie.mdoc --map primary.mrc
```

按已有资料选择参数，完整选项见 `python scripts/inspect_inputs.py --help`。MRC 默认仅检查头部。

## 详细资料

- [OneDep 字段指南](references/onedep-field-guide.md) · [采集参数指南](references/acquisition-metadata.md)
- [条目与审核模板](assets/new-deposition-template.md) · [合成示例](examples/synthetic-deposition.md)
- [JEOL CRYO ARM 300 与载网参考](references/jeol-cryoarm300-default-profile.md)：可选默认值与本批实测值分别记录。

文件检查与表单保存不等于数据库接受提交；最终字段要求以存档网站为准。
