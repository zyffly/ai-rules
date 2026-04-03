## Controller相关示例示例
- 接口的Swwager参考示例
```
@Operation(summary = "批量查询收藏状态", security = @SecurityRequirement(name = "bearerAuth"))
@ApiResponses({
            @ApiResponse(
                    responseCode = "200",
                    description = "查询成功",
                    content = @Content(mediaType = "application/json",
                            schema = @Schema(type = "object", example = "{\"statuses\":[{\"factoryId\":1001,\"favorited\":true},{\"factoryId\":1002,\"favorited\":false}]}"))
            ),
            @ApiResponse(responseCode = "403", description = "无权限访问")
    })
```
---
# PR_DESCRIPTION总结生成规范
## 输出要求
- **文件名固定为**: `PR_DESCRIPTION.md`
- **输出位置**: 对应的task任务中

## 输出格式（必须严格遵循）

```markdown
# PR 描述

## 基本信息
- PR 标题: [一句话总结变更]
- 影响范围: [前端/后端/数据库/配置]

## 变更目标
- 类型: [功能新增/问题修复/性能优化/代码重构]
- 说明: [一句话说明]

## 变更内容
### 主要变更
- `文件路径`: [变更说明]

### 配置变更
- [如有则列出，无则不显示该项]

### 数据库变更
- [如有则列出，无则不显示该项]

## 测试说明
- 测试范围: [单元测试/集成测试/手动测试]
- 测试建议: [建议测试的场景]

## 风险点
- [列出潜在风险，无则没有该项]
```


# PR_MERGE_DESCRIPTION.md总结生成规范
---# PR 合并描述
## 输出要求
- **文件名固定为**: `PR_MERGE_DESCRIPTION.md`
- **输出位置**: 对应的docs/Local下

## 输出格式（必须严格遵循）
```markdown
## 基本信息
- PR 标题: [一句话总结合并变更，如：合并 feature/xxx 到 develop]
- 源分支: [如 feature/xxx]
- 目标分支: [如 develop]
- 影响范围: [前端/后端/数据库/配置]
- 提交数量: [源分支相对于目标分支的提交数]

## 变更目标
- 类型: [功能合并/问题修复合并/性能优化合并/代码重构合并]
- 说明: [一句话说明合并的目的]

## 变更内容
#### 主要变更
- `文件路径`: [变更说明，按文件汇总]

#### 配置变更
- [如有则列出，无则不显示该项]

#### 数据库变更
- [如有则列出，无则不显示该项]

## Commit 记录
#### 功能新增
- [commit_hash] [提交时间]: [功能说明，无则不显示该项]

#### 问题修复
- [commit_hash] [提交时间]: [修复说明，无则不显示该项]

#### 代码重构
- [commit_hash] [提交时间]: [重构说明，无则不显示该项]

#### 其他
- [commit_hash] [提交时间]: [其他说明，无则不显示该项]

## 测试说明
- 测试范围: [单元测试/集成测试/手动测试]
- 测试建议: [建议测试的场景，特别是合并后可能影响的功能]
```