# 项目合集

三个项目独立维护。点击项目名进入对应仓库，选择 **Code → Download ZIP** 即可单独下载。解压后按该项目 README 安装依赖。

| 项目 | 可以试什么 | 运行环境 |
| --- | --- | --- |
| [紫微斗数排盘系统](https://github.com/fanwenhao35001-ship-it/ziwei-doushu) | 对照两个时辰的十二宫 | Node.js |
| [私人减脂 App](https://github.com/fanwenhao35001-ship-it/fitness-tracker) | 搜索食材、按克记餐、记录体重 | Python 和 Node.js |
| [电商竞品数据分析系统](https://github.com/fanwenhao35001-ship-it/ecommerce-analytics) | 生成虚构日报，校验后导出趋势工作簿 | Python |

## 一次获取三个项目

本仓库用三个平级 Git 子模块固定已验证的版本。父仓库的 ZIP 不包含子模块的源码。需要完整副本时，请从本页 Code 菜单复制 HTTPS 地址，替换下方的占位符。

```sh
git clone --recurse-submodules <父仓库的HTTPS地址>
```

已经克隆父仓库时，在该目录运行 `git submodule update --init --recursive`。每个子目录均可单独运行。
