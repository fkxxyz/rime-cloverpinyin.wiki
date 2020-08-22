# 在 Linux 下使用

在 linux 下使用该输入方案，需要安装 rime，首先需要安装一个输入法平台，有三个选择 ibus、fcitx、fcitx5，我个人推荐最新一代的 fcitx5。

下面分别介绍在这三个输入法平台的安装方法，任选其一即可，有些发行版默认安装好了某个輸入法平台，那么你可以在那基础上安装相应的 rime。

- [安装rime](#安装rime)
  - [基于ibus](#基于ibus)
  - [基于fcitx](#基于fcitx)
  - [基于fcitx5](#基于fcitx5)
- [安装该输入法](#安装该输入法)
  - [下载并解压](#下载并解压)
  - [切换到该输入方案](#切换到该输入方案)

## 安装rime

### 基于ibus

请参考 [ibus-rime安装和构建](https://github.com/rime/home/wiki/RimeWithIBus)

然后，[安装该输入方案](#安装该输入方案)

---

### 基于fcitx

引用自 [archwiki](https://wiki.archlinux.org/index.php/Fcitx_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87))

> [Fcitx](https://en.wikipedia.org/wiki/Fcitx) (Flexible Input Method Framework) ──即小企鹅输入法，它是一个以 GPL 方式发布的[输入法](https://en.wikipedia.org/wiki/Input_method)平台,可以通过安装引擎支持多种输入法，支持简入繁出，是在 Linux 操作系统中常用的中文输入法。它的优点是，短小精悍、跟程序的兼容性比较好。 

#### 安装 fcitx

在 archlinux 下：

```shell
pacman -S fcitx fcitx-qt5 fcitx-configtool
```

然后配置 fcitx 的环境变量

在 ~/.xprofile 写入

```shell
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS="@im=fcitx"

export LANG="zh_CN.UTF-8"
export LC_CTYPE="zh_CN.UTF-8"
```

其他发行版的安装参见 [小企鹅官网安装配置方法](https://fcitx-im.org/wiki/Install_and_Configure/zh-hans)

安装和配置完成后，记得重新登录桌面使之生效。

#### 安装 rime

在 archlinux 下，安装 rime：

```shell
pacman -S fcitx-rime
```

其他发行版请用相应的包管理器安装，或编译安装 [fcitx-rime](https://github.com/fcitx/fcitx-rime)，详见 https://rime.im/download/

另外别忘了 [rime-prelude](https://github.com/rime/rime-prelude) （archlinux会被依赖自动安装，别的发行版不一定）

然后打开小企鹅的设置，添加“中州韻”到输入法列表里，别忘了进行其它的快捷键设置。

#### 美观

关于 fcitx 的皮肤，可以参考这里：

[原来 fcitx 也可以这么美 —— 对 fcitx 使用搜狗皮肤的改进](https://www.fkxxyz.com/d/ssfconv/)

最后，[安装该输入方案](#安装该输入方案)

---

### 基于fcitx5

fcitx5 是继 fcitx 后的新一代输入法框架，在 fcitx 基础上改进了很多功能和体验。

#### 安装 fcitx5

在 archlinux 下：

```shell
pacman -S fcitx5 fcitx5-qt fcitx5-gtk fcitx5-configtool
```

然后配置 fcitx5 的环境变量

在 ~/.xprofile 写入

```shell
export GTK_IM_MODULE=fcitx5
export QT_IM_MODULE=fcitx5
export XMODIFIERS="@im=fcitx5"

export LANG="zh_CN.UTF-8"
export LC_CTYPE="zh_CN.UTF-8"
```

对于其他发行版，如果包管理器官方仓库不自带 fcitx5，那么需要编译安装，项目地址

- https://github.com/fcitx/fcitx5
- https://github.com/fcitx/fcitx5-qt
- https://github.com/fcitx/fcitx5-gtk
- https://github.com/fcitx/fcitx5-configtool

请自行搜索相关资料安装它们。

安装和配置完成后，记得重新登录桌面使之生效。

#### 安装 rime

在 archlinux 下，安装 rime：

```shell
pacman -S fcitx5-rime
```

其他发行版可能需要编译安装，项目地址

- https://github.com/fcitx/fcitx5-rime

- https://github.com/rime/rime-prelude

然后右键托盘图标点开配置，将“中州韻”加入列表即可，最后别忘了进行其它的快捷键设置。

#### 美观

关于 fcitx5 的皮肤，可以参考这里：

[fcitx5 使用搜狗皮肤](https://www.fkxxyz.com/d/ssfconv2/)



---

## 安装该输入方案

首先，确认好你所使用的输入法平台，找到对应的 rime 用户资料夹

关于用户资料夹的介绍，详见官方文档： [Rime 中的数据文件分布及作用](https://github.com/rime/home/wiki/RimeWithSchemata#rime-%E4%B8%AD%E7%9A%84%E6%95%B8%E6%93%9A%E6%96%87%E4%BB%B6%E5%88%86%E4%BD%88%E5%8F%8A%E4%BD%9C%E7%94%A8)

三款输入法平台的 rime 用户资料夹默认分别在

| 平台   | rime用户资料夹位置         |
| ------ | -------------------------- |
| ibus   | ~/.config/ibus/rime        |
| fcitx  | ~/.config/fcitx/rime       |
| fcitx5 | ~/.local/share/fcitx5/rime |

### 下载并解压

在 archlinux 下，可以从 [AUR](https://wiki.archlinux.org/index.php/Arch_User_Repository_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)) 直接安装即可：

```shell
yay -S rime-cloverpinyin
```

在其它发行版下，来发布页 https://github.com/fkxxyz/rime-cloverpinyin/releases 或 https://fkxxyz.lanzous.com/b00zl958j 下载最新版本的配置文件，如 clover.schema-1.1.0.zip

然后将其解压到用户资料夹

### 切换到该输入方案

在用户资料夹下创建 default.custom.yaml ，内容为

```yaml
patch:
  "menu/page_size": 8
  schema_list:
    - schema: clover
```

其中 8 表示打字的时候输入面板的每一页的候选词数目，可以设置成 1~9 任意数字。

写好该文件之后，点击右下角托盘图标右键菜单，点“重新部署”，然后再点右键，在方案列表里面应该就有“ 🍀️四叶草拼音输入法”的选项了。

关于 default.custom.yaml 文件的更多解释，可以参考[官方文档定制指南](https://github.com/rime/home/wiki/CustomizationGuide)

