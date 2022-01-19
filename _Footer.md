# 源码结构
*  accounts        实现了一个高等级的以太坊账户管理
*  bmt             二进制的默克尔树的实现
*  build           主要是编译和构建的一些脚本和配置
*  cmd             命令行工具，又分了很多的命令行工具，下面一个一个介绍
1.      /abigen     Source code generator to convert Ethereum contract definitions into easy to use, compile-time type-safe Go packages
1.      /bootnode   启动一个仅仅实现网络发现的节点
1.      /evm        以太坊虚拟机的开发工具， 用来提供一个可配置的，受隔离的代码调试环境
1.      /faucet     
1.      /geth       以太坊命令行客户端，最重要的一个工具
1.      /p2psim     提供了一个工具来模拟http的API
1.      /puppeth    创建一个新的以太坊网络的向导
1.      /rlpdump    提供了一个RLP数据的格式化输出
1.      /swarm      swarm网络的接入点
1.      /util       提供了一些公共的工具
1.      /wnode      这是一个简单的Whisper节点。 它可以用作独立的引导节点。此外，可以用于不同的测试和诊断目的。

