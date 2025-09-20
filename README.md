# 多因子量化交易框架

## 项目概述

这是一个使用Python和Rust构建的多因子量化交易框架。该框架旨在提供一个从数据处理到回测的完整工作流程，同时利用Rust的高性能特性来加速计算密集型任务。

## 技术栈

- **Python**: 用于主要逻辑、数据处理和因子分析。
- **Rust**: 用于性能敏感的计算模块，如因子计算和回测核心。
- **PyO3**: 用于在Python和Rust之间创建绑定。
- **Pandas, NumPy**: 用于数据操作和数值计算。
- **Jupyter Notebooks**: 用于探索性数据分析和研究。

## 架构图

```
[ 用户/策略师 ]
      |
      v
[ Jupyter Notebooks (研究) ]
      |
      v
[ Python 框架 ] --(调用)--> [ Rust 核心模块 ]
  |        |        |
  |        |        v
  |        |   [ 高性能计算 ]
  |        |
  |        v
  |   [ 因子库 ]
  |
  v
[ 回测引擎 ]
  |
  v
[ 数据处理器 ]
  |
  v
[ 数据存储 (CSV, Parquet, etc.) ]
```

## 目录结构

```
.
├── data/                # 原始和处理后的数据
├── notebooks/           # Jupyter notebooks 用于研究
├── src/
│   ├── py/              # Python 源代码
│   │   ├── data_handler/    # 数据加载和预处理
│   │   ├── factor_lab/      # 因子计算、检验和合成
│   │   ├── backtester/      # 回测引擎
│   │   └── rust_binding/    # Rust 模块的 Python 绑定
│   └── rs/              # Rust 源代码
│       ├── src/
│       │   └── lib.rs   # Rust 库入口
│       └── Cargo.toml   # Rust 项目配置
├── tests/               # 测试代码
├── .gitignore           # Git 忽略文件
├── pyproject.toml       # Python 项目配置
└── README.md            # 项目文档
```

## 模块功能介绍

### 数据处理 (`src/py/data_handler`)
- **功能**: 负责从各种数据源（如CSV, Parquet, 数据库）加载数据。
- **职责**: 数据清洗、预处理、对齐和格式化，为后续的因子计算和回测做准备。

### 因子库 (`src/py/factor_lab`)
- **功能**: 实现、检验和管理各种alpha因子。
- **职责**:
    - **因子计算**: 基于预处理后的数据计算因子值。部分计算密集型因子可由Rust实现。
    - **因子检验**: 提供工具来评估单个因子的有效性，如IC/IR分析、分层收益分析等。
    - **因子合成**: 将多个因子合成为一个综合因子。

### 回测引擎 (`src/py/backtester`)
- **功能**: 模拟交易策略并评估其历史表现。
- **职责**:
    - **事件驱动**: 支持基于时间序列数据的事件驱动回测。
    - **组合构建**: 根据因子信号构建投资组合。
    - **交易成本**: 考虑交易成本和滑点。
    - **性能评估**: 计算夏普比率、最大回撤等关键性能指标。
    - **Rust加速**: 核心的回测循环和性能计算可以使用Rust来提升速度。

## 安装与设置

1.  **克隆仓库**:
    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```

2.  **安装Python环境**:
    建议使用虚拟环境。
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    pip install -r requirements.txt
    ```

3.  **安装Rust环境**:
    请参考 [Rust官网](https://www.rust-lang.org/tools/install) 的指引安装Rust和Cargo。

4.  **构建Rust模块**:
    ```bash
    cd src/rs
    cargo build --release
    ```
    这将在 `target/release` 目录下生成一个动态链接库（`.so` 或 `.dll`），Python可以通过PyO3来调用。

## 使用示例

```python
# 示例: 加载数据
from src.py.data_handler import loader
price_data = loader.load_price_data('data/prices.csv')

# 示例: 计算因子
from src.py.factor_lab import momentum
momentum_factor = momentum.calculate_momentum(price_data, window=20)

# 示例: 运行回测
from src.py.backtester import engine
results = engine.run_backtest(price_data, momentum_factor)
print(results.summary())
```

## 如何贡献

我们欢迎任何形式的贡献！如果您想为项目做出贡献，请遵循以下步骤：

1.  Fork本仓库。
2.  创建一个新的分支 (`git checkout -b feature/your-feature-name`)。
3.  提交您的更改 (`git commit -m 'Add some feature'`)。
4.  将您的分支推送到远程仓库 (`git push origin feature/your-feature-name`)。
5.  创建一个Pull Request。

请确保您的代码遵循项目编码规范，并为新功能添加适当的测试。
