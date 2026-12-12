# Theresa-Perpetual-Funding-LSTM-Framework
Theresa is a LSTM (Long Short-Term Memory) model for universal crypto perpetual futures funding rate forecasting and downside risk warning via asymmetric loss. Here we represent her whole custom training framework, followed by an training example featuring a Delta-Neutral arbitrage case application.


## 1.引言 Introduction

作为一种**有监督学习算法**，长短期记忆模型`Long Short-Term Nenory, LSTM`本质上是一种改进了门控的的循环神经网络`Recurrent Neural Network, RNN`，含有一个记忆单元($c_t$)和三套门控（遗忘门、输入门和输出门）。

As a **Supervisede Learning Algorithm**, Long Short-Term Memory (LSTM) is a gated Recurrent Neural Network (RNN) architecture equipped with a dedicated memory cell ($`c_t`$) and three adaptive gates (Forget, Input, and Output). 

当处理的时间序列太长时，原生RNN通常会遇到**梯度消失**问题，导致模型没法记住更远的信息。 LSTM通过则可以通过记忆单元的状态保留长期记忆。

Standard RNNs suffer severely from **vanishing gradients** when processing multi-step sequences, causing them to forget earlier market regimes. LSTM resolves this by maintaining a continuous gradient highway across time steps, enabling the model to simultaneously retain long-term market drift and react to abrupt short-term funding shocks.

**期货永续合约**（Perpetual Future Contract）是Crypto市场的一种衍生品，分为U本位（U-Margined）和币本位（Coin-Margined）两种类型。和传统商品期货合约不同的是，**期货永续合约没有具体的交割日期**。为了使合约的价格不至于大幅偏离现价，永续合约设计者引入了**资金费率**这一机制：**费率通常每8小时收取一次；当费率为正时，多头方`LONG`就必须支付给空头方`Short`，反之费率为负时空头方就会自动付钱给多头方。**

**Perpetual Future Contract** is a Crypto derivative which can be divided into two types as U-Margined and Coin-Margined. Unlike traditional futures, **perpetual contracts have no expiration date**. To keep the contract price anchored to the underlying spot price, exchanges enforce a periodic **Funding Rate** mechanism (typically settled every 8 hours). **When the rate is positive, long positions pay short positions; when negative, shorts pay longs**. 

根据这种特性，我们可以设计一种**Delta中性的套利策略**：在现货、期货永续合约市场上持有价值相同、方向相反的仓位，在的Δ≈0的情况下通过期货市场的仓位持续赚取资金费率。

Based on this mechanism, traders can design a **Delta-Neutral Arbitrage Strategy**：By simultaneously holdinga**a Spot position and an equal-notional, reversed Perpetual position**, directional price exposure cancels out (Δ≈0). The portfolio earns the cumulative funding rate as market-neutral yield.

理论上的Delta Neutral策略存在2种相反的实现方式，但是**在现货市场做空需要通过交易所的杠杆账户（Margin）借入Crypto进行抛售，这就引入了昂贵的利息成本**。而流动性强的主流永续合约交易对（如`BTC-USDT`和`BTC-USDC`）的费率长期为正，因此我们只讨论持有**现货多头+合约空头**的情况构建对冲策略并训练模型。

Theoretically there are two reversed methods to achieve Delta Neutral. However, holding a Spot Short Position requires to open the Margin Account and borrow Crypto for selling, which will cause a large amount of interests. While funding rates of mainstream Perpetual Contracts (e.g. `BTC-USDT` and `BTC-USDC`) stay postive most of time, we only discuss the stratgey of **Spot Long and Future Short**.

基于这样的交易策略，我们使用**LSTM**构建了一个永续合约费率预测工具`Theresa`。`Theresa`的训练框架使用了非对称损失函数而非经典的MSE/MAE损失函数，以增强其对负费率的预测表现。


## 2.快速开始 Quick Start

## 3.如何使用自己的数据 How to Use Your Own Data

## 4.训练诊断与性能评估 Diagnostics & Performance


## ⚠️**免责声明 / Disclaimer:** 

本工具仅供研究学习使用，**不构成任何投资或财务建议**。开发者及贡献者对因使用本软件或其中代码所造成的任何直接或间接财务损失，不承担任何法律责任。金融市场交易具有极高风险，请在真实交易前进行充分测试，并自行承担所有风险 (DYOR)。

This project and its tools are provided for educational and research purposes only and **do not constitute financial or investment advice**. The developers and contributors assume no legal responsibility or liability for any direct or indirect financial losses incurred from the use of this software. Trading in financial markets involves significant risk. Always do your own research (DYOR) and test thoroughly before real trading.
