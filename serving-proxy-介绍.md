## 位置

从架构上看，serving-proxy 处于整个在线serving架构接入层，是每个联邦方跟外部通信的唯一出入口。同时也是核心模块serving-server的前置层，无论是本方的业务系统，还是其他联邦方，都必须通过serving-proxy才能与serving-server交互。