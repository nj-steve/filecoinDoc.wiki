
* Gas Used:
* 能源消耗的数值，单位就是Gas。执行完的消息会有GasUsed。
* Base Fee:
* 网络区块参数，每次执行消息时每单位燃烧的gas设定价格（autoFIL/Gas）。Base Fee是动态的。当网络使用超过5B（billion）的Gas时，会增加。低于则相反。燃烧的gas总量是BaseFee*GasUsed.
* Gas Fee Cap:
* 消息发送者愿意支付的每单位Gas的最高价格。与Gas Limit一起，设置发送者为一条消息支付的最大FIL金额。最大不会超过GasFeeCap*GasLimit(auto FIL).
* Gas Premium:
* 每单位的Gas的价格（autoFIL/gas）。消息发送者愿意支付的高于BaseFee的价格。一个消息通常赚取它的矿工GasLimit*GasPremium autoFIL。其中有效的GasPremium=GasFeeCap-BaseFee。
* Gas Limit:
* Gas单位的度量，消息发送者设置。它对消息的消耗的Gas数量做了一个限制。

Gas费最早是由[以太坊](https://link.jinse.com/s/K5S5A2?coin_keyword=1&coin=ethereum)提出，由基础费用（BaseFee）和附加费（GasPremium）两部分组成。Gas直译为汽油，简而言之Gas费就是“汽油费”，比如我们使用汽车需要加油才可以使用，而使用汽车过程中，汽油会被消耗掉，行驶距离越长、路越难行驶就会越耗油，Gas费我们可以理解为区块链的燃料。

Filecoin引进的是以太坊EIP1559的Gas提案，在此基础上稍作改动后在Filecoin网络中实施。（注：Gas费由两部分组成：基础费用（BaseFee）+附加费（GasPremium）其中基础费用会被全部销毁掉，附加费奖励给打包消息的矿工。）

手续费高主要有两方面原因，一方面是目前网络Tps（吞吐量/带宽）不足以支撑现在的消息量，换句话说，Tps比需求更少，所以矿工在发送消息时存在竞争关系。

另一方面就是Filecoin使用的Eip1559计费方式。
