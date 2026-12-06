# 离子液体（室温熔盐）：可设计离子型溶剂与电解质

- 日期 / date: 2026-12-06 13:08 (Asia/Shanghai)
- 学科 / field: 化学（Chemistry）— 绿色化学 / 溶剂与电解质材料
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

离子液体（ionic liquids, ILs）是熔点低于约 100 ℃、完全由有机或无机阳离子与阴离子构成的熔融盐体系，常被称为室温熔盐（room-temperature molten salts）。与分子溶剂不同，其液体状态来自大体积、不对称、柔性且电荷离域的离子结构对晶格能的削弱，因此性质可通过阳离子–阴离子组合进行“分子级设计”。

公开研究脉络的里程碑包括：

- 1914 年，Walden 报告了硝酸乙基铵（ethylammonium nitrate，[EtNH3]NO3），被视为最早的室温熔盐之一。
- 第一代氯铝酸根（chloroaluminate）离子液体在 1950 年代的铝电解/抛光研究中出现；Wilkes 与 Levisky 于 1982 年在 Inorganic Chemistry 21, 1263 报道了二烷基咪唑氯铝酸盐熔盐，用于电化学、光谱与合成。
- 1992 年，Wilkes 与 Zaworotko 在 J. Chem. Soc., Chem. Commun., 965 报道了空气与水稳定的 1-乙基-3-甲基咪唑（[Emim]+）离子液体，配 BF4−、PF6−、NO3− 等阴离子，标志第二代离子液体的开端。
- 2001 年前后，Rogers、Davis 等提出任务特定离子液体（task-specific ionic liquids, TSILs），即在离子结构上引入官能团以定向调控配位、分离或催化能力。
- 代表性研究者包括 Kenneth R. Seddon（贝尔法斯特 QUILL 中心，反应化学与工业应用）、Tom Welton（帝国理工学院，溶剂行为与“离子液体效应”的审慎检验）、Robin D. Rogers（官能化与分离应用）以及 Douglas R. MacFarlane（Monash 大学，电化学与新能源电解质）。

该方向兼具基础化学（离子间相互作用、氢键网络、液体结构与热力学）与产业价值（绿色溶剂、电池与电沉积电解质、萃取分离、催化介质、润滑与传热介质），公开研究热度与影响力长期处于化学材料前沿；截至本仓库建立，该方向尚未获得诺贝尔化学奖。

## 待解命题

核心开放问题：如何从阳离子与阴离子的结构特征，定量预测并调控离子液体的熔点、黏度、极性、配位能力、电化学窗口与稳定性？

朴素表述：给定一类候选离子（咪唑鎓、吡啶鎓、季铵、季鏻、吡咯烷鎓等阳离子，以及卤离子、四氟硼酸根、六氟磷酸根、双(三氟甲磺酰)亚胺等阴离子），是否存在一套可推广的结构–性质关系，使得研究者不必逐一实验试错，即可按目标用途设计出低熔点、低黏度、宽电化学窗口且环境可接受的离子液体？

形式化目标（对应 Topic.lean 中的开放命题 stub）：将“存在一套由离子结构到宏观溶剂性质的可预测设计规则”记为 candidateStatement；当前仅有经验规律与局部模型，完整、可外推的定量规则尚未建立，故命题以 open goal 标记。

## 预期贡献

- 理论层面：深化对离子型液体中库仑作用、氢键、范德华作用与构型熵如何共同决定熔点与输运性质的理解，连接熔融盐物理化学与分子溶剂热力学。
- 应用层面：为可持续溶剂、下一代电池与超电容电解质、金属萃取与分离、均相/负载催化介质、功能性润滑与传热流体提供可预测的材料设计路径。
- 方法层面：结构–性质定量关系可与计算化学、机器学习势及高通量实验结合，加速面向具体工艺的离子液体筛选。

## 局限与风险

- 证据强度：现有结论多为经验关联与有限体系测量，“离子结构决定性质”的定量、可外推规律尚未闭合；不得把经验趋势表述为普适定律。
- 早期“零蒸气压、必然绿色”的主张已被后续研究修正：部分离子液体存在可测挥发，黏度普遍较高，部分组分毒性或生物降解性不佳，成本与规模化回收仍是问题。
- 溶剂中是否存在普遍、独立于具体离子对的“离子液体效应”，曾被 Welton 等长期审慎质疑；多数反应差异更可能来自离子对结构、极性与配位环境的具体组合。
- 部分体系对水、氧或温度敏感，长期稳定性、副反应与工程放大数据不足；生命周期评估（LCA）常落后于合成与性能研究。
- 本仓库不把任何商业工艺或产品作为已验证结论；应用场景仅为方向性说明。

## 关键资料 References

1. Air and water stable ionic liquids in physical chemistry（含 Walden 1914、第一代/第二代历史）, Phys. Chem. Chem. Phys., RSC: https://pubs.rsc.org/en/content/articlehtml/2006/cp/b600519p
2. The making of iLiquids: the chemist's equivalent of the iPhone（Wilkes & Zaworotko 1992；Rogers/Davis TSIL 2001）, Chem. Commun., RSC: https://pubs.rsc.org/cc/article/49/26/2594/389678/The-making-of-iLiquids-the-chemist-s-equivalent-of
3. Room Temperature Ionic Liquids 讲义（Wilkes & Levisky 1982, Inorg. Chem. 21, 1263；Wilkes & Zaworotko 1992, Chem. Commun. 965）, University of Illinois: https://chemistry.illinois.edu/system/files/inline-files/Babcock.pdf
4. Ionic liquids: history, conception, applications, and perspectives（Walden 1914 硝酸乙基铵、代际演进）, Taylor & Francis, 2025: https://www.tandfonline.com/doi/full/10.1080/17518253.2025.2543910
5. Ionic liquid gels: catalysts for sustainability in synthesis, energy, electronics and medicine（Seddon 反应化学、MacFarlane 电化学脉络）, Phil. Trans. R. Soc. A, 2024: https://royalsocietypublishing.org/rsta/article/384/2316/20240301/480881/Ionic-liquid-gels-catalysts-for-sustainability-in
6. Ionic liquids 专题（Welton 论溶剂行为与“离子液体效应”）, Royal Society of Chemistry: https://www.rsc.org/images/Ionic%20Liquids_tcm18-180509.pdf
7. Chiral Ionic Liquids: Structural Diversity, Properties and Applications in Selected Separation Techniques（1996 年术语与 1992 稳定型文献脉络）, PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC7352568/

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文摘要。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）。
- lakefile.toml：Lake 工程配置，defaultTargets 与 lean_lib 名为 NobelDaily。
- lean-toolchain：固定 Lean 4 工具链版本。
- .gitignore：忽略构建产物与清单文件。
- CHANGELOG.md：版本变更记录（中英双语）。

## 生产与应用场景说明（方向性）

- 典型制备路线：先由相应胺/咪唑/吡啶与卤代烷进行烷基化得到卤化鎓盐，再经阴离子复分解（银盐、铵盐或离子交换）或酸碱中和引入目标阴离子，随后脱水、干燥与纯化；熔点通过提高离子不对称性、增大柔性与电荷离域、削弱晶格能来降低。
- 应用方向：有机合成与萃取分离介质、电池/超电容/电沉积电解质、催化与功能化反应介质、润滑与传热流体；具体配方与工艺须以实验验证和工程评估为准。

## 诚实边界

- “有望获奖”是基于公开研究热度、影响力与既有里程碑的选题判断，不构成获奖预测，也不代表本仓库提出了原创科研成果。
- 云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 标记开放目标，不代表已完成证明。
- 本仓库不存储、不提交任何凭证、token 或密码。

## 许可 / License

Apache-2.0。详见仓库内许可声明；文献与第三方资料版权归原作者所有。
