# 1. Installing on Mac
一旦[下载安装包](https://www.soapui.org/downloads/soapui.html)，安装相当的简单，双击安装程序，准备安装后，只需要几秒钟，就可以看到开始界面。

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-setup-start_new.png)

点击【下一步】继续，你将被要求接受我们的许可协议。

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-setup-soapui-lic-agreement_new.png)

接受并点击【下一步】，你就可以选择目标文件夹，默认的位置是/Applications，但是你可以更改。

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-dest-install-folder_new.png)

下一步给你机会，包括额外的组件，SoapUI源码文件及Hermes安装。

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-install-components_new.png)

在安装SoapUI中的JDBC驱动程序，jars包括在额外的选项中(当然没有可用的源文件)

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-setup-tutorials_new.png)

之后，出现一个窗口，会被询问选择是否需要创建桌面图标，如果jxbrowser应该被禁用。从版本SoapUI 3.6-beta2开始，JxBrowser工作在mac中，但是仍然有一个遗留的问题：如果打开的浏览器显示在最前面的问题

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-select-additional_new.png)

最后，下一步操作，开始安装

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-setup-installing_new.png)

最多几分钟之后，安装完成，你可以看到下面屏幕

![](https://www.soapui.org/soapui/media/images/stories/Getting_Started/installing/mac-setup-wizard-finished_new.png)

你现在可以使用SoapUI.

# 2. Installation problems
1. 如果你安装的SoapUI在Mac中没有响应时，尝试下面的步骤去解决这个问题：
在soapui-settings.xml文件中加上或更新下面的内容：
<con:setting id="UISettings@disable-browser">true</con:setting>
2. 如果还是不工作，启动SoapUI Pro，添加下面的参数到命令行中：
-Dsoapui.jxbrowser.disable=true
3. 另外你可以导航到SoapUI*.app，做"Show Package Info"(从弹出菜单)。
然后你可以看到内容目录。打开Info.plist文件进行编辑，在这里你可以添加：
<key>soapui.jxbrowser.disable</key>
<string>true</string>
4. 我们也看到一些问题，SoapUI在Mac安装时GateKeeper是有效的。因此排除冲突的可能，关闭GateKeeper并尝试启动SoapUI

此外，如果你想改变SoapUI或SoapUI Pro中的外观看起来更像 一台Mac应用程序，更改以下设置：
1. 打开File > Preferences > UI Settings选项卡
2. 勾选"Use native look & feel"
3. 重启SoapUI Pro

# Install from zip file
从Zip文件中安装，你需要zip文件版本。

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/download.png)

* 点击Mac OS X (不包括Java)去下载
* 打开下载的压缩包(如果它不是自动完成)
* 打开SoapUI目录
* 打开bin目录
* 找到soapui.sh文件

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/sh.png)

* 重命名文件为soapui.command

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/command.png)

* 双击soapui.command去运行soapUI

# Install Java
最有可能你要使用zip文件安装，是因为你已经安装了Java。
如果你没有的话，你要被要求安装Java:

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/01_prompt.png)

* 点击安装
你将被接受许可协议：

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/02_agreement.png)

* 点击【同意】
下载Java包

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/03_download.png)

下载完成后，自动开始安装

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/04_install.png)

安装完成后，你可以关闭安装

![](https://www.soapui.org/soapui/media/images/soapuios/install/mac/zip/05_installed.png)

点击【OK】
