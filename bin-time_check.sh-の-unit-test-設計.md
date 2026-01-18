対象と観点
1) time_sec()

正常：Xs/Xm/Xh/Xd の換算

境界：0s, 0m, 1m, 3m, 15m など（下限と絡む値）

異常：空、単位不正（例: 1x）、数字以外（例: abc）
※現実装は “そのまま返す” が基本になる

2) sec_time_cnv()

Time="1m" → Time="60" に変わる

3) time_check_update/ddns/error/ip()

それぞれの 最小値強制を境界値で確認

update: <180 → 3m

ddns: <60 → 1m

error: !=0 かつ <60 → 1m（0は例外）

ip: !=0 かつ <900 → 15m（0は例外）