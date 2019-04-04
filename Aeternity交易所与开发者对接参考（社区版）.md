作者：刘洋@aeknow.org；欢迎转载传播，保持文章的完整性即可。

在微信群林峰的提议下，本文尝试简要描述Aeternity的全节点部署、转账、代币转账等操作的实施过程；供交易所、aepp开发者等开发者参考。由于成文仓促，很多地方可能不够细致甚至出现错漏，请不吝指教交流！在github提交issue或者其他任何可联系我的地方交流均可。

# 一、部署Aeternity全节点并同步区块数据
虽然用官方或者其他公共节点，也可以进行转账等操作，但对资金操作安全要求较高的话，还是建议专业用户自建一个aeternity全节点。在[官方文档](https://github.com/aeternity/aeternity/blob/master/docs/installation.md)中提到了全节点的安装流程；这里以Ubuntu18.04为例：

1、安装全节点运行依赖：

 `sudo apt-get install libsodium23 libssl1.0.0`

2、下载发行版二进制文件解压缩运行，或者编译后运行。到https://github.com/aeternity/aeternity/releases 选择最新版本，下载，解压缩。

3、在解压缩目录下创建aeternity.yaml文件作为启动配置文件，详细的配置文件说明可以参考https://github.com/jdgcs/aedoc/blob/master/basics/aeternity_full.yaml 。一份简单可用的配置如：https://github.com/jdgcs/aedoc/blob/master/basics/aeternity.yaml ，这里需要特别注意的是：修改配置文件的话，请注意缩进为两个空格，而不是tab键。

配置完成后可以通过`bin/aeternity check_config aeternity.yaml` 来检测配置文件是否有错，显示OK说明配置文件正确。运行 bin/aeternity start 即可运行aeternity全节点，如果需要观察运行情况，可以通过`bin/aeternity attach` 来进入控制台，`CTRL+D` 组合键可退出控制台。节点正常运行后，通过 `curl http://127.0.0.1:3013/v2/blocks/top` 命令可获取当前区块高度等数据同步信息，当区块高度（height）与https://www.aeknow.org 所显示的当前区块高度一致，说明区块数据同步完成；此时控制台中应该显示 `Sync done (according to "pp_vxK2ikV...cxBfncU")`类似信息。

如果需要编译源代码安装全节点，请参考：https://github.com/aeternity/aeternity/blob/master/docs/build.md
# 二、 钱包（充值地址）的批量生成与维护
Aeternity的公钥私钥基于ed25199的数字签名算法，全节点命令行只能生成二进制公钥私钥文件作为钱包，后续操作不如keystore文件格式的钱包方便；因此推荐直接用sdk生成keystore文件格式的钱包，keystore钱包格式参见：https://github.com/jdgcs/aeknow/wiki/Aeternity-keystore-file-format 。目前aeternity官方的sdk支持三种语言，Nodejs：https://github.com/aeternity/aepp-sdk-js ； Python: https://github.com/aeternity/aepp-sdk-python 以及Golang：https://github.com/aeternity/aepp-sdk-go 。其中，Nodejs版本的sdk完成度最高，python的次之，golang的再次之。不过在创建钱包的操作上，三个sdk均可胜任。

以安装使用相对简单的[Python SDK](https://github.com/aeternity/aepp-sdk-python)为例， `./aecli account create `即为创建账号文件命令，如：`./aecli account create mywalletname --password mypasswd`即可创建文件名为mywalletname的钱包文件，密码为mypasswd；创建成果后返回消息如：
```
<account>
  Address ___________________________________________ ak_qHCWPAK6AoRSA2Fb9yzDrALXQnNcp6uG5h2QTvZMREC7YkqRJ
  Path ______________________________________________ /home/aedev/ae/aepy/venv/bin/mywalletname
</account>
```


# 三、主网币转账操作
Aeternity的交易类型比较多，如AENS、预言机等操作，均为主网上交易；主网币转账的交易类型为SpendTX。一个tx（交易）的完成过程大概可以分为三步：建立一个tx、对tx签名、广播tx；广播成功即为交易成功。 官方转账API文档对转账有一个简要的描述：https://github.com/aeternity/protocol/blob/master/node/api/spend_api_usage.md ，不过实际转账过程中，直接用SDK更方便。
## 转账的基本流程
## 转入及交易确认
## 转出及交易确认
# 四、Aeternity 链上 ERC20代币转账操作（智能合约调用）
# 五、鸣谢
* 感谢林峰提出撰写本文档的建议，并提供指导资料