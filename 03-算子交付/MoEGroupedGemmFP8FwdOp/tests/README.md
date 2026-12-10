# 正确性记录

本次按负责人指示不重新运行正确性、精度及 GPU–NPU 对照测试。

旧仓 C12 提交 `695ea01716095181f19ae52a14581f664454fa56` 的历史记录为：
18 项算子测试、14 项 baseline 用例及 14 项 benchmark 验证通过。
原始摘要见 `../evidence/historical-validation.json`。
这是旧实现的验证记录，不表示新增接口适配已经重新通过数值验收。

新仓已有 GPU 测试保留在 `TileOPs-ascend950/tests/ops/test_moe_grouped_gemm_fp8.py`，
GPU 专属测试的 skip 不作为 NPU 测试通过依据。
