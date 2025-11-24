# 使用 pycharm 和 git

### start
    * 克隆项目
      > 新建项目的时候, 选择克隆仓库.
    * 创建项目
      > 在新建好项目后, 将选择版本管理 - 在 github 创建仓库

### **推送时候网络问题导致失败**
在系统设置中找到网络和Internet -> 代理 -> 手动设置代理
输入其中的地址和端口

```shell
git config --global http.proxy <127.0.0.1:7890>
git config --global https.proxy <127.0.0.1:7890>
```