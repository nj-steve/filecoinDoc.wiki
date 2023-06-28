bench 运行命令：

export FIL_PROOFS_USE_GPU_TREE_BUILDER=1 &&  export FIL_PROOFS_USE_MULTICORE_SDR=1 && export FIL_PROOFS_USE_GPU_COLUMN_BUILDER=1 && export RUST_LOG=Trace && export FIL_PROOFS_MAXIMIZE_CACHING=1

nohup env FIL_PROOFS_USE_GPU_TREE_BUILDER=1 FIL_PROOFS_USE_MULTICORE_SDR=1 FIL_PROOFS_USE_GPU_COLUMN_BUILDER=1 RUST_LOG=Trace FIL_PROOFS_MAXIMIZE_CACHING=1 ~/lotus-bench sealing  --sector-size=32G > ~/log/lotus-bench-32G.log 2>&1 &

nohup ./lotus-bench sealing  --sector-size=512MiB > ~/log/lotus-bench-512M.log 2>&1 &

nohup ./lotus-bench sealing  --sector-size=32G > ~/log/lotus-bench-32G.log 2>&1 &


nohup lotus-bench sealing --sector-size=64G --num-sectors=5 --parallel=5 --skip-unseal=true > ~/lotus-log/64G-bench.log 2>&1 &

nohup lotus-bench sealing --sector-size=64G --num-sectors=5 --parallel=5 --skip-unseal=true > ~/lotus-log/64G-bench.log 2>&1 &  
nohup lotus-bench sealing --sector-size=64G --num-sectors=1 --parallel=1 --skip-unseal=true > ~/lotus-log/64G-bench.log 2>&1 &  
nohup lotus-bench sealing --sector-size=64G --num-sectors=5 --parallel=5 --skip-unseal=true > ~/lotus-log/64G-bench.log 2>&1 &  
nohup lotus-bench sealing --sector-size=64G --num-sectors=3 --parallel=3 --skip-unseal=true > ~/lotus-log/64G-bench.log 2>&1 & <br />
nohup lotus-bench sealing --sector-size=64G --num-sectors=1 --parallel=1 --skip-unseal=true > ~/lotus-log/64G-bench.log 2>&1 &