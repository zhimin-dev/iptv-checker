---
name: iptv-checker-release
version: 1.0.0
description: "IPTV Checker 多仓库提交与发布流程。用户要求提交代码、更新版本号、发布版本、构建 Web 前端或更新 README/CHANGELOG 时使用；确保前端构建产物同步到 iptv-checker-rs/web，并分别提交各仓库。"
---

# IPTV Checker 提交与发布

按本流程实际完成修改、构建、验证和提交，不要只给命令建议。版本发布通常涉及三个同级仓库：

| 仓库 | 职责 |
| --- | --- |
| `iptv-checker` | 主仓库，维护 `README.md`、`README_EN.md`、`CHANGELOG.md` |
| `iptv-checker-rs` | Rust 后端，维护 `Cargo.toml`、后端 README，以及实际运行的 `web/` 静态产物 |
| `iptv-checker-web` | Web 前端源码，维护 `package.json` 和构建流程 |

`iptv-checker-player` 和 Tauri 桌面端使用独立发布线；只有用户明确要求时才修改其版本或提交。

## 1. 提交前检查

1. 分别在相关仓库执行 `git status --short`、`git branch --show-current`，确认分支和已有改动。
2. 保留用户已有改动，不覆盖、不还原不属于自己的文件。发现无法区分的改动时先说明。
3. 确认本次版本号。用户未指定时，补丁修复递增 patch；同时检查现有标签和其他分支，避免使用已经存在的版本。
4. 检查各仓库的 `AGENTS.md` 和项目测试、构建命令，遵循仓库现有约定。

## 2. 同步版本号

- 后端：更新 `iptv-checker-rs/Cargo.toml` 的 `package.version`。
- 前端：更新 `iptv-checker-web/package.json` 的 `version`；如果仓库存在 `package-lock.json`，同步锁文件中的版本。
- 确认界面读取版本的来源，不要只改后端版本。
- 不擅自修改 Tauri 桌面端独立版本。

## 3. 更新日志

同一条目按仓库格式写入：

- `iptv-checker-rs/README.md` 的“更新日志”。
- `iptv-checker/README.md` 和 `README_EN.md` 的“最近更新”。
- `iptv-checker/CHANGELOG.md` 的完整版本条目。

条目应包含问题现象、根因或修复行为、用户可见优化，以及相关 issue 链接。性能数据必须注明数据规模和测试阶段，不把局部阶段耗时描述成整个接口耗时。

## 4. 构建并迁移 Web 产物

只要前端源码、前端版本或界面展示发生变化，就必须重新构建：

```bash
cd iptv-checker-web
npm install --no-package-lock  # 仅 node_modules 不存在时；有锁文件时优先 npm ci
make migrade
```

`make migrade` 会执行 `npm run build`，并将 `dist/` 复制到 `iptv-checker-rs/web/`。仅提交 `iptv-checker-web` 的源码或版本号不会让后台界面生效。

构建后必须：

1. 检查 `iptv-checker-rs/web/index.html` 是否引用本次生成的哈希 JS/CSS 文件。
2. 确认新 JS 产物包含目标版本号，且不包含被替换的旧版本号。
3. 清理不再被引用、由本次构建替换的旧哈希产物；保留仍在使用的公共图片、CSS、favicon 等文件。
4. 将 `iptv-checker-rs/web/` 中新增、修改和删除的构建文件全部纳入后端提交。

## 5. 验证与清理

- 前端：`npm run build` 必须成功。
- 后端：运行项目测试以及与本次修改直接相关的回归测试。macOS 上若 Rust 工具链与系统架构不匹配，先切换到已安装的匹配工具链，不用跳过测试代替处理。
- 验证用户原始场景，不能只检查导入或编译。
- 如果存在与本次无关的失败，记录失败名称和原因；不要顺手修复或声称全部测试通过。
- 执行 `git diff --check`，检查暂存前后的差异。
- 删除本次测试生成且不需要保留的临时文件、日志和未跟踪构建缓存，不删除已有用户文件。

## 6. 分别提交

每个有改动的仓库独立提交：

1. `iptv-checker-web`：前端源码和版本号。
2. `iptv-checker-rs`：后端代码、后端版本、后端 README，以及 `web/` 中的实际前端产物。
3. `iptv-checker`：中英文 README、CHANGELOG 和发布流程文件。

没有改动的仓库不要创建空提交。暂存时明确列出文件，避免 `git add .` 带入无关内容；提交前检查：

```bash
git diff --cached --stat
git diff --cached --check
```

只有用户要求提交时才执行 `git commit`。只有用户明确要求时才推送、打标签或创建 Release，不在提交时自动执行这些操作。

## 7. 最终汇报

- 列出每个仓库的提交哈希和提交说明。
- 列出前后端版本、构建结果和测试结果。
- 明确说明未解决的测试失败或未完成事项。
- 确认各仓库工作区状态，并说明是否已推送。

## 完成检查清单

- [ ] 前后端版本一致，且未误改独立桌面端版本
- [ ] 主仓库 README、英文 README、CHANGELOG 已更新
- [ ] 后端 README 已更新
- [ ] Web 已重新构建，产物位于 `iptv-checker-rs/web/`
- [ ] `web/index.html` 引用新产物，旧哈希文件已合理清理
- [ ] 相关测试和原始场景已验证
- [ ] 各仓库分别提交，暂存内容无无关文件
- [ ] 已报告提交哈希、测试状态和推送状态
