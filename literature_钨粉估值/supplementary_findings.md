# 钨粉估值文献补充发现

> 研究日期：2026-06-10
> 研究类型：deep-research 补充搜索
> 目的：补充先前文献综述（research_report.md）未覆盖的最新论文、市场数据和政策动态

---

## 一、2026年5-6月最新钨市场动态

### 1.1 价格走势：V型反转

2026年5-6月钨市场经历「急跌→筑底→反弹」走势：

| 时间段 | APT散单价（万元/吨） | 中颗粒钨粉（元/kg） | 市场状态 |
|-------|-------------------|-------------------|---------|
| 5月上旬深跌 | 75-80 → 65-68 | 1500-1550 → 1200-1250 | 加速下跌，成交滞缓 |
| 5月中旬 | 65-68 | 1125-1175 | 长单出台，跌势放缓 |
| 5月下旬筑底 | 63-67 | 1075-1150 | 刚需补库，观望为主 |
| 6月初反弹 | 70-72 → 76（长单） | 1135-1185 → 1300（钨协） | 流通改善，反弹150元/kg |
| 6月8-9日 | ~80（部分零单） | 出口WCP 176-181美元/kg | 矿端惜售，海外溢价 |

### 1.2 反弹驱动因素

1. **矿端惜售挺价**：65%黑钨精矿从低点约41.9万元/吨反弹至45-50万元/吨
2. **冶炼开工低位**：5月APT冶炼厂开工率低，6月刚复产，供应增量小
3. **下游补库启动**：合金企业前期低价库存逐步出清，开始进场补库
4. **海外高溢价**：欧洲APT CIF鹿特丹3000-3200美元/吨度，折合人民币174-191万/吨，大幅高于国内
5. **废钨政策收紧**：江西、湖南废钨回收"反向开票"收紧，带票货源紧俏

### 1.3 赣州钨协6月预测价

| 品种 | 6月预测价 | 环比变动 |
|------|----------|---------|
| 55%黑钨精矿 | 50.5万元/标吨 | 环比5月下调（但长单上调） |
| APT | 76万元/吨 | 环比5月下调26万元/吨 |
| **中颗粒钨粉** | **1300元/kg** | **环比5月下调620元/kg** |

章源钨业6月上半月长单：55%黑钨精矿50.5万元/标吨（环比+9.1万元/吨），APT 76万元/吨（环比+10万元/吨）。

---

## 二、新增学术论文

### 2.1 专攻钨制品价格预测

**① 朱文兴, 殷莲甜, 刘道林, 许菱 (2022).** 钨制品价格波动特征与预测方法应用研究——基于ARIMA-SVM-LSTM组合模型的分析. *价格理论与实践*, 2022(6).
- **数据**：2016.4-2021.7 钨粉日度价格（1246个观测值 → 271条周样本）
- **方法**：ARIMA(1,1,2)提取线性趋势 → SVM(RBF核)处理非线性 → LSTM(3层)做误差修正
- **结果**：L_ARIMA-SVM组合模型优于线性组合和各单一模型
- **对估值价值**：可直接用于网站的价格趋势预测模块

**② Hou, M., Liu, T., Yang, Y. et al. (2017).** A new hybrid constructive neural network method for impacting and its application on tungsten price prediction. *Applied Intelligence*, 47(1), 28-43.
- **方法**：提出HCNNM（混合构造神经网络），区分"冲击数据"（价格跳跃）和平滑趋势，分别用RBF神经网络和BP/SVM/ELM建模
- **关键发现**：价格跳跃不能被当作噪音处理——应单独建模
- **对估值价值**：2025-2026年政策冲击剧烈的背景下，分离"冲击"和"趋势"的思路非常有价值

**③ Dvořáček, J., Sousedíková, R., Krzemień, A., Suárez Sánchez, A. (2017).** Focus on some aspects of market price trends for tungsten. *Acta Montanistica Slovaca*, 22(2), 126-135.
- **方法**：GARCH(1,1)建模APT价格波动聚集性；MA模型预测周期趋势
- **数据**：Metal Bulletin 2002-2015 APT价格
- **发现**：政府干预扭曲了钨的自由市场定价

### 2.2 钨产业链价格传导

**④ Jia, N., An, H., Gao, X. et al. (2023).** The main transmission paths of price fluctuations for tungsten products along the industry chain. *Resources Policy*, 80, 103230.
- **方法**：构建"网络中的网络"（Network of Networks）模型，分析钨产业链价格传导路径
- **发现**：APT是整条链的关键传导节点，3步内完成80%+的价格传导
- **对估值价值**：为多级估值（精矿→APT→钨粉）提供理论基础，证明APT传导法的有效性

### 2.3 战略矿产估值方法论

**⑤ Zuo, R. et al. (2021).** A hybrid assessment model for mineral resource availability potentials. *Resources Policy*, 74, 102283.
- **覆盖矿物**：评估中国13种战略矿物（钼、钴、钨、镍、锂、铬、锆等）
- **分类**：钨被归类为"技术型战略矿产"（technology-based strategic mineral）
- **方法**：结合Hubbert地质模型和Hotelling经济机制

**⑥ 浙商证券 (2026-05).** 宏观深度报告：从周期性到战略性——战略矿产的安全价值重估.
- **核心观点**：战略矿产定价正从"成本加成+供需平衡"转向"战略稀缺溢价+地缘溢价+国防储备溢价"
- **覆盖**：锂、钴、镍、铜、稀土，框架可迁移到钨

### 2.4 通用金属ML预测方法（可迁移）

**⑦ Forecasting on metal resource spot settlement price: New evidence from the machine learning model.** *Resources Policy*, 81, 2023.
- 对比多种ML模型在金属资源现货价格预测上的表现

**⑧ Non-Ferrous Metal Price Point and Interval Prediction Based on Variational Mode Decomposition and Optimized LSTM Network.** *Mathematics*, 11(12), 2738, 2023.
- VMD分解 + 优化LSTM → 点预测和区间预测

**⑨ A novel non-ferrous metal price hybrid forecasting model based on data preprocessing and error correction.**
- 数据预处理 + 误差校正的混合预测模型

---

## 三、2026年中国钨产业政策动态

### 3.1 核心政策框架

「十五五」规划将钨与稀土等36种矿产列入**国家级战略性矿产资源目录**，实行全链条闭环管理：

| 维度 | 措施 | 对估值影响 |
|------|------|-----------|
| **开采管控** | 总量控制指标连年偏紧，当年有效不结转；新矿权审批上收至自然资源部 | 供给刚性约束，易涨难跌 |
| **出口管制** | 25种核心钨产品纳入出口许可，一单一证；2026年1月商务部一号公告强化 | 内外价差拉大（国内76万 vs 欧洲174-191万） |
| **战略储备** | 国家和企业双轨储备，钨精矿及高端钨材纳入实物国储，常态化收储 | 收储形成价格底部 |
| **新《矿产资源法》** | 2026年6月《矿产资源法实施条例》施行 | 全链条闭环管理 |

### 3.2 中美博弈背景

- 2025年4月中国以稀土出口管制反制中美贸易战
- 2025年10月休战，管制暂停至2026年11月
- 美国推出120亿美元关键矿产战略储备计划
- **但短期内海外钨资源品位下降、新矿建设周期长、冶炼产能高度集中在中国，替代难度极大**

### 3.3 对估值的政策维度启示

在传统APT传导公式基础上，2026年估值需纳入：

```
P_钨粉 = P_APT × k_APT + F_加工 + π + Δ_政策溢价 + Δ_地缘溢价
```

其中：
- Δ_政策溢价：配额收紧/出口管制导致的供给收缩溢价
- Δ_地缘溢价：中美博弈、供应链安全溢价

---

## 四、可迁移的估值方法论

### 4.1 小金属通用估值框架

从类似小金属（钼、钴、稀土）研究归纳的可迁移方法：

| 方法 | 原应用领域 | 可迁移方向 |
|------|-----------|-----------|
| 成本传导法（原料+加工+利润） | 钼、钴 | 钨粉已有（APT→钨粉k=1.416） |
| 比价回归（历史价格比值） | 稀土（氧化镨/氧化钕） | APT/钨粉历史比价 |
| 政策冲击量化 | 稀土（出口管制事件） | 钨的配额/出口管制影响量化 |
| ML组合预测 | 多种有色/稀有金属 | ARIMA-SVM-LSTM已应用于钨粉 |
| 战略溢价因子 | 稀土、钴（刚果出口管制） | 钨的战略物资属性 |

### 4.2 推荐的综合估值架构

```
估值三层模型：
┌─ Level 1: 锚定 ← 赣州钨协预测价（官方权威）
├─ Level 2: 公式 ← APT传导 + 市场比价（定量基础）
└─ Level 3: 策略 ← 政策冲击 + 战略溢价 + 内外盘差（2026年新增）
```

---

## 参考文献

- Mysteel. (2026-06-09). *钨价大幅调整 供需博弈升级底部表现强势*. https://thj.mysteel.com/a/26060916/D12FB9B851725E2C.html
- Chinatungsten Online. (2026-06-08). *APT Price Retests RMB 800,000/ton Mark*. http://www.ctia.com.cn/en/news/50762.html
- 朱文兴等. (2022). 钨制品价格波动特征与预测方法应用研究. *价格理论与实践*, 2022(6). http://mp.weixin.qq.com/s?__biz=MzI0MzQxMzE4OA==&mid=2247486488
- Hou, M. et al. (2017). HCNNM for tungsten price prediction. *Applied Intelligence*, 47(1), 28-43.
- Dvořáček, J. et al. (2017). Tungsten market price trends. *Acta Montanistica Slovaca*, 22(2), 126-135.
- Jia, N. et al. (2023). Price transmission paths for tungsten products. *Resources Policy*, 80, 103230.
- Zuo, R. et al. (2021). Hybrid assessment model for mineral resource availability. *Resources Policy*, 74, 102283.
- 浙商证券. (2026-05). *从周期性到战略性：战略矿产的安全价值重估*.
- 光大证券. (2026). *战略金属行业2026年投资策略：供需向好与资源民族主义共振*.
- Mysteel. (2026-03). *「十五五」规划纲要对钨钼钒钛铌钽锆相关行业的影响*. https://m.mysteel.com/a/26033018/
- Mysteel. (2026-05). *《矿产资源法实施条例》解读*. https://news.mysteel.com/a/26052108/
- *Forecasting on metal resource spot settlement price: New evidence from the ML model*. Resources Policy, 81, 2023.
- *Non-Ferrous Metal Price Prediction Based on VMD and Optimized LSTM*. Mathematics, 11(12), 2738, 2023.

---

## 数据快照（用于网站校准）

| 指标 | 2025-05 | 2026-01(钨协) | 2026-04(钨协) | 2026-05(低点) | 2026-06(当前) |
|------|---------|--------------|--------------|--------------|--------------|
| APT（万元/吨） | 23.87 | 67 | 144 | ~63-66 | 76 |
| 钨粉（元/kg） | 351.6 | 1150 | 2350 | ~1075-1150 | 1300(钨协) |
| 黑钨精矿（万元/标吨） | 16.26 | 46 | 93 | ~41.9 | 50.5 |
