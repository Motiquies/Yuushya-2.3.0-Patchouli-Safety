> **已归档 / Archived:** 本仓库已归档，源码与维护已并入 [Motiquies-OpenSource 的 `modules/neoforge-1.21.1/yuushya-2.3.0-patchouli-safety--main`](https://github.com/Motiquies/Motiquies-OpenSource/tree/main/modules/neoforge-1.21.1/yuushya-2.3.0-patchouli-safety--main)。历史提交、Release 与下载链接保留；后续修改以公开单仓为准。相关仓库总览见[仓库总览与归档说明](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/LEGACY-REPOSITORIES.md)。  
> This repository is archived. Its source is now maintained in [`modules/neoforge-1.21.1/yuushya-2.3.0-patchouli-safety--main`](https://github.com/Motiquies/Motiquies-OpenSource/tree/main/modules/neoforge-1.21.1/yuushya-2.3.0-patchouli-safety--main) of Motiquies-OpenSource. Historical commits and release downloads remain available; see the [repository overview](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/LEGACY-REPOSITORIES.md) for related repositories.

# Yuushya 2.3.0 Patchouli Safety

Patch-only project for the Yuushya 2.3.0 Patchouli safety adjustment. The
repository contains the reproducible overlay and verification script only;
the original Yuushya JAR is supplied by the operator at build time and is not
redistributed.

Build and verify in PowerShell:

```text
./build_yuushya_230_patchouli_fix.ps1 -OutputJar <external-output-JAR> -OriginalJar <authorized-Yuushya-JAR>
python test_yuushya_230_patchouli_fix.py
```

The patch scripts are MIT-licensed. Respect Yuushya and Patchouli upstream
licenses when producing a combined artifact.

---

# Yuushya 2.3.0 Patchouli Safety（中文）

Yuushya 2.3.0 Patchouli 安全调整的纯补丁工程。仓库只含可复现覆盖脚本和校验脚本，
原始 Yuushya JAR 由使用者在构建时提供，不重新分发。

PowerShell 构建和校验命令见上方；补丁脚本采用 MIT，组合制品时请遵守 Yuushya 与
Patchouli 的上游许可证。
