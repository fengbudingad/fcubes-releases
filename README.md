# Fcubes

Fcubes is a twisty puzzle simulator built on the model representation and puzzle mechanisms of pCubes. It extends them with model creation, interactive editing, cutting tools, performance improvements, and cross-platform support.

Fcubes is more than a simulator for operating existing puzzles. It provides a complete workflow for drawing, creating, editing, saving, and exporting twisty puzzle models.

<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/cbd221f9-fa2c-488d-9c11-20103d2e0047" />

<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/3bfe2f80-ad25-4fd3-a8f3-01a4d72bcfb0" />


## Features

Fcubes focuses on shape-modifying puzzles, complex-cut puzzles, planar puzzles, and puzzles with special mechanisms. It provides a unified library and workbench.

### A complete puzzle creation workflow

Fcubes supports the full process of creating a puzzle model:

1. Create the structure using 3D or planar drawing tools.
2. Define the shape, pieces, stickers, axes, cuts, and turning rules in the XML Model Workshop.
3. Open the model in the workbench to inspect, operate, scramble, and validate it.
4. Continue editing an existing model with local cuts, arbitrary cuts, and shape adjustment tools.
5. Save and export the model, then continue using or editing it on another device.

This makes Fcubes a twisty puzzle simulator, model editor, and puzzle creation studio in one application.
<img width="1920" height="911" alt="image" src="https://github.com/user-attachments/assets/f7598b61-950b-412b-be00-eac77ec8ce54" />


### Main features

- Windows desktop application and Android mobile application
- Workbench tabs for opening multiple puzzles at the same time
- Move history, Formula Laboratory, and formula animation export
- Custom bandaging, marks, front and rear views, and side-by-side comparison
- Local cuts, arbitrary cuts, and shape adjustment
- 3D drawing, planar drawing, and XML Model Workshop
- Model import, export, saving, and cross-device transfer
- Unified puzzle library and workbench
- Continuous curved cutting for supported models, extending the original polyline-cut approach used by pCubes
- Automatic in-app update checking and installation
  
## Relationship to pCubes

pCubes provides a large collection of shape-modifying puzzle definitions, cutting methods, turning axes, and special mechanisms. It is an important reference for the Fcubes model library.

TwistyVision has also provided important references for parts of Fcubes geometry, cutting research, and model visualization.

We are grateful to the authors and maintainers of pCubes and TwistyVision for their contributions to twisty puzzle simulation, geometric research, and model creation.

Fcubes converts and adapts relevant models for its runtime while using a unified model format to manage geometry, turns, collision constraints, stickers, initial states, and source information.

Some models are functional reconstructions based on photographs, videos, museum records, or public forum discussions. Their parameters depend on the public references available for each model.

## Puzzle Library and Updates

Fcubes currently reproduces most of the puzzles in the pCubes library. It also includes many puzzles that were missing from the original library, along with recently created and recently updated models.

Fcubes supports continuous curved cutting for supported models, providing curved geometric boundaries instead of approximated polyline cuts. Migration of legacy models to curved cutting is still in progress, so some older models continue to use their original representation.

The simulator, model library, and editing tools will continue to receive improvements and new content. Fcubes can check for, download, and install software updates from within the application.

Suggestions, bug reports, and other feedback are welcome at:

yinlongliad@gmail.com

## Interface Language

Fcubes uses Chinese as the default interface language.

You can switch to English in `Settings → Interface Language`.
<img width="1897" height="901" alt="image" src="https://github.com/user-attachments/assets/1ed6ebf9-b68c-4f8e-a798-802b411b07cd" />

# Fcubes

Fcubes 是一个以 pCubes 的模型表达方式和异型魔方机制为基础，进一步扩展模型创作、交互操作、切割编辑和跨平台使用的魔方模拟器。

Fcubes 不仅可以操作已有魔方，还提供从绘制、建模、修改到导出的完整工作流程。

## 项目特点

Fcubes 主要面向异型魔方、复杂切割魔方、平面魔方和带有特殊机构的魔方模型，提供统一的收藏馆和工作台。

### 完整的魔方创作链路

用户可以在 Fcubes 中完成以下流程：

1. 使用立体绘图或平面绘图创建魔方结构。
2. 通过 XML 模型工坊定义外形、零件、贴纸、转轴、切面和转动规则。
3. 在工作台中操作、观察、打乱和验证模型。
4. 使用局部切割、任意切割和外形调整继续修改已有模型。
5. 保存模型，导出模型文件，并在其他设备上继续使用或编辑。

这使 Fcubes 同时具备魔方模拟器、模型编辑器和魔方创作工作台的功能。

### 主要功能

- Windows 桌面端和 Android 手机版
- 工作台标签页，可同时打开多个魔方
- 轨迹记录、公式实验室和公式动画导出
- 自定义捆绑、标记、前后双视图和左右对比
- 局部切割、任意切割和外形调整
- 立体绘图、平面绘图和 XML 模型工坊
- 模型导入、导出、保存和跨设备迁移
- 统一的模型收藏馆和工作台
- 支持曲线切割，为部分模型提供连续曲线切面
- 软件内自动检查、下载和安装更新

## 与 pCubes 的关系

pCubes 提供了大量异型魔方定义、切割方式、转轴规则和特殊机构，是 Fcubes 模型库的重要参考来源之一。

TwistyVision 为 Fcubes 的部分几何表达、切割研究和模型可视化功能提供了重要参考。

我们感谢 pCubes 和 TwistyVision 的作者与维护者，为异型魔方模拟、几何研究和模型创作提供了重要基础。

Fcubes 对相关模型进行格式转换、运行适配和交互扩展，并使用统一的模型格式管理几何、转动、阻挡、贴纸、初始状态和来源信息。

部分模型来自照片、视频、博物馆资料或公开讨论帖的功能重建。它们用于模拟和研究，具体参数取决于可获得的公开资料。

## 魔方库与持续更新

Fcubes 目前已经复刻了 pCubes 魔方库中的绝大部分魔方，同时额外加入了许多 pCubes 中缺失的模型，以及最近制作和更新的魔方。

对于支持曲线切割的模型，Fcubes 使用连续的曲线几何边界，扩展了 pCubes 原有的折线切割方式。旧版模型仍在持续迁移中，因此部分较早的模型暂时保留原有的切割表达。

模拟器功能、模型库和编辑工具会持续优化和更新。Fcubes 支持在软件内部检查、下载和安装新版本。

如果有建议、问题反馈或模型相关意见，欢迎联系：

yinlongliad@gmail.com
## 界面语言

Fcubes 默认使用中文界面。

可以在「设置 → 界面语言」中切换为英文。
