# Ubuntu 中优雅使用PPA
== [本文为笔记, 原文链接](https://itsfoss.com/ppa-guide/) ==

PPA: 全名Personal Package Archive. PPA允许开发人员和用户创建自己的仓库, 并发布软件. 通过PPA, 可以很容易使用别人发布的软件(官方软件库中没有的).

## Ubuntu通过PPA安装application


### ubuntu 仓库和包管理
ubuntu发布的时候, 一般会有4个仓库, 仓库里包括, 有哪些软件, 更新时间, 版本信息, 校验信息这些.
/etc/apt/sources.list 中存储了这些仓库的url


### 什么是PPA
个人开发者的, 软件安装包的归档
ubuntu 为开发这提供了一个[Launchpad](https://launchpad.net/)发布软件的平台, 开发者可以在上面创建自己的仓库. 然后终端用户, 便可以通过添加PPA仓库, 安装该软件

```bash
sudo add-apt-repository ppa:dr-akulavich/lighttable  # 添加ppa仓库
sudo apt-get update  # 更新系统安装包list
sudo apt-get install lighttable-installer #安装
```

> apt 从 http://ppa.launchpad.net/<PPA_NAME>/ubuntu/dists/Ubuntu_Version 下面去找软件

> ubuntu18.04 和更高版本, 自动update 系统安装包list

### 为什么PPA
- 通过apt-get-repository 添加ppa信息, 相当与在sources.list中添加仓库信息
- ppa方式, 不会改变原来的sourses.list；而是在/etc/apt/sources.list.d/下面创建sources.list和备份文件
- 以图形界面deb安装包方式安装的软件, apt update && apt upgrade 不能保证(实际由安装包的创建方式决定)更新到最新版本, 因为upgrade 依赖于sources.list

### 正确使用PPA
- 通过ppa:name 可搜索ubuntu发布的软件ppa url, 如果安装的软件不支持当前ubuntu版本, 报错
```bash
sudo apt update
sudo apt install
```

```
W: Failed to fetch
E: Unable to locate package
```

表明系统找不到支持当前版本的软件

- 开发者编译软件, 在具体的ubuntu版本下, 创建PPA, 并且发布；ubuntu的系统版本半年更新一次, 不是所有开发者会更新自己的PPA到最新版本的, 所以会提示PPA安装失败
### 删除PPA

- 删除软件, 之后删除PPA. (如果只删除PPA, 安装的软件仍然存在系统中, 而且不会被更新)
```bash
sudo apt remove package_name
```
