1.mined new block

2.grep -ia '"isWinner": true' logs/miner.log

2023-06-28T15:51:00.950+0800    WARN    miner   miner/miner.go:478      completed mineOne       {"tookMilliseconds": 3947, "forRound": 2987742, "baseEpoch": 2987741, "baseDeltaSeconds": 27, "nullRounds": 0, "lateStart": true, "beaconEpoch": 3083587, "lookbackEpochs": 900, "networkPowerAtLookback": "25047962950714490880", "minerPowerAtLookback": "8296946015928320", "isEligible": true, "isWinner": true, "error": null}

2023-06-28T15:51:00.950+0800    INFO    miner   miner/miner.go:574      mined new block {"cid": "bafy2bzacec66dors7q437qt4awy33kg2vh6roxcxxpgogd5dgi7rlm6zxnwlk", "height": 2987742, "miner": "f01981571", "parents": ["f01228008","f01938718","f01658888"], "parentTipset": "{bafy2bzaced5bbq5esap5xqobrr7l7mrhxr7qu7lvtylivdi6jlxgdhzmpz2na,bafy2bzacedsnfcufzjx5uktvgher7gj3rz4rlnnpxi4kxey2xmzge65r4hkcm,bafy2bzacealwqyyf7yckj74rms6glnmvl463eo25mvj4ev4ci23oz7verowa2}", "took": 3.94756364}
