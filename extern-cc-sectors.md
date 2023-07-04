### check

lotus-miner sectors check-expire --cutoff 259200 > checklist.txt

lotus-miner sectors extend --from 2881970 --to 2974130 --new-expiration 3492560

### extern

lotus-miner sectors extend --really-do-it --from 2882100 --to 2974130 --new-expiration 3492560

### message

lotus mpool pending --from f3qqqqqq --local

lotus mpool replace --auto --fee-limit=10FIL xxxxx