# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

使用 --to 指定排他的结束时间时，时间戳恰好等于该值的记录仍被纳入处理。例如 --to 2026-08-17T09:00:00Z 会错误包含 09:00:00Z 的记录。请修复边界行为，确保结束时间之前的记录保留，等于或晚于结束时间的记录排除。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/go-annot-260817-b15-52ed361b-02
- 仓库地址：https://github.com/zhanglei10281852-gif/go-annot-260817-b15-52ed361b-02.git
- parent SHA：dd5bd2eedae2cd76ea709eb78fb9e6a392514d72

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/go-annot-260817-b15-52ed361b-02.git bug-repro
cd bug-repro
git checkout --detach dd5bd2eedae2cd76ea709eb78fb9e6a392514d72
go test -timeout=30s -count=1 ./internal/ingest -run "^TestIngestToBoundaryIsExclusive$"
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -timeout=30s -count=1 ./internal/ingest -run "^TestIngestToBoundaryIsExclusive$"
--- FAIL: TestIngestToBoundaryIsExclusive (0.00s)
    ingest_test.go:120: records = [{ID:at-boundary Type:maintenance Line:LINE-A EquipmentID:EQ-1 Timestamp:2026-08-17 09:00:00 +0000 UTC Metrics:map[] SourceFile:/tmp/TestIngestToBoundaryIsExclusive3793389331/001/maintenance/at-boundary.json} {ID:before Type:maintenance Line:LINE-A EquipmentID:EQ-1 Timestamp:2026-08-17 08:59:00 +0000 UTC Metrics:map[] SourceFile:/tmp/TestIngestToBoundaryIsExclusive3793389331/001/maintenance/before.json}], want only the record before the exclusive boundary
FAIL
FAIL	batchctl/internal/ingest	0.003s
FAIL

```

stderr：

```text
warning: internal/ingest/ingest_test.go has type 100755, expected 100644
warning: internal/ingest/ingest_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -timeout=30s -count=1 ./internal/ingest -run "^TestIngestToBoundaryIsExclusive$"
--- FAIL: TestIngestToBoundaryIsExclusive (0.07s)
    ingest_test.go:120: records = [{ID:at-boundary Type:maintenance Line:LINE-A EquipmentID:EQ-1 Timestamp:2026-08-17 09:00:00 +0000 UTC Metrics:map[] SourceFile:/tmp/TestIngestToBoundaryIsExclusive3382450148/001/maintenance/at-boundary.json} {ID:before Type:maintenance Line:LINE-A EquipmentID:EQ-1 Timestamp:2026-08-17 08:59:00 +0000 UTC Metrics:map[] SourceFile:/tmp/TestIngestToBoundaryIsExclusive3382450148/001/maintenance/before.json}], want only the record before the exclusive boundary
FAIL
FAIL	batchctl/internal/ingest	0.243s
FAIL

```

stderr：

```text
warning: internal/ingest/ingest_test.go has type 100755, expected 100644
warning: internal/ingest/ingest_test.go has type 100755, expected 100644

```

## 通过条件

修复前定向测试失败；修复后 To 边界保持排他语义，边界前记录被处理、边界及之后记录被排除，相关包和全量测试、构建及 go vet 均通过。
