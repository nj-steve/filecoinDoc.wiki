miner:

2023-06-16T13:37:33.055+0800    INFO    sectors pipeline/input.go:308   Adding piece for deal 41598454 (publish msg: bafy2bzaceb35icdbcibuqad3srlp2fdzdmlw6ao6igdyv4eksc4b6hjsttgmk)

2023-06-16T13:37:33.064+0800    INFO    sectors pipeline/input.go:829   new deal sector decision        {"sealing": 2, "maxSeal": 0, "maxUpgrade": 0, "preferNew": false, "canCreate": true, "canUpgrade": true, "shouldUpgrade": true}

2023-06-16T13:37:33.066+0800    INFO    sectors pipeline/input.go:855   Creating sector {"number": "23337", "type": "deal", "proofType": 8}

2023-06-16T13:37:33.118+0800    INFO    advmgr  sealer/sched.go:661     trySchedMine scheduled TTAddPiece after cal p1num 1, sector s-t02029115-23337 to worker ipfs-172-26-3-23/root/worker0/.lotusworker

2023-06-16T13:37:33.118+0800    INFO    advmgr  sealer/sched.go:663     trySchedMine has sucessfully scheduled for sector s-t02029115-23337 taskType seal/v0/addpiece to worker ipfs-172-26-3-23/root/worker0/.lotusworker

2023-06-16T13:37:34.118+0800    DEBUG   advmgr  sealer/sched_resources.go:116   ipfswindow ActiveResources withResourcesMine ipfs-172-26-3-23/root/worker0/.lotusworker 23337 seal/v0/addpiece

2023-06-16T13:37:34.118+0800    INFO    advmgr  sealer/sched.go:796     assignWorker work begin ipfs-172-26-3-23/root/worker0/.lotusworker : 23337 AP

2023-06-16T13:40:01.573+0800    INFO    advmgr  sealer/sched.go:816     assignWorker work end ipfs-172-26-3-23/root/worker0/.lotusworker : 23337 AP


2023-06-16T13:40:01.573+0800    INFO    sectors pipeline/input.go:287   deal added to a sector  {"deal": 41598454, "sector": "23337", "piece": "baga6ea4seaqg74wb2wqusbfxie2akqhnk5nc5gd4onlq2vdsgea22447jqp7apq"}

2023-06-16T13:40:01.575+0800    INFO    sectors pipeline/input.go:128   starting to seal deal sector    {"sector": 23337, "deals": 1, "trigger": "filled"}

2023-06-16T13:40:01.576+0800    INFO    sectors pipeline/states_sealing.go:64   performing filling up rest of the sector...     {"sector": "23337"}

2023-06-16T13:40:01.585+0800    DEBUG   advmgr  sealer/sched.go:543     trySchedMine bestWorkers TTPreCommit1 sector id {2029115 23337} len best 1 num: 2

2023-06-16T13:40:01.589+0800    INFO    advmgr  sealer/sched.go:663     trySchedMine has sucessfully scheduled for sector s-t02029115-23337 taskType seal/v0/precommit/1 to worker ipfs-172-26-3-23/root/worker0/.lotusworker

2023-06-16T13:40:02.590+0800    DEBUG   advmgr  sealer/sched_resources.go:116   ipfswindow ActiveResources withResourcesMine ipfs-172-26-3-23/root/worker0/.lotusworker 23337 seal/v0/precommit/1

2023-06-16T13:40:02.590+0800    INFO    advmgr  sealer/sched.go:796     assignWorker work begin ipfs-172-26-3-23/root/worker0/.lotusworker : 23337 PC1


boost:
2023-06-16T13:37:33.041+0800    INFO    boost-storage-deal      logs/log.go:40  add piece called        {"id": "8a372d80-f88f-425a-8068-2aaf478986b0"}

2023-06-16T13:40:01.575+0800    INFO    boost-storage-deal      logs/log.go:40  added new deal to sector        {"id": "8a372d80-f88f-425a-8068-2aaf478986b0", "sector": "23337"}

2023-06-16T13:40:01.575+0800    INFO    boost-storage-deal      logs/log.go:40  deal successfully handed to the sealing subsystem       {"id": "8a372d80-f88f-425a-8068-2aaf478986b0", "sectorNum": "23337", "offset": 0, "length": 34359738368}