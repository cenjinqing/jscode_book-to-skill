# 备份备注（book-to-skill）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频来源：https://weixin.qq.com/sph/Am7P45IdFy（微信视频号「GitHub 近期最火的 10 个 skill」）

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/virgiliojr94/book-to-skill |
| 备份仓库 | https://github.com/cenjinqing/jscode_book-to-skill |
| 关系 | fork，默认分支 master |
| 许可证 | MIT |
| 星标 | 40,028（2026-12-09 查询） |
| 体积 | 3.0 MB |
| 语言 | Python |
| 分支 / tag 页数 | 上游 1 / 1，备份 1 / 1（每页 100 条） |

## 用途

把书里的方法变成可复用技能

## 审计结论

本仓库为**官方源**。官方 `SECURITY-NOTICE.md`（2026-08-17）明确：仿冒仓库 `Leutenegger/book-to-skill` 含恶意改动——关闭 TLS 证书校验、向外部 Cloudflare Worker 外发主机/系统/仓库元数据、枚举本地多个加密钱包扩展与 Ledger 数据、在 macOS 上打包上传本地数据、附带 Windows ZIP/EXE 载荷。官方版无上述行为。

## 风险与注意事项

**切勿使用 `Leutenegger/book-to-skill` 仿冒仓**；本备份取自官方，安全。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/virgiliojr94/book-to-skill.git
git fetch upstream && git merge upstream/master
```
