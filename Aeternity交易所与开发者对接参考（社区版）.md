# 部署Aeternity节点并同步区块数据
虽然用官方或者其他公共节点，也可以进行转账等操作，但对资金操作安全要求较高的话，还是建议专业用户自建一个aeternity全节点。在[官方文档](https://github.com/aeternity/aeternity/blob/master/docs/installation.md)中提到了全节点的安装流程；这里以适合服务器的Ubuntu18.04为例：

1、安装全节点运行依赖：

 `sudo apt-get install libsodium23 libssl1.0.0`

2、下载发行版二进制文件解压缩运行，或者编译后运行。到https://github.com/aeternity/aeternity/releases 选择最新版本，下载，解压缩。

3、aeternity详细的配置文件说明可以参考https://github.com/jdgcs/aedoc/blob/master/basics/aeternity_full.yaml，一份简单的配置如：https://github.com/jdgcs/aedoc/blob/master/basics/aeternity.yaml，这里需要特别注意的是：修改配置文件的话，请注意缩进为两个空格，而不是tab键。

# 钱包（充值地址）的批量生成与维护
# 主网币转账操作
## 转账的基本流程
## 转入及交易确认
## 转出及交易确认
# Aeternity 链上 ERC20代币转账操作（智能合约调用）
# 鸣谢
* 感谢林峰提出撰写本文档的建议，并提供指导资料