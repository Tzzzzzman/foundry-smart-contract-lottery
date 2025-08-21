# 可证明公平性的彩票智能合约

## 实现的功能
1. 用户可以购买彩票
    1. 彩票的费用将支付给最后的赢家
2. 经过X时间，将进行自动抽奖
3. 将使用Chainlink VRF 和 Chainlink Automation来完成
    1. Chainlink VRF：用于生成真随机数
    2. Chainlink Automation： 用于设置自动抽奖的时间周期