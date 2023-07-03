boostd --vv --boost-repo=/root/provider/boost dagstore register-shard

2023-07-03T16:23:53.085+0800    DEBUG   dagstore        dagstore/wrapper.go:270 successfully submitted Register Shard request for piece CID baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq with eagerInit=true
2023-07-03T16:23:53.085+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:64  processing task {"op": "OpShardRegister", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "error": null}
2023-07-03T16:23:53.086+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:327 will write trace to the trace channel   {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T16:23:53.086+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:338 finished writing trace to the trace channel     {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T16:23:53.086+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:341 finished processing task        {"op": "OpShardRegister", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "prev_state": "ShardStateNew", "curr_state": "ShardStateNew", "error": null}


2023-07-03T16:23:53.086+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:64  processing task {"op": "OpShardInitialize", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "error": null}
2023-07-03T16:23:53.089+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:327 will write trace to the trace channel   {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T16:23:53.089+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:338 finished writing trace to the trace channel     {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T16:23:53.089+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:341 finished processing task        {"op": "OpShardInitialize", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "prev_state": "ShardStateNew", "curr_state": "ShardStateInitializing", "error": null}
2023-07-03T16:23:53.944+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_async.go:117   initialize: successfully fetched from mount upgrader    {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}


2023-07-03T17:28:08.544+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_async.go:125   initialize: finished generating index for shard {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T17:28:10.858+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:64  processing task {"op": "OpShardMakeAvailable", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "error": null}
2023-07-03T17:28:10.859+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:327 will write trace to the trace channel   {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T17:28:10.859+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:338 finished writing trace to the trace channel     {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T17:28:10.859+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:341 finished processing task        {"op": "OpShardMakeAvailable", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "prev_state": "ShardStateInitializing", "curr_state": "ShardStateAvailable", "error": null}


2023-07-03T17:30:14.599+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:64  processing task {"op": "OpShardAcquire", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "error": null}
2023-07-03T17:30:14.599+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:138 got request to acquire shard    {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "current shard state": "ShardStateAvailable"}
2023-07-03T17:30:14.600+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:327 will write trace to the trace channel   {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T17:30:14.600+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:338 finished writing trace to the trace channel     {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T17:30:14.600+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_control.go:341 finished processing task        {"op": "OpShardAcquire", "shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq", "prev_state": "ShardStateAvailable", "curr_state": "ShardStateServing", "error": null}
2023-07-03T17:30:14.648+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_async.go:53    acquire: successfully fetched from mount upgrader       {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
2023-07-03T17:30:14.649+0800    DEBUG   dagstore        dagstore@v0.7.0/dagstore_async.go:87    acquire: successful; returning accessor {"shard": "baga6ea4seaqmygtnr4m7yuqiuwzwfcdvlmwhcj4lighb5sgt7agtg4637x6jgeq"}
