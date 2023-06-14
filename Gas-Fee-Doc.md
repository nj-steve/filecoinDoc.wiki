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