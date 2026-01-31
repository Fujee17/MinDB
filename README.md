# MinDB 🗃️

[![Rust](https://img.shields.io/badge/Rust-1.65+-orange.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

一个用于教学目的的最小关系型数据库引擎，用纯Rust编写。

## ✨ 特性

- [ ] 内存存储引擎（跳表、B+树）
- [ ] 持久化存储（WAL日志）
- [ ] SQL子集支持（SELECT/INSERT/CREATE）
- [ ] 事务支持（ACID）
- [ ] 命令行交互界面
- [ ] Web监控面板

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/Fujee17/MinDB.git
cd MinDB

# 运行测试
cargo test

# 启动CLI
cargo run --bin mindb