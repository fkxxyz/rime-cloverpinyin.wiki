# 在 Windows 下使用

下面以 win7 为例截图示范。

## 下载安装小狼毫

来 [rime下载页](https://rime.im/download/) 下载最新版本的小狼毫（注意 Windows XP 只最高只能下载 0.12.0），然后按照提示进行安装。

> - [小狼毫 0.14.3](https://bintray.com/rime/weasel/release)〔[下载](https://dl.bintray.com/rime/weasel/weasel-0.14.3.0-installer.exe)〕〔[更新日志](https://rime.im/release/weasel/)〕〔[历史版本](https://bintray.com/rime/weasel/release)〕〔[0.9.x 版本](https://bintray.com/lotem/rime/Weasel)〕〔[测试频道](https://bintray.com/rime/weasel/testing)〕
>   适用于 Windows 7, Windows 8/8.1, Windows 10
> - [小狼毫 0.12.0](https://bintray.com/rime/weasel/release/0.12.0)〔[下载](https://dl.bintray.com/rime/weasel/weasel-0.12.0.0-installer.exe)〕
>   适用于 Windows XP SP3

如果上述官网无法访问或者访问较慢，我在蓝奏网盘也上传了一份 https://fkxxyz.lanzous.com/b00zm9j5g

## 下载输入方案

来发布页 https://github.com/fkxxyz/rime-cloverpinyin/releases 或 https://fkxxyz.lanzous.com/b00zl958j 下载最新版本的配置文件，如 clover.schema-1.1.0.zip

切换到小狼毫输入法（默认快捷键 Ctrl+Shift，或直接从托盘图标选择）

![](https://www.fkxxyz.com/img/weasel-1.png)

然后右键托盘图标“中”，选择“用户文件夹”

![](https://www.fkxxyz.com/img/weasel-2.png)

然后将你刚刚下载的压缩包解压到这里即可，解压后的效果如下

![](https://www.fkxxyz.com/img/weasel-3.png)

## 切换输入方案

接着找到“输入法设定”

![](https://www.fkxxyz.com/img/weasel-4.png)

在方案选单设定中找到“四叶草简体拼音”并勾选，一般你不需要其它方案了，其它选项可以全部去掉。

然后点“中”

![](https://www.fkxxyz.com/img/weasel-5.png)



## 美观

上述点了“中”之后，会出现界面风格设定，选中你喜欢的颜色。

![](https://www.fkxxyz.com/img/weasel-6.png)

这些设定完成后，会进行自动部署，需要等待半分钟左右，就可以使用了。

更多修改小狼毫的字体、配色方案参考 [官方配置指南--小狼毫](https://github.com/rime/home/wiki/CustomizationGuide#一例定制小狼毫字体字号)

> ### 一例、定制【小狼毫】字体字号
>
> 虽与输入方案无关，也在此列出以作参考。
>
> ```
> # weasel.custom.yaml
> 
> patch:
>   "style/font_face": "明兰"  # 字体名称，从记事本等处的系统字体对话框里能看到
>   "style/font_point": 14     # 字号，只认数字的，不认「五号」、「小五」这样的
> ```
>
> ### 一例、定制【小狼毫】配色方案
>
> 注：这款配色已经在新版本的小狼毫里预设了，做练习时，你可以将文中 `starcraft` 换成自己命名的标识。
>
> ```
> # weasel.custom.yaml
> 
> patch:
>   "style/color_scheme": starcraft    # 这项用于选中下面定义的新方案
>   "preset_color_schemes/starcraft":  # 在配色方案列表里加入标识为 starcraft 的新方案
>     name: 星际我争霸／StarCraft
>     author: Contralisk <contralisk@gmail.com>, original artwork by Blizzard Entertainment
>     text_color: 0xccaa88             # 编码行文字颜色，24位色值，用十六进制书写方便些，顺序是蓝绿红0xBBGGRR
>     candidate_text_color: 0x30bb55   # 候选项文字颜色，当与文字颜色不同时指定
>     back_color: 0x000000             # 底色
>     border_color: 0x1010a0           # 边框颜色，与底色相同则为无边框的效果
>     hilited_text_color: 0xfecb96     # 高亮文字，即与当前高亮候选对应的那部份输入码
>     hilited_back_color: 0x000000     # 设定高亮文字的底色，可起到凸显高亮部份的作用
>     hilited_candidate_text_color: 0x60ffa8  # 高亮候选项的文字颜色，要醒目！
>     hilited_candidate_back_color: 0x000000  # 高亮候选项的底色，若与背景色不同就会显出光棒
> ```
>
> 效果自己看！
>
> 也可以参照这张比较直观的图：
>
> ![img](https://camo.githubusercontent.com/95ec5aa3aa10b6f5d62295a3aea8107933881ca5/687474703a2f2f692e696d6775722e636f6d2f685374793663422e706e67)
>
> 另，此处有现成的配色方案工具供用家调配：
>
> - ~~http://tieba.baidu.com/p/2491103778~~
> - 小狼毫：https://bennyyip.github.io/Rime-See-Me/
> - 鼠须管：https://gjrobert.github.io/Rime-See-Me-squirrel/

如果你无法访问上述现成的配色方案工具，本网站也克隆了一份：

小狼毫： [Rime-See-Me](https://www.fkxxyz.com/Rime-See-Me)

鼠须管： [Rime-See-Me-squirrel](https://www.fkxxyz.com/Rime-See-Me-squirrel)

修改配置文件时要格外[注意](#基本配置)

## 候选横排

候选词默认展示是竖排的，如果你习惯于横排展示候选词，请看 [【小狼毫】外观设定](https://github.com/rime/home/wiki/CustomizationGuide#%E5%B0%8F%E7%8B%BC%E6%AF%AB%E5%A4%96%E8%A7%80%E8%A8%AD%E5%AE%9A)

> #### 【小狼毫】外观设定
>
> 上文已介绍设定字体字号、制作配色方案的方法。
>
> 使用横向候选栏、嵌入式编码行：
>
> ```
> # weasel.custom.yaml
> patch:
>   style/horizontal: true      # 候选横排
>   style/inline_preedit: true  # 内嵌编码（仅支持TSF）
>   style/display_tray_icon: true  # 显示托盘图标
> ```

只需要将   style/horizontal: true  这一行添加到 patch: 的后一行即可，注意开头有两个空格，冒号和true之间也有一个空格，不能多也不能少，如下图所示

![](https://www.fkxxyz.com/img/weasel-7.png)

然后重新部署

![](https://www.fkxxyz.com/img/weasel-8.png)

修改配置文件时要格外[注意](#基本配置)
