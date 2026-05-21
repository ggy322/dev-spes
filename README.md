# dev-spes 🐉

王叶（师父）的 Cline 指令仓库。

记录所有给 Cline 下达的任务 prompt，按项目分包管理。

## 目录结构

```
/root/cline-tasks/
├── README.md                 # 本文件
├── .gitignore
├── templates/
│   └── task_template.md      # 标准 prompt 模板
│
├── sudoku/                   # 每个项目一个子目录
│   ├── tasks/                # 该项目所有 Cline 任务 prompt
│   │   ├── 01-web-version.md
│   │   └── ...
│   └── notes/                # 项目笔记
│       └── 技术选型.md
│
└── archived/                 # 已归档
    └── sudoku/
        └── tasks/
```

## 命名规则

- 任务文件：`序号-任务描述.md`（e.g. `01-web-version.md`）
- 项目目录：`项目名/`（全部小写，短横线连接）

## 工作流

1. 师父在 TG 下指令
2. 盘古写 prompt 文件到 `/root/cline-tasks/项目/tasks/`
3. 师父复制关键指令给 Cline
4. Cline 自动编程
5. 盘古验证
6. 验证通过 → `git add . && git commit -m "xxx" && git push`

## GitHub

仓库地址：待创建
