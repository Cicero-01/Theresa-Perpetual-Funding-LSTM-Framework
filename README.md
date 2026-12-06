# Theresa-Perpetual-Funding-LSTM-Framework
Theresa is a LSTM (Long Short-Term Memory) model for universal crypto perpetual futures funding rate forecasting and downside risk warning via asymmetric loss. Here we represent her whole custom training framework, followed by an training example featuring a Delta-Neutral arbitrage case application.


## Introduction

作为一种**有监督学习算法**，长短期记忆模型`Long Short-Term Nenory, LSTM`本质上是一种改进了门控的的循环神经网络`Recurrent Neural Network, RNN`，含有一个记忆单元($c_t$)和三套门控（遗忘门、输入门和输出门）。

As a **Supervisede Learning Algorithm**, Long Short-Term Memory (LSTM) is a gated Recurrent Neural Network (RNN) architecture equipped with a dedicated memory cell ($`c_t`$) and three adaptive gates (Forget, Input, and Output). 

当处理的时间序列太长时，原生RNN通常会遇到**梯度消失**问题，导致模型没法记住更远的信息。 LSTM通过则可以通过记忆单元的状态保留长期记忆。

Standard RNNs suffer severely from **vanishing gradients** when processing multi-step sequences, causing them to forget earlier market regimes. LSTM resolves this by maintaining a continuous gradient highway across time steps, enabling the model to simultaneously retain long-term market drift and react to abrupt short-term funding shocks.

**期货永续合约**（Perpetual Future Contract）是Crypto市场的一种衍生品，分为U本位（U-Margined）和币本位（Coin-Margined）两种类型。和传统商品期货合约不同的是，**期货永续合约没有具体的交割日期**。为了使合约的价格不至于大幅偏离现价，永续合约设计者引入了**“资金费率”**这一机制：**费率通常每8小时收取一次；当费率为正时，多头方`LONG`就必须支付给空头方`Short`，反之费率为负时空头方就会自动付钱给多头方。**

**Perpetual Future Contract** is a Crypto derivative which can be divided into two types as U-Margined and Coin-Margined. Unlike traditional futures, **perpetual contracts have no expiration date**. To keep the contract price anchored to the underlying spot price, exchanges enforce a periodic **Funding Rate** mechanism (typically settled every 8 hours). **When the rate is positive, long positions pay short positions; when negative, shorts pay longs**. 
