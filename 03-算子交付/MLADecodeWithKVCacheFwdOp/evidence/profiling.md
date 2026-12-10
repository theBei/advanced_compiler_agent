# 性能证据范围

历史原始采集保存在 /home/db/mla_dense_decode_submission_20261209/runs/cold-r1/profiles/，每条样本包含全部必要 kernel（打包、主计算、合并和命名 AICPU）的设备执行时间。15 次采样前各驱逐 1 GiB 缓存，预热 3 次。

历史协议 ascend950-isolated-ffts-v3 使用 kernel 时长之和；新仓 ascend950-profiler-locked-v1 使用设备执行区间并集并要求锁频。两者不能混成同一组验收结果。历史记录保留了并发进程/时钟快照，个别记录有明显波动，未删去慢样本。

perf/summary.csv 的 MBU 为最少有效读写字节除以耗时和假设峰值带宽，不是 msprof 实测 HBM 流量。它不包括 partial buffer、KV 重读、padding 或 packing，不据此宣称达到物理带宽上限。

本次迁移不新采 profiler 性能，因为缺少站点锁频配置。perf/run.sh 保留正式三轮采集入口；GPU 数据直接采用官方 H200 snapshot，未运行新 GPU 测试。

现场独占验证使用共享 /run/lock/ascend-npu/device-1.lock。驱动宿主机 PID 通过 npu-smi 的 container PID 列映射，再核对进程组；未知或其他进程仍中断运行。早期中断轮次不作为通过证据。

预约采用有截止时间的 flock 阻塞等待，保留健康、持续空闲和外部进程监测。
