# 服务路由的本地性约束与渐进式故障转移

每种服务用 service 区分。capacity 是每轮可承诺的新请求数；flows 给出地点到目的端点的同轮数量。epoch 区分端点代次。min_local 与 ramp 以单轮请求份数计。 每轮各站申报单一服务需求，端点容量在所有使用者间共享。health 的 cap 替换当前轮标称可用量。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **endpoint**　name/epoch/region/services/capacity。
- **site**　name/region/allowed/service/demand/min_local/ramp。
- **health**　endpoint/epoch 给出本轮可承诺 cap。
- **plan**　rev/time 请求为本轮生成站点计划。
- **adopted**　site/rev 与 site 实际采用的 flows，键为 endpoint，值为本轮量。 只能兑现已经被该计划允许的组合。
- **request**　site/service/count 申请可兑现安排。
- **inspect**　查询 site 或 endpoint。
- **restart**　控制器重启。

## 示例

- earlier-station-not-yet-released.jsonl
- unhealthy-instance-and-no-authorized-spare.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
