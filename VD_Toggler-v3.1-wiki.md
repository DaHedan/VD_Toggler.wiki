# <img width="64" height="64" alt="VDT" src="https://github.com/user-attachments/assets/65090833-0ba9-41f2-b7b8-3d79ce2b9723" /> VD_Toggler v3.1 wiki ![GitHub 版本](https://img.shields.io/badge/release-v3.1.0_alpha-orange??logo=release) ![许可证](https://img.shields.io/github/license/DaHedan/VD_Toggler) ![C#](https://img.shields.io/badge/language-C%23-512BD4)   
VD_Toggler 是一款为触屏设备设计的 Windows 虚拟桌面 UI 工具，支持 Windows 10/11 系统。它是基于 Windows 虚拟桌面制作的 UI 包装。无需依赖键盘，通过触屏或鼠标操作即可轻松使用虚拟桌面（如切换、添加、关闭桌面等），提升触屏设备上的多桌面操作效率。

此工具采用 C#（WPF .NET 8.0） 编写，使用 WPF 框架（.NET 8.0），安装包使用 Inno Setup 打包。本项目采用 MIT 许可证，详情参见 [LICENSE 文件](https://github.com/DaHedan/VD_Toggler/blob/main/LICENSE)。

* 此工具仅供非商业使用，用户需自行承担使用过程中的风险（如程序异常、设备问题等），作者不对任何直接或间接损失负责。
* 此工具仅在用户本地存储配置数据，不会收集、上传任何用户信息。
* 若需二次分发或商用，需提前联系作者获得授权。
***

## 📦 安装指南 ![支持系统](https://img.shields.io/badge/OS-Windows_10/11-blue??logo=windows)
**1. 获取安装包：***（v3.1.0版本目前处于内测状态）*  
* 64 位系统：
  * 在系统上自行安装 .NET 8.0（下载更清洁的软件包）：
    * 压缩包（解压后运行 VD_Toggler.exe 直接使用）：[VD_Toggler_3.1_alpha_x64.zip](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x64.zip)
    * 安装包（运行安装包安装后使用）：[VD_Toggler_3.1_alpha_x64_Setup.exe](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x64_Setup.exe)
  * 不在系统上自行安装 .NET 8.0（下载自包含版本的软件包）：
    * 压缩包（解压后运行 VD_Toggler.exe 直接使用）：[VD_Toggler_3.1_alpha_x64_selfcontained.zip](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x64_selfcontained.zip)
    * 安装包（运行安装包安装后使用）：[VD_Toggler_3.1_alpha_x64_Setup_selfcontained.exe](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x64_selfcontained_Setup.exe)
* Windows 32位系统：  
  * 在系统上自行安装 .NET 8.0（下载更清洁的软件包）：
    * 压缩包（解压后运行 VD_Toggler.exe 直接使用）：[VD_Toggler_3.1_alpha_x86.zip](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x86.zip)
    * 安装包（运行安装包安装后使用）：[VD_Toggler_3.1_alpha_x86_Setup.exe](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x86_Setup.exe)
  * 不在系统上自行安装 .NET 8.0（下载自包含版本的软件包）：
    * 压缩包（解压后运行 VD_Toggler.exe 直接使用）：[VD_Toggler_3.1_alpha_x86_selfcontained.zip](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x86_selfcontained.zip)
    * 安装包（运行安装包安装后使用）：[VD_Toggler_3.1_alpha_x86_Setup_selfcontained.exe](https://github.com/DaHedan/VD_Toggler/releases/download/v3.1.0-alpha/VD_Toggler_3.1_alpha_x86_selfcontained_Setup.exe)
* 其他版本：
  * [VD_Toggler v2.2.0](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.2.0)
  * [VD_Toggler v2.1.1](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.1.1)
  * [VD_Toggler v2.0.1](https://github.com/DaHedan/VD_Toggler/releases/tag/v2.0.1)

**2. 安装步骤：**
* 若使用安装包（.exe）：双击运行安装程序，按提示点击。
  * 第一页：仔细阅读并同意用户协议，点击“**下一步(N)**”。
  * 第一页：点击“**下一步(N)**”。
  * 第二页：点击“**浏览(R)...**”按钮，在弹出的窗口中选择好安装位置，点击“**下一步(N)**”。
  * 第三页：可选择是否**创建桌面快捷方式**，点击“**下一步(N)**”。等待进度条完成安装。
  * 第四页：点击“**安装**”，等待进度条完成安装。
  * 第五页：可选择是否**安装完成后运行 VD_Toggler**和是否**打开使用说明**(使用说明也在安装目录中)点击“**完成按钮**”按钮即可完成安装。
* 若使用压缩包（.zip）：解压到不需要管理员权限的任意文件夹，直接运行文件夹中的主程序 **VD_Toggler.exe** 即可。

## 🖥️ 使用方法
### 主程序
1. 运行主程序后，屏幕会显示两个半透明图标 <img width="16" height="16" alt="L1" src="https://github.com/user-attachments/assets/007ab724-7ac6-469e-8e90-d4c8b9909285" /> <img width="16" height="16" alt="R1" src="https://github.com/user-attachments/assets/987dd230-14f8-4d58-b3bf-6c48e97c1621" /> ，点击 <img width="16" height="16" alt="L1" src="https://github.com/user-attachments/assets/007ab724-7ac6-469e-8e90-d4c8b9909285" /> 或 <img width="16" height="16" alt="R1" src="https://github.com/user-attachments/assets/987dd230-14f8-4d58-b3bf-6c48e97c1621" /> 按钮：切换虚拟桌面（_等效于 Win + Ctrl + ←/→_）。

> 当处于第一个桌面时不会出现 <img width="16" height="16" alt="L1" src="https://github.com/user-attachments/assets/007ab724-7ac6-469e-8e90-d4c8b9909285" /> 按钮，当处于最后一个桌面时 <img width="16" height="16" alt="R1" src="https://github.com/user-attachments/assets/987dd230-14f8-4d58-b3bf-6c48e97c1621" /> 按钮会变成 <img width="16" height="16" alt="RA" src="https://github.com/user-attachments/assets/f7db212e-d30f-4479-ba32-6ced64bd0103" /> 按钮。

2. 右击 / 长按 <img width="16" height="16" alt="L1" src="https://github.com/user-attachments/assets/007ab724-7ac6-469e-8e90-d4c8b9909285" /> 或 <img width="16" height="16" alt="R1" src="https://github.com/user-attachments/assets/987dd230-14f8-4d58-b3bf-6c48e97c1621" /> 按钮：展开隐藏功能面板（_此时点击 <img width="16" height="16" alt="L1" src="https://github.com/user-attachments/assets/007ab724-7ac6-469e-8e90-d4c8b9909285" /> / <img width="16" height="16" alt="R1" src="https://github.com/user-attachments/assets/987dd230-14f8-4d58-b3bf-6c48e97c1621" /> 可收起面板_）：  

| 选项 | 功能描述 | 等效快捷键 |
| :--- | :--- | :--- |
| <img width="128" height="32" alt="S" src="https://github.com/user-attachments/assets/0bfd0e13-6e1f-4ea1-a31e-47556a549b8a" /> | 打开配置工具，对应用进行自定义设置 | - |
| <img width="128" height="32" alt="W" src="https://github.com/user-attachments/assets/3159be77-b44c-4dcf-b33a-94e686021f29" /> | 显示所有桌面及应用缩略图 | Win + Tab |
| <img width="128" height="32" alt="A" src="https://github.com/user-attachments/assets/3ff2a322-dfac-4cca-ad93-f698f3d5f9de" /> | 新建一个虚拟桌面 | Win + Ctrl + D |
| <img width="128" height="32" alt="X" src="https://github.com/user-attachments/assets/eb760515-a6e1-4059-a77e-c6b0e34d134c" /> | 关闭当前虚拟桌面 | Win + Ctrl + F4 |
| <img width="128" height="32" alt="H" src="https://github.com/user-attachments/assets/ddccdb60-c705-4f2a-8600-8cfbcf0e8ad8" /> | 将按钮收起到屏幕左侧 / 右侧 / 中央的悬浮球<img width="8" height="16" alt="B2" src="https://github.com/user-attachments/assets/ff487060-29fb-49b4-964a-da9a24c14c08" /> / <img width="8" height="16" alt="B1" src="https://github.com/user-attachments/assets/65ae5b63-e31c-4e6c-9617-a4b54e84d1b3" /> / <img width="16" height="16" alt="B3" src="https://github.com/user-attachments/assets/9b5a6e31-33ce-41fa-ad6a-decc0e8c8101" />（悬浮球可拖动，点击可恢复按钮显示）| - |
| <img width="128" height="32" alt="C" src="https://github.com/user-attachments/assets/fc065991-c1ae-4d59-b8d8-5de15b783391" /> | 关闭 VD_Toggler 工具 | - |

### 配置工具
用于对工具进行自定义设置，支持以下设置：
1. 按钮布局调整：
    * 拖动桌面上的按钮图标至任意位置，保存后生效。
2. 主界面的功能设置：

<img width="280" height="210" alt="VDT_Cfg1" src="https://github.com/user-attachments/assets/e7c15be6-5b84-4e8f-b639-c86ae6c5e330" />
<img width="280" height="210" alt="VDT_Cfg2" src="https://github.com/user-attachments/assets/96a5ea8d-cce5-4934-86b5-545256a56fac" />
<img width="280" height="210" alt="VDT_Cfg3" src="https://github.com/user-attachments/assets/d86dbe7e-b7db-4759-bf9e-0da1e63a41b0" />

| 界面 | 配置项 | 说明 |
| :--: | :--: | :-- |
| **功能** | 自动静音 | 选择切换桌面后是否自动静音 |
| **功能** | 自动熄屏 | 选择切换桌面后是否自动熄屏休眠 |
| **功能** | 自动快捷键 | 设置切换桌面前模拟触发键盘快捷键（最多添加 4 个，执行时从左到右开始按下） |
| **视图** | 隐藏 > 选择悬浮球模式 | 选择隐藏时的悬浮球在屏幕左侧或右侧或悬浮 |
| **视图** | 隐藏 > 一次切换桌面操作后 | 执行一次切换桌面后，<img width="16" height="16" alt="L1" src="https://github.com/user-attachments/assets/007ab724-7ac6-469e-8e90-d4c8b9909285" /> <img width="16" height="16" alt="R1" src="https://github.com/user-attachments/assets/987dd230-14f8-4d58-b3bf-6c48e97c1621" /> 按钮是否立即消失（_支持 **隐藏** 或 **退出** 两种消失方式_） |
| **视图** | 图形 > 按钮缩放 | 调整三个圆形按钮的大小 |
| **视图** | 图形 > 不透明度 | 调整三个圆形按钮的不透明度 |
| **视图** | 文字 > 按钮缩放 | 调整六个文字按钮的大小 |
| **视图** | 文字 > 不透明度 | 调整六个文字按钮的不透明度 |
| **视图** | 将按钮放在屏幕 | 选择按钮出现在哪个显示器上 |
| **关于** | | 查看此工具的相关信息 |
* 主界面底部按钮：
  * 确定：保存当前配置并生效。
  * 取消：放弃当前修改，保留原有配置（有弹窗确认）。
  * 复原：恢复所有配置为默认值（有弹窗确认）。

## 🗂️ 文件结构说明
项目目录包含以下关键文件 / 文件夹：  
  * img\：存放工具调用的图片资源。
  * App.xaml / App.xaml.cs: 应用入口，启动 MainWindow。
  * MainWindow.xaml: 悬浮 UI，声明了大量 Converter 资源，绑定按钮尺寸/位置/不透明度等。
  * MainWindow.xaml.cs: 主逻辑。
  * PositionSettings.cs: 配置对象 + 读写 positions.json、快照与恢复。
  * ConfigWindow.xaml(.cs): 配置窗口。
  * AudioHelper.cs: 通过 CoreAudio COM 接口设置主音量静音。
  * DisplayHelper.cs: 通过 PostMessage(WM_SYSCOMMAND/SC_MONITORPOWER) 熄屏。
  * DisplayMonitorHelper.cs：保证按钮跨显示器应用。
  * RegistryMonitor.cs: 轻量注册表变更监视器。
  * CancelConfirmWindow.xaml(.cs): 关闭配置窗口未保存时的确认弹窗。
  * RestoreConfirmWindow.xaml(.cs): 恢复默认配置的确认弹窗。
  * AssemblyInfo.cs: 主题资源查找提示（WPF 标配）。
  * KeysProvider.cs: 组合框可选键位列表（常用控制键/修饰键/字母/数字/F1~F12/导航/小键盘/符号）。
  * KeyToDisplayConverter.cs: 键位到友好显示文本。
  * IntToBoolConverter.cs: int（模式/枚举值）与 bool（单选框）之间转换。
  * ButtonSizeScaledConverter.cs: 按屏高和 scale 计算按钮宽高。
  * CenterLeftConverter.cs / CenterTopConverter.cs: 以屏宽/高、比例和 scale 计算中心定位（按钮 1/2/3）。
  * Button3LeftByModeConverter.cs / Button3TopByModeConverter.cs / Button3WidthConverter.cs: 按按钮 3 模式（贴边/自由）计算 Left/Top/Width。
  * LeftByWidthMultiConverter.cs / TopByHeightMultiConverter.cs: 按屏宽/高与比例计算按钮 4~9 的 Left/Top。

## 📄 配置文件 positions.json 说明  
|行数|名称|作用|
|:--:|:---|:---|
|1|**Button1LeftRatio**|按钮1的水平位置（中心点相对屏幕宽度的比例）|
|2|**Button1LeftRatio**|按钮2的水平位置（中心点相对屏幕宽度的比例）|
|3|**Buttons12TopRatio**|按钮1与按钮2共享的垂直位置（中心点相对屏幕高度的比例）|
|4|**Button3Mode**|悬浮球模式。0=自由；1=贴右；2=贴左。|
|5|**Buttons12PostAction**|虚拟桌面切换完成后的后续操作。0=无；1=执行“隐藏”；2=执行“退出”|
|6|**Buttons1To3Scale**|图形按钮缩放（高度基于屏幕高/12）|
|7|**Buttons1To3Opacity**|图形按钮不透明度|
|8|**Button3TopRatio_LeftEdge**|悬浮球贴左模式下的垂直位置|
|9|**Button3TopRatio_RightEdge**|悬浮球贴右模式下的垂直位置|
|10|**Button3LeftRatio_Free**|自由模式下悬浮球中心点水平位置比例|
|11|**Button3TopRatio_Free**|自由模式下悬浮球中心点垂直位置比例|
|12|**Buttons4To9Scale**|文字按钮缩放（高度基于屏幕高/20；宽度基于屏幕宽/9|
|13|**Buttons4To9Opacity**|文字按钮不透明度|
|14|**Buttons4to9LeftRatio**|按钮4~9共享的水平位置（中心点相对屏幕宽度的比例）|
|15|**Button4TopRatio**|按钮4的垂直位置（中心点相对屏幕高度的比例）|
|16|**Button5TopRatio**|按钮5的垂直位置（中心点相对屏幕高度的比例）|
|17|**Button6TopRatio**|按钮6的垂直位置（中心点相对屏幕高度的比例）|
|18|**Button7TopRatio**|按钮7的垂直位置（中心点相对屏幕高度的比例）|
|19|**Button8TopRatio**|按钮8的垂直位置（中心点相对屏幕高度的比例）|
|20|**Button9TopRatio**|按钮9的垂直位置（中心点相对屏幕高度的比例）|
|21|**AutoMuteOnVDChange**|切换桌面后是否自动静音。0=否，1=是。|
|22|**AutoTurnOffScreen**|切换桌面后是否熄屏。0=否，1=是。|
|23|**PreSwitchKey1**|切换桌面前模拟触发键盘快捷键1|
|24|**PreSwitchKey2**|切换桌面前模拟触发键盘快捷键2|
|25|**PreSwitchKey3**|切换桌面前模拟触发键盘快捷键3|
|26|**PreSwitchKey4**|切换桌面前模拟触发键盘快捷键4|
|27|**TargetMonitorDeviceName**|按钮应用的显示器|

## 📌 猜你想问（FAQ）
1. **Q：为什么切换桌面有很大的延迟？**  
  A：有些版本的 Windows 11 切换虚拟桌面时的动画会有一些延迟，可通过“设置→辅助功能→视觉效果→动画效果→关”关闭 Windows 动画解决。

2. **Q：支持 Windows 7 或更早版本系统吗？**  
  A：不支持，工具仅适配 Windows 10/11 的虚拟桌面 API。

3. **Q：如何完全卸载工具？**  
  A：安装包安装的可以通过“控制面板→程序和功能”列表右击此程序，点击“卸载”即可；压缩包解压使用的，直接删除解压后的文件夹即可。配置文件 positions.json 也会删除。

4. **Q：为什么安装时弹窗显示未知发布者？**  
  A：由于作者目前没有购买代码签名证书（CA 数字签名）的经济能力，本软件安装包在 Windows 系统的 UAC 弹窗中可能显示为“未知发布者”。若您从本官方仓库下载，可以放心安装和使用。

5. **Q：发现Bug或有其他问题？**  
  A：欢迎提交 [GitHub Issue](https://github.com/DaHedan/VD_Toggler/issues) 或 [Gitee Issue](https://gitee.com/DaHedan/VD_Toggler/issues)，作者看到后会尽快修改。