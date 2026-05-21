# 盘古数独 — Web版

## 目标
将 TG Bot 数独升级为 Web 网页版，本地 Flask 服务，浏览器打开即玩。

## 需求文档
参考：`notes/需求文档.md`

## Cline 指令（给 Cline 的 prompt）

> Cline，读 `/root/cline-tasks/sudoku/notes/需求文档.md`，按需求文档实现盘古数独 Web 版。先创建项目目录 `/root/pangu-projects/sudoku-web/`，分三步：1) 写 `sudoku_engine.py` 9×9 数独核心 2) 写 `server.py` Flask 后端 3) 写 `static/index.html` 前端页面。做完跑起来让我验证。

## 验证
- [x] 服务能启动，`curl localhost:18888` 返回 200
- [x] 浏览器打开能看到 9×9 棋盘
- [x] 数字按钮、功能按钮正常
- [x] 控制台无 JS 错误
- [x] 新游戏弹窗 / 选难度

## 完成时间
2026-05-22
