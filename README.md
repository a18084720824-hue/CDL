# CDL 项目

项目代码开发、上线和运营

## 📋 开发流程规范

本项目采用 **Issue 驱动开发** + **测试驱动提交** 的开发流程。

### 1. Issue 驱动开发流程

所有新功能必须先创建 GitHub Issue，遵循以下步骤：

1. **创建 Issue** - 使用 [新功能请求](/.github/ISSUE_TEMPLATE/feature-request.md) 模板
2. **回复方案** - 在 Issue 下回复详细的实现方案
3. **等待确认** - 得到确认后才创建分支进行编码
4. **创建分支** - 分支命名规范：`feature/issue-number-description`
5. **编码实现** - 在分支上进行编码和测试

### 2. 分支命名规范

采用约定式命名：

- **功能分支**：`feature/issue-number-description`
  - 示例：`feature/1-add-issue-template`
- **修复分支**：`fix/issue-number-description`
  - 示例：`fix/2-fix-login-error`
- **热修复分支**：`hotfix/description`
  - 示例：`hotfix/critical-security-fix`
- **重构分支**：`refactor/description`
  - 示例：`refactor/optimize-performance`

### 3. 代码提交规范

**所有代码提交前必须运行测试脚本！**

```bash
# 运行测试脚本
bash scripts/test.sh

# 如果测试通过，提交代码
git add .
git commit -m "feat: 实现功能描述"
```

**测试不通过则严禁提交代码。**

### 4. 代码审查流程

1. **创建 Pull Request**
   - 从功能分支创建 PR 到主分支
   - PR 标题格式：`#issue-number: 描述`
   - 在 PR 描述中关联 Issue：`Closes #issue-number`

2. **自动检查**
   - CI 自动运行测试
   - 代码风格检查（如 ESLint、Prettier）

3. **人工审查**
   - 至少一名团队成员审查代码
   - 审查者确认代码质量、逻辑正确性
   - 提出修改建议或直接批准

4. **合并代码**
   - 所有检查通过
   - 至少一人批准（Approve）
   - 使用 "Squash and merge" 保持提交历史清晰

5. **删除分支**
   - 合并后自动删除功能分支

### 5. 报告 Bug

使用 [Bug 报告](/.github/ISSUE_TEMPLATE/bug-report.md) 模板提交问题。

## 🔧 开发环境

### 运行测试

```bash
bash scripts/test.sh
```

### 项目结构

```
.
├── .github/
│   └── ISSUE_TEMPLATE/     # Issue 模板
├── scripts/
│   └── test.sh             # 测试脚本
└── README.md               # 项目文档
```

## 📞 联系方式

如有问题，请创建 Issue 或联系项目维护者。
