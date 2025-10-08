# <img width="64" height="64" alt="VDT" src="https://github.com/user-attachments/assets/65090833-0ba9-41f2-b7b8-3d79ce2b9723" /> VD_Toggler v2.2 wiki ![GitHub 版本](https://img.shields.io/badge/release-v2.2.0-blue??logo=release) ![许可证](https://img.shields.io/github/license/DaHedan/VD_Toggler) ![Python](https://img.shields.io/badge/Language-Python-orange.svg)   
VD_Toggler 是一款为触屏设备设计的 Windows 虚拟桌面 UI 工具，支持 Windows 10/11 系统。它是基于 Windows 虚拟桌面制作的 UI 包装。无需依赖键盘，通过触屏或鼠标操作即可轻松使用虚拟桌面（如切换、添加、关闭桌面等），提升触屏设备上的多桌面操作效率。

此工具采用 Python 3.10 编写，发行版使用 Nuitka==2.7.14 打包。本项目采用 MIT 许可证，详情参见 [LICENSE 文件](https://github.com/DaHedan/VD_Toggler/blob/main/LICENSE)。

* 此工具仅供非商业使用，用户需自行承担使用过程中的风险（如程序异常、设备问题等），作者不对任何直接或间接损失负责。
* 此工具仅在用户本地存储配置数据，不会收集、上传任何用户信息。
* 若需二次分发或商用，需提前联系作者获得授权。
***

## 📦 安装指南 ![支持系统](https://img.shields.io/badge/OS-Windows_10/11-blue??logo=windows)
**1. 获取安装包：***（v2.2.0版本目前处于最终测试状态，即将发布）*  
* 64 位系统：
  * 压缩包（解压后直接使用）：[VD_Toggler_2.2.0_x64.zip](https://github.com/DaHedan/VD_Toggler/releases/download/v2.2.0/VD_Toggler_2.2.0_x64.zip)
  * 安装包（安装后使用）：[VD_Toggler_2.2.0_x64_set_up.exe](https://github.com/DaHedan/VD_Toggler/releases/download/v2.2.0/VD_Toggler_2.2.0_x64_set_up.exe)
* 32 位系统：
  * 压缩包（解压后直接使用）：[VD_Toggler_2.2.0_x86.zip](https://github.com/DaHedan/VD_Toggler/releases/download/v2.2.0/VD_Toggler_2.2.0_x86.zip)
  * 安装包（安装后使用）：[VD_Toggler_2.2.0_x86_set_up.exe](https://github.com/DaHedan/VD_Toggler/releases/download/v2.2.0/VD_Toggler_2.2.0_x86_set_up.exe)
* 其他版本：
  * [VD_Toggler v2.1.1](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.1.1)
  * [VD_Toggler v2.0.1](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.0.1)
  * 测试版本：  
    * [VD_Toggler v2.2.0-rc](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.2.0-rc)
    * [VD_Toggler v2.2.0-beta](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.2.0-beta)
    * [VD_Toggler v2.2.0-alpha](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.2.0-alpha)

**2. 安装步骤：**
* 若使用安装包（.exe）：双击运行安装程序，按提示点击。
  * 第一页：点击“**下一步**”。
  * 第二页：点击“**浏览...**”按钮，在弹出的窗口中选择好安装位置，点击“**确定**”；可选择是否**创建桌面快捷方式**和是否**安装完成后运行 VD_Toggler**；点击“**安装**”。
  * 第三页：等待进度条完成安装。
  * 第四页：点击“**完成按钮**”按钮即可完成安装。
* 若使用压缩包（.zip）：解压到任意目录，直接运行文件夹中的主程序 **VD_Toggler.exe** 即可。

## 🖥️ 使用方法
### 主程序（VD_Toggler）
1. 运行主程序后，屏幕会显示两个半透明图标<img width="62" height="27" alt="主按钮1" src="https://github.com/user-attachments/assets/8869dcdb-9cdf-48a5-8744-b45d70779c7b" />，点击 **<** 或 **>** 按钮：切换虚拟桌面（_等效于 Win + Ctrl + ←/→_）。

> 当处于第一个桌面时不会出现 **<** 按钮，当处于最后一个桌面时 **>** 按钮会变成 **+** 按钮。<img width="62" height="27" alt="主按钮2" src="https://github.com/user-attachments/assets/899c7b9a-9a4f-4697-9fba-fd83342201cd" />

2. 右击 / 长按 **<** 或 **>** 按钮：展开隐藏功能面板（_点击 **<**/**>** 可收起面板_）：  
  <img width="115" height="214" alt="全部按钮" src="https://github.com/user-attachments/assets/8ec6478e-b45c-4e44-8507-11dc9f5843f9" />

| 选项 | 功能描述 | 等效快捷键 |
| :--- | :--- | :--- |
| 退出 | 关闭 VD_Toggler 工具 | - |
| 隐藏 | 将按钮收起到屏幕左 / 右侧的半圆形悬浮球（点击悬浮球可恢复） <img width="14" height="28" alt="隐藏1" src="https://github.com/user-attachments/assets/cefb7c31-2da4-405f-8cb3-be258e8945e1" />/ <img width="27" height="28" alt="隐藏2" src="https://github.com/user-attachments/assets/b6b2171d-9f1a-4078-980f-284066fba48b" /> | - |
| 关闭桌面 | 关闭当前虚拟桌面 | Win + Ctrl + F4 |
| 添加桌面 | 新建一个虚拟桌面 | Win + Ctrl + D |
| 查看全部 | 显示所有桌面及应用缩略图 | Win + Tab |
| 设置 | 打开配置工具（VDT_cfg），对工具进行自定义设置 | - |

### 配置工具（VDT_cfg）
用于对工具进行自定义设置，支持以下设置：
1. 按钮布局调整：
    * 拖动桌面上的按钮图标至任意位置，保存后生效。
2. 主界面的功能设置：

<img width="431" height="299" alt="cfg1" src="https://github.com/user-attachments/assets/fab62b60-a553-412c-bec3-3c0979d8a291" /> <img width="431" height="299" alt="cfg2" src="https://github.com/user-attachments/assets/e4678149-1b26-472d-9423-5302007986d8" />

| 界面 | 配置项 | 说明 |
| :--: | :--: | :-- |
| **功能** | 瞬匿模式 | 执行一次切换桌面后，**<**/**>** 按钮是否立即消失（_支持 **隐藏** 或 **退出** 两种消失方式_） |
| **功能** | 自动静音 | 切换桌面时是否自动静音 |
| **功能** | 自动熄屏 | 切换桌面时是否自动熄屏休眠 |
| **功能** | 附加快捷键 | 切换桌面时模拟触发键盘快捷键（最多添加 4 个，执行时从左到右开始按下） |
| **UI** | 模式选择 | 选择**左侧**或**右侧**的两套按钮布局，以及决定隐藏时的悬浮球是否贴边 |
| **UI** | 按钮大小 | 调整主程序 UI 按钮的大小（数值为默认值的倍数） |
| **UI** | 按钮不透明度 | 分别调整图形按钮和文字的不透明度 |
| **UI** | 隐藏移速 | 按钮隐藏时移动到屏幕边缘的动画速度（数值为默认值的倍数） |
* 主界面底部按钮：
  * 确定：保存当前配置并生效。
  * 取消：放弃当前修改，保留原有配置。
  * 复原：恢复所有配置为默认值。

## 📺 演示视频
[<img width="405" height="270" alt="v2.2视频" src="https://github.com/user-attachments/assets/4abb6b14-413a-451a-8819-00171cb98075" />](https://www.bilibili.com/video/BV1pExjzvEaD/)

## 🗂️ 文件结构说明
项目目录包含以下关键文件 / 文件夹：  
* data/data.csv：存储主程序的配置信息，即VDT_cfg程序修改的文件。
* else/：存放data.csv的备份文件以供VDT_cfg的复原功能使用。
* img/：存放工具调用的图片资源。
* VD_Toggler_2.2.0.py：主程序源代码。
* VDT_cfg_2.2.0.py：配置工具源代码。

## 📄 数据文件data.csv说明  
（2-13行UI窗口的位置数据为关于屏幕的比例）
|行数|第1列|第2列|第3列|第4列|
|:--:|:---|:---|:---|:---|
|1|1为右侧按钮布局，2为左侧按钮布局|0为悬浮球贴边，1为悬浮球自由移动|
|2|**WIN_HEIGHT_1**|右侧主按钮及悬浮球的垂直位置|左侧主按钮及悬浮球的垂直位置|
|3|**win1_x**|右侧win1（<）窗口的水平位置|左侧win1（<）窗口的水平位置|
|4|**win2_x**|右侧win2（>）窗口的水平位置|左侧win2（>）窗口的水平位置|
|5|**win3_x**|右侧win3（悬浮球）自由移动时的水平位置|左侧win3（悬浮球）自由移动时的水平位置|
|6|**col_x**|右侧按钮组（win4-win9）的水平位置|左侧按钮组（win4-win9）的水平位置|
|7|**h_y**|右侧win4（隐藏）的垂直位置|左侧win4（隐藏）的垂直位置|
|8|**c_y**|右侧win5（退出）的垂直位置|左侧win5（退出）的垂直位置|
|9|**a_y**|右侧win6（添加桌面）的垂直位置|左侧win6（添加桌面）的垂直位置|
|10|**x_y**|右侧win7（关闭桌面）的垂直位置|左侧win7（关闭桌面）的垂直位置|
|11|**w_y**|右侧win8（查看全部）的垂直位置|左侧win8（查看全部）的垂直位置|
|12|**s_y**|右侧win9（设置）的垂直位置|左侧win9（设置）的垂直位置|
|13|**win3_y**|右侧win3（悬浮球）自由移动时的垂直位置|左侧win3（悬浮球）自由移动时的垂直位置|
|14|瞬匿模式，0为关闭，1为开启|瞬匿方式，1为隐藏，2为退出|
|15|UI按钮大小在基础上的缩放倍数|隐藏时主按钮动画速度在基础上的倍数|图形按钮的不透明度|文字按钮的不透明度|
|16|自动静音模式，0为关闭，1为开启|
|17|快捷键1|快捷键2|快捷键3|快捷键4|

## 📚 依赖库说明
项目基于 Python 开发，依赖以下标准库和第三方库：  
* 标准库：os、sys、tkinter、subprocess、shutil、tempfile、ctypes
* 第三方库：
  * PyAutoGUI==0.9.54（模拟键盘鼠标操作）
  * Pillow==10.1.0（图片处理）
  * pyvda==0.5.0（虚拟桌面管理）
  * pycaw==20240210（音频控制）
  * comtypes==1.4.11（Windows 组件交互）

## 📌 猜你想问（FAQ）
1. **Q：支持 Windows 7 或更早版本系统吗？**  
  A：不支持，工具仅适配 Windows 10/11 的虚拟桌面 API。

2. **Q：如何完全卸载工具？**  
  A：安装包安装时不会修改注册表，所以“控制面板→程序和功能”列表中没有此程序，直接删除安装目录即可（配置文件data.csv会随目录删除）。

3. **Q：为什么下载的文件报毒了？**  
  A：由于打包方式及没用数字签名等技术原因，可能会被一些杀毒软件误报为病毒。如果您从本官方仓库下载，可以放心使用。

4. **Q：发现Bug或有其他问题？**  
  A：欢迎提交 [GitHub Issue](https://github.com/DaHedan/VD_Toggler/issues) 或 [Gitee Issue](https://gitee.com/DaHedan/VD_Toggler/issues)，作者看到后会尽快修改。