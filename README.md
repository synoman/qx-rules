# QX Rules (自用)
每天自动同步 blackmatrix7 分流规则 + fmz200 去广告重写 (北京时间 02:00)。
某个上游拉取失败时保留旧文件并让 Actions 标红提醒, 不会把规则清空。

## 使用顺序 (别跳步)
1. 文件放进本地仓库文件夹, GitHub Desktop 里 Commit + Publish (公开仓, 分支 main)
2. GitHub 网页 Actions 页手动 Run 一次 "Sync upstream rules", 等它跑完生成 rules/ 目录
3. QX 设置 -> 配置 -> 从 URL 引用, 填 QuantumultX.conf 的 raw 链接导入
   (第 2 步没跑完就导入, 规则链接全是 404)
4. 节点订阅在 QX 里单独添加, 不要写进仓库
5. 去广告要开 MITM 并信任证书, 见 QuantumultX.conf 的 [mitm] 说明

国内规则用的是 China (约 3700 条) 而不是 ChinaMax (12 万条/4MB, QX 加载费电)。
想要最大覆盖把 sync.yml 和 QuantumultX.conf 里的 China 换回 ChinaMax 即可。
