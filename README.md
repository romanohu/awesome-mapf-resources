# Awesome MAPF Resources

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT) ![RRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

<img src="./assets/mapf_demo_866.svg" width="100%" alt="866 agents follow collision-free LaCAM paths to their assigned goals, filling every cell of the letters MAPF.">

---

A list aiming to broadly cover excellent papers, repositories, websites, and videos related to Multi-Agent Pathfinding (MAPF)

Contributions welcome! Feel free to open a Pull-requests!

> Note : If you find any typos or incorrect information, I'd greatly appreciate it if you could report them through Issues, Pull-requests or other Contact Methods.　&#x1F64F;

## Contents

MAPF is the problem of computing optimal, collision-free paths for multiple agents from their start positions to their respective goals in a shared environment. 

- [Papers](#papers)
    - [Survey](#survey)
    - [Benchmarks and Testbeds](#benchmarks-and-testbeds)
    - [Search-based Approach](#search-based-approach)
    - [Sampling-based Approach](#sampling-based-approach)
    - [Learning-based Approach](#learning-based-approach)
    - [Hybrid Approach](#hybrid-approach)
    - [Lifelong MAPF](#lifelong-mapf)
    - [Target Assignment and Path Finding (TAPF)](#target-assignment-and-path-finding-tapf)
    - [Collision Resolution](#collision-resolution)
- [Repositories](#repositories)
    - [Solver Implementations](#solver-implementations)
        - [Search](#search)
        - [CBS Family](#cbs-family)
        - [LaCAM Family](#lacam-family)
        - [LNS Family](#lns-family)
        - [Collision Resolution](#collision-resolution-1)
        - [Lifelong MAPF](#lifelong-mapf-1)
        - [TAPF](#tapf)
        - [Learning-based](#learning-based)
        - [Hybrid](#hybrid)
        - [Others](#others)
    - [Benchmarks & Visualization Tools & Testbed](#benchmarks--visualization-tools--testbed)
    - [Review Repos](#review-repos)
- [Websites](#websites)
- [Videos](#videos)

## Papers　&#x1f4d6;

Machine-readable citations for every paper in this section are available in [references.bib](./references.bib). Venue abbreviations are defined in [bibliography-macro.bib](./bibliography-macro.bib). Publication years refer to the peer-reviewed version when available; otherwise, the first arXiv release year is used.

### Survey

**Multi-Agent Path Finding – An Overview** \
Roni Stern \
2019, [[Springer](https://link.springer.com/chapter/10.1007/978-3-030-33274-7_6)] 

**Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks** \
Roni Stern, Nathan Sturtevant, Ariel Felner, Sven Koenig, Hang Ma, Thayne Walker, Jiaoyang Li, Dor Atzmon, Liron Cohen, T. K. Satish Kumar, Eli Boyarski, Roman Bartak \
2019, [[arXiv](https://arxiv.org/abs/1906.08291)] 

**Problem Compilation for Multi-Agent Path Finding: a Survey** \
Pavel Surynek \
2022, [[IJCAI](https://www.ijcai.org/proceedings/2022/783)] [[video](https://www.ijcai.org/proceedings/2022/video/783)] 

**A Comprehensive Review on Leveraging Machine Learning for Multi-Agent Path Finding** \
Jean-Marc Alkazzi, Keisuke Okumura \
2024, [[IEEE Access (Open Access)](https://ieeexplore.ieee.org/abstract/document/10506521/)] [[repo](https://github.com/jeanmarcalkazzi/mapf-ml-review)] [[LIVE](https://jeremarc.com/projects/ml-review/)]

**Where Paths Collide: A Comprehensive Survey of Classic and Learning-Based Multi-Agent Pathfinding** \
Shiyue Wang, Haozheng Xu, Yuhan Zhang, Jingran Lin, Changhong Lu, Xiangfeng Wang, Wenhao Li \
2025, [[arXiv](https://arxiv.org/abs/2505.19219)] 


**42+ Flavors of Multi-Agent Path Finding** \
David Zahrádka, Miroslav Kulich, Jiří Švancara, Roman Barták \
2026, [[JAIR](https://www.jair.org/index.php/jair/article/view/21183)]

### Benchmarks and Testbeds

**POGEMA: A Benchmark Platform for Cooperative Multi-Agent Pathfinding** (POGEMA) \
Alexey Skrynnik, Anton Andreychuk, Anatolii Borzilov, Alexander Chernyavskiy, Konstantin Yakovlev, Aleksandr Panov \
2025, [[ICLR](https://proceedings.iclr.cc/paper_files/paper/2025/hash/10d19888a94f390e58f922ab3937e1cb-Abstract-Conference.html)] [[code](https://github.com/Cognitive-AI-Systems/pogema)]

**Lifelong Scalable Multi-Agent Realistic Testbed and A Comprehensive Study on Design Choices in Lifelong AGV Fleet Management Systems** (LSMART) \
Jingtian Yan, Yulun Zhang, Zhenting Liu, Han Zhang, He Jiang, Jingkai Chen, Stephen F. Smith, Jiaoyang Li \
2026, [[arXiv](https://arxiv.org/abs/2602.15721)] [[website](https://smart-mapf.github.io/lifelong-smart/)] [[code](https://github.com/smart-mapf/lifelong-smart)]

### Search-based Approach

**Finding Optimal Solutions to Cooperative Pathfinding Problems** \
Trevor Standley \
2010, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/7564)] [[code](https://github.com/Urist/CooperativePathfinding?tab=readme-ov-file)]

**The Increasing Cost Tree Search for Optimal Multi-Agent Pathfinding** (ICTS)\
Guni Sharon, Roni Stern, Meir Goldenberg, Ariel Felner \
2013, [[Artificial Intelligence](https://www.sciencedirect.com/science/article/pii/S0004370212001543)]

**Conflict-based search for optimal multi-agent pathfinding** (CBS)\
Guni Sharon, Roni Stern, Ariel Felner, Nathan R. Sturtevant \
2015, [[ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0004370214001386)] [[code](https://github.com/whoenig/libMultiRobotPlanning)]

**Suboptimal Variants of the Conflict-Based Search Algorithm for the Multi-Agent Pathfinding Problem** (ECBS)\
Max Barer, Guni Sharon, Roni Stern, Ariel Felner \
2014, [[SoCS](https://ojs.aaai.org/index.php/SOCS/article/view/18315)] [[code](https://github.com/whoenig/libMultiRobotPlanning)]

**ICBS: Improved Conflict-Based Search Algorithm for Multi-Agent Pathfinding** (ICBS) \
Eli Boyarski, Ariel Felner, Roni Stern, Guni Sharon, David Tolpin, Oded Betzalel, Eyal Shimony \
2015, [[IJCAI](https://www.ijcai.org/Abstract/15/110)] [[code](https://github.com/gloriyo/MAPF-ICBS)]

**Subdimensional expansion for multirobot path planning** (M\*)\
Glenn Wagner, Howie Choset \
2015, [[ScienceDirect](https://www.sciencedirect.com/science/article/pii/S0004370214001271)] [[video](https://www.youtube.com/watch?v=pfeBNvOqzvE)] [[code](https://github.com/rap-lab-org/public_cppmomapf)]

**Searching with Consistent Prioritization for Multi-Agent Path Finding** (PBS)\
Hang Ma, Daniel Harabor, Peter J. Stuckey, Jiaoyang Li, Sven Koenig \
2019, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/4758)] [[arXiv](https://arxiv.org/abs/1812.06356)] [[code](https://github.com/Jiaoyang-Li/PBS)]

**Disjoint Splitting for Multi-Agent Path Finding with Conflict-Based Search** (CBS with disjoint splitting)\
Jiaoyang Li, Daniel Harabor, Peter J. Stuckey, Ariel Felner, Hang Ma, Sven Koenig \
2019, [[ICAPS](https://ojs.aaai.org/index.php/ICAPS/article/view/3487)]

**Improved Heuristics for Multi-Agent Path Finding with Conflict-Based Search** (CBSH2)\
Jiaoyang Li, Ariel Felner, Eli Boyarski, Hang Ma, Sven Koenig \
2019, [[IJCAI](https://www.ijcai.org/proceedings/2019/63)] [[code](https://github.com/Jiaoyang-Li/CBSH2)]


**Multi-Agent Pathfinding with Continuous Time** (CCBS) \
Anton Andreychuk, Konstantin Yakovlev, Dor Atzmon, Roni Stern \
2019, [[IJCAI](https://www.ijcai.org/proceedings/2019/6)] [[arXiv](https://arxiv.org/abs/1901.05506)] [[code](https://github.com/PathPlanning/Continuous-CBS)]

**EECBS: A Bounded-Suboptimal Search for Multi-Agent Path Finding** (EECBS)\
Jiaoyang Li, Wheeler Ruml, Sven Koenig \
2021, [[DOI](https://doi.org/10.1609/aaai.v35i14.17466)] [[code](https://github.com/Jiaoyang-Li/EECBS)]

**Flex Distribution for Bounded-Suboptimal Multi-Agent Path Finding** (FEECBS) \
Shao-Hung Chan, Jiaoyang Li, Graeme Gange, Daniel Harabor, Peter J. Stuckey, Sven Koenig \
2022, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/21162)] [[code](https://github.com/shchan13/FEECBS)]

**Pairwise Symmetry Reasoning for Multi-Agent Path Finding Search** (CBSH2-RTC) \
Jiaoyang Li, Daniel Harabor, Peter J. Stuckey, Hang Ma, Graeme Gange, Sven Koenig \
2021, [[Artificial Intelligence](https://www.sciencedirect.com/science/article/pii/S0004370221001259)] [[arXiv](https://arxiv.org/abs/2103.07116)] [[code](https://github.com/Jiaoyang-Li/CBSH2-RTC?tab=readme-ov-file)]

**Anytime Multi-Agent Path Finding via Large Neighborhood Search** (MAPF-LNS) \
Jiaoyang Li, Zhe Chen, Daniel Harabor, Peter J. Stuckey, Sven Koenig \
2021, [[IJCAI](https://www.ijcai.org/proceedings/2021/568)] [[code](https://github.com/Jiaoyang-Li/MAPF-LNS)]

**MAPF-LNS2: Fast Repairing for Multi-Agent Path Finding via Large Neighborhood Search** (MAPF-LNS2)\
Jiaoyang Li, Zhe Chen, Daniel Harabor, Peter J. Stuckey, Sven Koenig \
2022, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/21266)] [[code](https://github.com/Jiaoyang-Li/MAPF-LNS2)]

**Adaptive Anytime Multi-Agent Path Finding Using Bandit-Based Large Neighborhood Search** (BALANCE) \
Thomy Phan, Taoan Huang, Bistra Dilkina, Sven Koenig \
2024, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/29701)] [[arXiv](https://arxiv.org/abs/2312.16767)] [[code](https://github.com/thomyphan/anytime-mapf)]

**Anytime Multi-Agent Path Finding with an Adaptive Delay-Based Heuristic** (ADDRESS)\
Thomy Phan, Benran Zhang, Shao-Hung Chan, Sven Koenig \
2025, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/34495)] [[code](https://github.com/JimyZ13/ADDRESS)]

**LaCAM: Search-Based Algorithm for Quick Multi-Agent Pathfinding** (LaCAM)\
Keisuke Okumura \
2023, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/26377)] [[arXiv](https://arxiv.org/abs/2211.13432)] [[website](https://kei18.github.io/lacam/)] [[code](https://github.com/Kei18/lacam)]

**Improving LaCAM for Scalable Eventually Optimal Multi-Agent Pathfinding** (LaCAM\*)\
Keisuke Okumura \
2023, [[IJCAI](https://www.ijcai.org/proceedings/2023/28)] [[arXiv](https://arxiv.org/abs/2305.03632)] [[website](https://kei18.github.io/lacam2/)] [[code](https://github.com/Kei18/lacam2)]

**Engineering LaCAM\*: Towards Real-Time, Large-Scale, and Near-Optimal Multi-Agent Pathfinding** (LaCAM3)\
Keisuke Okumura \
2024, [[AAMAS](https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1501.pdf)] [[code](https://github.com/Kei18/lacam3)]

**Real-Time LaCAM for Real-Time MAPF** \
Runzhe Liang, Rishi Veerapaneni, Daniel Harabor, Jiaoyang Li, Maxim Likhachev \
2025, [[SoCS (Short Paper)](https://ojs.aaai.org/index.php/SOCS/article/view/35993)]

**Local Guidance for Configuration-Based Multi-Agent Pathfinding** (LG-LaCAM)\
Tomoki Arita, Keisuke Okumura \
2026, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/40169)] [[arXiv](https://arxiv.org/abs/2510.19072)] [[code](https://github.com/allegorywrite/lg_lacam)]

**A Lightweight Traffic Map for Efficient Anytime LaCAM\*** (LTM-LaCAM\*)\
Bojie Shen, Yue Zhang, Zhe Chen, Daniel Harabor \
2026, [[arXiv](https://arxiv.org/abs/2603.07891)]

**Distributed Local Guidance for High-Performance MAPF** (DLG)\
Haruki Watanabe, Keisuke Okumura \
2027 (AAMAS, accepted), [[arXiv](https://arxiv.org/abs/2612.12689)] [[code](https://github.com/tiffanyandcom/dlg)]

**db-CBS: Discontinuity-Bounded Conflict-Based Search for Multi-Robot Kinodynamic Motion Planning** (db-CBS) \
Akmaral Moldagalieva, Joaquim Ortiz-Haro, Marc Toussaint, Wolfgang Hönig \
2024, [[IEEE](https://doi.org/10.1109/ICRA57147.2024.10610999)] [[arXiv](https://arxiv.org/abs/2309.16445)] [[code](https://github.com/IMRCLab/db-CBS)]

**db-LaCAM: Fast and Scalable Multi-Robot Kinodynamic Motion Planning with Discontinuity-Bounded Search and Lightweight MAPF** (db-LaCAM) \
Akmaral Moldagalieva, Keisuke Okumura, Amanda Prorok, Wolfgang Hönig \
2026, [[arXiv](https://arxiv.org/abs/2512.06796)] [[video](https://www.youtube.com/watch?v=K7xUFpH7a48)] [[code](https://github.com/IMRCLab/db-lacam)]


### Sampling-based Approach

**Multi-agent RRT\*: Sampling-based Cooperative Pathfinding (Extended Abstract)** (Multi-agent RRT\*)\
Michal Čáp, Peter Novák, Jiří Vokřínek, Michal Pěchouček \
2013, [[arXiv](https://arxiv.org/abs/1302.2828)] 

**Cooperative Pathfinding Based on Memory-Efficient Multi-Agent RRT\*** (MA-RRT\*FN)\
Jinmingwu Jiang, Kaigui Wu \
2020, [[arXiv](https://arxiv.org/abs/1911.03927)]

**Representation-Optimal Multi-Robot Motion Planning using Conflict-Based Search** (CBS-MP) \
Irving Solis, Read Sandström, James Motes, Nancy M. Amato \
2020, [[arXiv](https://arxiv.org/abs/1909.13352)] [[code](https://github.com/aria-systems-group/Multi-Robot-OMPL)]

**Conflict-based Search for Multi-Robot Motion Planning with Kinodynamic Constraints** (K-CBS) \
Justin Kottinger, Shaull Almagor, Morteza Lahijanian \
2022, [[arXiv](https://arxiv.org/abs/2207.00576)] [[code](https://github.com/IMRCLab/Kinodynamic-Conflict-Based-Search)]


### Learning-based Approach

**PRIMAL: Pathfinding via Reinforcement and Imitation Multi-Agent Learning** (PRIMAL) \
Guillaume Sartoretti, Justin Kerr, Yunfei Shi, Glenn Wagner, T. K. Satish Kumar, Sven Koenig, Howie Choset \
2019, [[IEEE](https://doi.org/10.1109/LRA.2019.2903261)] [[arXiv](https://arxiv.org/abs/1809.03531)] [[website](https://primalgrid.netlify.app/home)] [[code](https://github.com/gsartoretti/PRIMAL)]

**PRIMAL2: Pathfinding via Reinforcement and Imitation Multi-Agent Learning -- Lifelong** (PRIMAL2) \
Mehul Damani, Zhiyao Luo, Emerson Wenzel, Guillaume Sartoretti \
2021, [[IEEE](https://doi.org/10.1109/LRA.2021.3062803)] [[arXiv](https://arxiv.org/abs/2010.08184)] [[code](https://github.com/marmotlab/PRIMAL2)]

**Graph Neural Networks for Decentralized Multi-Robot Path Planning** \
Qingbiao Li, Fernando Gama, Alejandro Ribeiro, Amanda Prorok \
2020, [[IEEE](https://doi.org/10.1109/IROS45743.2020.9341668)] [[arXiv](https://arxiv.org/abs/1912.06095)]

**Message-Aware Graph Attention Networks for Large-Scale Multi-Robot Path Planning** (MAGAT)\
Qingbiao Li, Weizhe Lin, Zhe Liu, Amanda Prorok \
2021, [[IEEE](https://doi.org/10.1109/LRA.2021.3077863)] [[arXiv](https://arxiv.org/abs/2011.13219)] [[code](https://github.com/proroklab/magat_pathplanning)]

**Distributed Heuristic Multi-Agent Path Finding with Communication** (DHC) \
Ziyuan Ma, Yudong Luo, Hang Ma \
2021, [[IEEE](https://doi.org/10.1109/ICRA48506.2021.9560748)] [[arXiv](https://arxiv.org/abs/2106.11365)] [[code](https://github.com/ZiyuanMa/DHC)]

**Learning Selective Communication for Multi-Agent Path Finding** (DCC) \
Ziyuan Ma, Yudong Luo, Jia Pan \
2022, [[IEEE](https://doi.org/10.1109/LRA.2021.3139145)] [[arXiv](https://arxiv.org/abs/2109.05413)] [[code](https://github.com/ZiyuanMa/DCC)]

**CTRMs: Learning to Construct Cooperative Timed Roadmaps for Multi-agent Path Planning in Continuous Spaces** (CTRM) \
Keisuke Okumura, Ryo Yonetani, Mai Nishimura, Asako Kanezaki \
2022, [[AAMAS](https://www.ifaamas.org/Proceedings/aamas2022/pdfs/p972.pdf)] [[arXiv](https://arxiv.org/abs/2201.09467)] [[website](https://omron-sinicx.github.io/ctrm/)] [[code](https://github.com/omron-sinicx/ctrm)]

**SCRIMP: Scalable Communication for Reinforcement- and Imitation-Learning-Based Multi-Agent Pathfinding** (SCRIMP)\
Yutong Wang, Bairan Xiang, Shinan Huang, Guillaume Sartoretti \
2023, [[IEEE](https://doi.org/10.1109/IROS55552.2023.10342305)] [[arXiv](https://arxiv.org/abs/2303.00605)] [[code](https://github.com/marmotlab/SCRIMP)]

**MAPF-GPT: Imitation Learning for Multi-Agent Pathfinding at Scale** (MAPF-GPT)\
Anton Andreychuk, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik \
2025, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/34477)] [[arXiv](https://arxiv.org/abs/2409.00134)] [[website](https://sites.google.com/view/mapf-gpt/)] [[code](https://github.com/CognitiveAISystems/MAPF-GPT)]

**Work Smarter Not Harder: Simple Imitation Learning with CS-PIBT Outperforms Large-Scale Imitation Learning for MAPF** (SSIL) \
Rishi Veerapaneni, Arthur Jakobsson, Kevin Ren, Samuel Kim, Jiaoyang Li, Maxim Likhachev \
2025, [[IEEE](https://doi.org/10.1109/ICRA55743.2025.11128836)] [[arXiv](https://arxiv.org/abs/2409.14491)] [[website](https://arthurjakobsson.github.io/ssil_mapf/)] [[code](https://github.com/Rishi-V/ML-MAPF-with-Search)]

**Advancing Learnable Multi-Agent Pathfinding Solvers with Active Fine-Tuning** (MAPF-GPT-DDG)\
Anton Andreychuk, Konstantin Yakovlev, Aleksandr Panov, and Alexey Skrynnik \
2025, [[IEEE](https://doi.org/10.1109/IROS60139.2025.11247645)] [[arXiv](https://arxiv.org/abs/2506.23793)] [[website](https://sites.google.com/view/mapf-gpt-ddg)] [[code](https://github.com/Cognitive-AI-Systems/MAPF-GPT-DDG)]


**RAILGUN: A Unified Convolutional Policy for Multi-Agent Path Finding Across Different Environments and Tasks** (RAILGUN) \
Yimin Tang, Xiao Xiong, Jingyi Xi, Jiaoyang Li, Erdem Bıyık, Sven Koenig \
2025 (IROS), [[arXiv](https://arxiv.org/abs/2503.02992)]

**Pairwise is Not Enough: Hypergraph Neural Networks for Multi-Agent Pathfinding** (HMAGAT)\
Rishabh Jain, Keisuke Okumura, Michael Amir, Pietro Lio, Amanda Prorok \
2026, [[ICLR](https://openreview.net/pdf/2f4b84d6c3ef2826819f5bb2331e775478aba832.pdf)] [[arXiv](https://arxiv.org/abs/2602.06733)] [[code](https://github.com/proroklab/hmagat)]

**Learning to Communicate Locally for Large-Scale Multi-Agent Pathfinding** (LC-MAPF)\
Valeriy Vyaltsev, Alsu Sagirova, Anton Andreychuk, Oleg Bulichev, Yuri Kuratov, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik \
2026, [[arXiv](https://arxiv.org/abs/2605.07637)]

**PRIMAL3: Pathfinding via Reinforcement and Imitation Multi-Agent Learning - Leveraging LaCAM3** (PRIMAL3)\
Chengyang He, Tanishq Duhan, Gadiel Sznaier Camps, Fangyuan Wang, Yuhong Cao, Jiankai Sun, Ge Sun, Mac Schwager, Guillaume Sartoretti \
2026, [[arXiv](https://arxiv.org/abs/2608.04905)] [[website](https://marmotlab.github.io/PRIMAL3/)] [[code](https://github.com/marmotlab/PRIMAL3)]


**Decentralized Master-Mind: Joint Action Refinement through Iterative Intent Denoising in Multi-Agent Pathfinding** (DMM) \
Valeriy Vyaltsev, Anton Andreychuk, Taisia Zlotnikova, Konstantin Yakovlev, Aleksandr Panov, Alexey Skrynnik \
2026, [[arXiv](https://arxiv.org/abs/2609.32019)] [[code](https://github.com/CognitiveAISystems/DMM)]

**Map-Distribution Mixture-of-Experts for Multi-Agent Pathfinding** \
Fumimaro Suzuki, Keisuke Okumura \
2027 (AAMAS Findings, accepted), [[arXiv](https://arxiv.org/abs/2610.25991)] [[code](https://github.com/romanohu/MDMoE-MAPF)]

### Hybrid Approach

**Learning to Resolve Conflicts for Multi-Agent Path Finding with Conflict-Based Search** (ML-guided CBS)\
Taoan Huang, Sven Koenig, Bistra Dilkina \
2021, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/17341)] [[arXiv](https://arxiv.org/abs/2012.06005)] 

**Anytime Multi-Agent Path Finding via Machine Learning-Guided Large Neighborhood Search** (MAPF-ML-LNS) \
Taoan Huang, Jiaoyang Li, Sven Koenig, Bistra Dilkina \
2022, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/21168)] [[code](https://github.com/hta1996/LNS-ML)]

**Quick Multi-Robot Motion Planning by Combining Sampling and Search** (SSSP) \
Keisuke Okumura, Xavier Défago \
2023, [[IJCAI](https://www.ijcai.org/proceedings/2023/29)] [[arXiv](https://arxiv.org/abs/2203.00315)] [[website](https://kei18.github.io/sssp/)] [[video](https://www.youtube.com/watch?v=ZMjrQCKS6Fw&t=75s)] [[code](https://github.com/Kei18/sssp)]

**Neural Neighborhood Search for Multi-Agent Path Finding** (NNS)\
Zhongxia Yan, Cathy Wu \
2024, [[ICLR (OpenReview)](https://openreview.net/forum?id=2NpAw2QJBY)] [[code](https://github.com/mit-wu-lab/mapf_neural_neighborhood_search)]

**Improving Learnt Local MAPF Policies with Heuristic Search**\
Rishi Veerapaneni, Qian Wang, Kevin Ren, Arthur Jakobsson, Jiaoyang Li, Maxim Likhachev \
2024, [[ICAPS](https://ojs.aaai.org/index.php/ICAPS/article/view/31522)] [[arXiv](https://arxiv.org/abs/2403.20300)] [[code](https://github.com/Rishi-V/ML-MAPF-with-Search)]

**Ensembling Prioritized Hybrid Policies for Multi-agent Pathfinding** (EPH) \
Huijie Tang, Federico Berto, Jinkyoo Park \
2024, [[IEEE](https://ieeexplore.ieee.org/document/10801914/)] [[arXiv](https://arxiv.org/abs/2403.07559)] [[website](https://ai4co.github.io/eph-mapf/)] [[code](https://github.com/ai4co/eph-mapf)]

**LNS2+RL: Combining Multi-agent Reinforcement Learning with Large Neighborhood Search in Multi-agent Path Finding** (LNS2+RL)\
Yutong Wang, Tanishq Duhan, Jiaoyang Li, Guillaume Sartoretti \
2025, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/34501)] [[arXiv](https://arxiv.org/abs/2405.17794)] [[code](https://github.com/marmotlab/LNS2-RL)]

**Graph Attention-Guided Search for Dense Multi-Agent Pathfinding** (LaGAT)\
Rishabh Jain, Keisuke Okumura, Michael Amir, Amanda Prorok \
2026, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/40192)] [[arXiv](https://arxiv.org/abs/2510.17382)] [[code](https://github.com/proroklab/lagat)]

**Discrete Diffusion for Complex and Congested Multi-Agent Path Finding with Sparse Social Attention** \
Yuanzhe Wang, Tian Zhi, Zihang Wei, Hongguang Wang, Jiaming Guo, Yang Zhao, Zisheng Liu, Shiyu Quan, Xing Hu, Zidong Du, Yunji Chen \
2026, [[arXiv](https://arxiv.org/abs/2605.13296)]


### Lifelong MAPF

**Lifelong Multi-Agent Path Finding in Large-Scale Warehouses** (RHCR) \
Jiaoyang Li, Andrew Tinka, Scott Kiesel, Joseph W. Durham, T. K. Satish Kumar, Sven Koenig \
2021, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/17344)] [[code](https://github.com/Jiaoyang-Li/RHCR)]

**Traffic Flow Optimisation for Lifelong Multi-Agent Path Finding** (Guided-PIBT)\
Zhe Chen, Daniel Harabor, Jiaoyang Li, Peter J. Stuckey \
2024, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/30054)] [[arXiv](https://arxiv.org/abs/2308.11234)] [[code](https://github.com/nobodyczcz/Guided-PIBT)]

**Guidance Graph Optimization for Lifelong Multi-Agent Path Finding** (GGO)\
Yulun Zhang, He Jiang, Varun Bhatt, Stefanos Nikolaidis, Jiaoyang Li \
2024, [[IJCAI](https://www.ijcai.org/proceedings/2024/35)] [[code](https://github.com/lunjohnzhang/ggo_public)] [[website](https://yulunzhang.net/publication/zhang2024ggo/)]

**Learn to Follow: Decentralized Lifelong Multi-Agent Pathfinding via Planning and Learning**\
Alexey Skrynnik, Anton Andreychuk, Maria Nesterova, Konstantin Yakovlev, Aleksandr Panov \
2024, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/29704)] [[code](https://github.com/AIRI-Institute/learn-to-follow)]

**Planning and Execution in Multi-Agent Path Finding: Models and Algorithms** (PIE)\
Yue Zhang, Zhe Chen, Daniel Harabor, Pierre Le Bodic, Peter J. Stuckey \
2024, [[ICAPS](https://ojs.aaai.org/index.php/ICAPS/article/view/31534)]

**Deploying Ten Thousand Robots: Scalable Imitation Learning for Lifelong Multi-Agent Path Finding** (SILLM) \
He Jiang, Yutong Wang, Rishi Veerapaneni, Tanishq Duhan, Guillaume Sartoretti, Jiaoyang Li \
2025 (ICRA), [[arXiv](https://arxiv.org/abs/2410.21415)] [[website](https://diligentpanda.github.io/SILLM/)] [[code](https://github.com/DiligentPanda/Scalable-Imitation-Learning-for-LMAPF)]

**Enhancing PIBT via Multi-Action Operations** (EPIBT)\
Egor Yukhnevich, Anton Andreychuk \
2026, [[AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/40233)] [[code](https://github.com/Straple/EPIBT)]

**Lifelong LaCAM with Local Guidance for Lifelong MAPF** (LLLG)\
Tomoki Arita, Keisuke Okumura \
2026 (SoCS), [[arXiv](https://arxiv.org/abs/2605.16855)]

### Target Assignment and Path Finding (TAPF)

**Optimal Target Assignment and Path Finding for Teams of Agents** (CBM) \
Hang Ma, Sven Koenig \
2016, [[arXiv](https://arxiv.org/abs/1612.05693)]

**Conflict-Based Search with Optimal Task Assignment** (CBS-TA) \
Wolfgang Hönig, Scott Kiesel, Andrew Tinka, Joseph W. Durham, Nora Ayanian \
2018, [[ACM](https://dl.acm.org/doi/10.5555/3237383.3237495)]

**From Classical to Colored Multi-Agent Path Finding** \
Roman Barták, Marika Ivanová, Jiří Švancara \
2021, [[SoCS](https://ojs.aaai.org/index.php/SOCS/article/view/18566)]

**Solving Simultaneous Target Assignment and Path Planning Efficiently with Time-Independent Execution** (TSWAP) \
Keisuke Okumura, Xavier Défago \
2023, [[Artificial Intelligence](https://www.sciencedirect.com/science/article/pii/S0004370223000929)] [[ICAPS 2022](https://ojs.aaai.org/index.php/ICAPS/article/view/19810)] [[website](https://kei18.github.io/tswap/)]

**Solving Multi-Agent Target Assignment and Path Finding with a Single Constraint Tree** (ITA-CBS) \
Yimin Tang, Zhongqiang Ren, Jiaoyang Li, Katia Sycara \
2023, [[IEEE](https://doi.org/10.1109/MRS60187.2023.10416794)] [[arXiv](https://arxiv.org/abs/2307.00663)] [[code](https://github.com/TachikakaMin/ITA-CBS2)]

**ITA-ECBS: A Bounded-Suboptimal Algorithm for Combined Target-Assignment and Path-Finding Problem** (ITA-ECBS) \
Yimin Tang, Sven Koenig, Jiaoyang Li \
2024, [[SoCS](https://ojs.aaai.org/index.php/SOCS/article/view/31551)] [[code](https://github.com/TachikakaMin/ITA-CBS2)]

**Alternating Target–Path Planning for Scalable Multi-Agent Coordination** \
Yu Kumagai, Keisuke Okumura \
2026, [[arXiv](https://arxiv.org/abs/2605.07744)] [[code](https://github.com/Ukuma012/ir-tapf)]


### Collision Resolution

**Priority Inheritance with Backtracking for Iterative Multi-agent Path Finding** (PIBT) \
Keisuke Okumura, Manao Machida, Xavier Défago, Yasumasa Tamura \
2022, [[Artificial Intelligence](https://www.sciencedirect.com/science/article/pii/S0004370222000923)] [[IJCAI 2019](https://www.ijcai.org/proceedings/2019/76)] [[website](https://kei18.github.io/pibt2/)] [[video](https://www.youtube.com/watch?v=8Yrwd0t0NEw&t=4s)] [[code](https://github.com/Kei18/pibt2)]


## Repositories　&#x1f4c1;
The GitHub star list is available [here](https://github.com/stars/romanohu/lists/mapf)

### Solver Implementations

#### Search
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| M* | [rap-lab-org/public_cppmomapf](https://github.com/rap-lab-org/public_cppmomapf) | C++ implementation based on M* (subdimensional expansion). |
| PBS | [Jiaoyang-Li/PBS](https://github.com/Jiaoyang-Li/PBS) | Reference implementation of PBS for priority-based MAPF search. |

#### CBS Family
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| CBS / ECBS (library) | [whoenig/libMultiRobotPlanning](https://github.com/whoenig/libMultiRobotPlanning) | Widely used C++ planning library including CBS, ECBS, SIPP, and related planners. |
| ICBS | [gloriyo/MAPF-ICBS](https://github.com/gloriyo/MAPF-ICBS) | Educational and experimental implementation of Improved CBS. |
| CBSH2 | [Jiaoyang-Li/CBSH2](https://github.com/Jiaoyang-Li/CBSH2) | CBS variant with improved high-level heuristics. |
| CCBS | [PathPlanning/Continuous-CBS](https://github.com/PathPlanning/Continuous-CBS) | Continuous-time extension of CBS with time-aware collision handling. |
| EECBS | [Jiaoyang-Li/EECBS](https://github.com/Jiaoyang-Li/EECBS) | Bounded-suboptimal CBS using Explicit Estimation Search. |
| CBSH2-RTC | [Jiaoyang-Li/CBSH2-RTC](https://github.com/Jiaoyang-Li/CBSH2-RTC) | CBSH2 extension with pairwise symmetry reasoning. |
| K-CBS | [IMRCLab/Kinodynamic-Conflict-Based-Search](https://github.com/IMRCLab/Kinodynamic-Conflict-Based-Search) | CBS-style solver for kinodynamic multi-robot planning. |

#### LaCAM Family
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| LaCAM | [Kei18/lacam](https://github.com/Kei18/lacam) | Fast search-based MAPF solver focused on runtime efficiency. |
| LaCAM* | [Kei18/lacam2](https://github.com/Kei18/lacam2) | LaCAM extension with stronger eventual optimality properties. |
| LaCAM3 | [Kei18/lacam3](https://github.com/Kei18/lacam3) | Engineering-focused LaCAM* extension for real-time and large-scale scenarios. |
| pylacam | [Kei18/pylacam](https://github.com/Kei18/pylacam) | Minimal Python implementation of LaCAM*. |
| db-LaCAM | [IMRCLab/db-lacam](https://github.com/IMRCLab/db-lacam) | Kinodynamic planning pipeline using discontinuity-bounded search plus lightweight MAPF. |
| distill-lg | [Kei18/distill-lg](https://github.com/Kei18/distill-lg) | A simplified implementation of lg-lacam. |
| LG-LaCAM | [allegorywrite/lg_lacam](https://github.com/allegorywrite/lg_lacam) | LaCAM augmented with local spatiotemporal guidance for congestion mitigation. |

#### LNS Family
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| MAPF-LNS | [Jiaoyang-Li/MAPF-LNS](https://github.com/Jiaoyang-Li/MAPF-LNS) | LNS-based anytime MAPF solver with iterative repair. |
| MAPF-LNS2 | [Jiaoyang-Li/MAPF-LNS2](https://github.com/Jiaoyang-Li/MAPF-LNS2) | Faster repair-focused successor to MAPF-LNS. |
| ADDRESS | [JimyZ13/ADDRESS](https://github.com/JimyZ13/ADDRESS) | MAPF-LNS variant with an adaptive delay-based destroy-and-repair heuristic. |

#### Collision Resolution
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| PIBT | [Kei18/pibt2](https://github.com/Kei18/pibt2) | Official-style PIBT implementation widely used in lifelong MAPF. |
| pypibt | [Kei18/pypibt](https://github.com/Kei18/pypibt) | Minimal Python implementation of PIBT. |
| pibt-tiebreaking | [HirokiNagai-39/pibt-tiebreaking](https://github.com/HirokiNagai-39/pibt-tiebreaking) | pibt with performance improvements through tiebreaking processing |

#### Lifelong MAPF
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| RHCR | [Jiaoyang-Li/RHCR](https://github.com/Jiaoyang-Li/RHCR) | Rolling-horizon method for large-scale lifelong MAPF. |
| Guided-PIBT | [nobodyczcz/Guided-PIBT](https://github.com/nobodyczcz/Guided-PIBT) | Traffic-flow-guided PIBT extension for lifelong MAPF. |
| GGO | [lunjohnzhang/ggo_public](https://github.com/lunjohnzhang/ggo_public) | Optimizes guidance-graph edge weights to improve lifelong MAPF throughput. |
| Learn to Follow | [AIRI-Institute/learn-to-follow](https://github.com/AIRI-Institute/learn-to-follow) | Decentralized lifelong MAPF solver combining planning and learning. |
| EPIBT | [Straple/EPIBT](https://github.com/Straple/EPIBT) | PIBT extension with multi-action operations for online lifelong MAPF. |

#### TAPF
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| ITA-CBS / ITA-ECBS | [TachikakaMin/ITA-CBS2](https://github.com/TachikakaMin/ITA-CBS2) | Implementations of optimal ITA-CBS and bounded-suboptimal ITA-ECBS, with CBS-TA and ECBS-TA baselines. |
| Alternating Target–Path Planning | [Ukuma012/ir-tapf](https://github.com/Ukuma012/ir-tapf) | Iterative-refinement TAPF framework that alternates target reassignment and scalable MAPF solving. |

#### Learning-based
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| PRIMAL | [gsartoretti/PRIMAL](https://github.com/gsartoretti/PRIMAL) | Classic RL+imitation-learning MAPF baseline. |
| PRIMAL2 | [marmotlab/PRIMAL2](https://github.com/marmotlab/PRIMAL2) | Lifelong extension of PRIMAL. |
| SCRIMP | [marmotlab/SCRIMP](https://github.com/marmotlab/SCRIMP) | RL/IL approach emphasizing scalable inter-agent communication. |
| CTRM | [omron-sinicx/ctrm](https://github.com/omron-sinicx/ctrm) | Learns cooperative timed roadmaps for continuous-space MAPF. |
| MAGAT | [proroklab/magat_pathplanning](https://github.com/proroklab/magat_pathplanning) | GNN-based MAPF approach with message-aware coordination. |
| DHC | [ZiyuanMa/DHC](https://github.com/ZiyuanMa/DHC) | Distributed heuristic communication policy trained with deep reinforcement learning. |
| DCC | [ZiyuanMa/DCC](https://github.com/ZiyuanMa/DCC) | Decision-causal selective communication policy with request-reply neighbor selection. |
| HMAGAT | [proroklab/hmagat](https://github.com/proroklab/hmagat) | Hypergraph neural architecture for dense MAPF. |
| MAPF-GPT | [CognitiveAISystems/MAPF-GPT](https://github.com/CognitiveAISystems/MAPF-GPT) | Large-scale imitation-learning-based MAPF solver. |
| MAPF-GPT-DDG | [Cognitive-AI-Systems/MAPF-GPT-DDG](https://github.com/Cognitive-AI-Systems/MAPF-GPT-DDG) | MAPF-GPT variant with active fine-tuning. |



#### Hybrid
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| SSSP | [Kei18/sssp](https://github.com/Kei18/sssp) | Hybrid motion planner that combines search and sampling. |
| Neural Neighborhood Search | [mit-wu-lab/mapf_neural_neighborhood_search](https://github.com/mit-wu-lab/mapf_neural_neighborhood_search) | Learning-guided neighborhood selection for MAPF solution refinement. |
| LNS2+RL | [marmotlab/LNS2-RL](https://github.com/marmotlab/LNS2-RL) | Hybrid approach combining LNS2 with learned policies. |
| Improving ML MAPF Policies with Heuristic Search | [Rishi-V/ML-MAPF-with-Search](https://github.com/Rishi-V/ML-MAPF-with-Search) | Focuses on improving the performance of learned single-stage policies in MAPF using heuristic search techniques |
| LaGAT | [proroklab/lagat](https://github.com/proroklab/lagat) | Combining neural policy heuristic methods with the enhanced MAGAT+ model |
| distill-lagat | [proroklab/distill-lagat](https://github.com/proroklab/distill-lagat/tree/main) | simplified version of LaGAT |


#### Others
| Solver / Repository | Implementation | Description |
| --- | --- | --- |
| Python PathPlanning algorithms | [zhm-real/PathPlanning](https://github.com/zhm-real/PathPlanning) | Python collection of PathPlanning methods. |
| Python MAPF algorithms | [atb033/multi_agent_path_planning](https://github.com/atb033/multi_agent_path_planning) | Python collection of multiple MAPF methods. |
| Java MAPF algorithms | [J-morag/MAPF](https://github.com/J-morag/MAPF) | Java collection of multiple MAPF methods. |
| Rust LaCAM | [Ukuma012/lacam0-rs](https://github.com/Ukuma012/lacam0-rs)| Rust implementation of LaCAM |


### Benchmarks & Visualization Tools & Testbed
| Tool / Repository | Link | Description |
| --- | --- | --- |
| pogema | [Cognitive-AI-Systems/pogema](https://github.com/Cognitive-AI-Systems/pogema) | Grid-world environment and simulator widely used for MAPF learning and evaluation. |
| pogema-benchmark | [Cognitive-AI-Systems/pogema-benchmark](https://github.com/Cognitive-AI-Systems/pogema-benchmark) | Benchmark harness and evaluation setup for running standardized MAPF experiments. |
| pogema-toolbox | [Cognitive-AI-Systems/pogema-toolbox](https://github.com/Cognitive-AI-Systems/pogema-toolbox) | Utilities and helper tools for generating maps, scenarios, and experiment workflows around Pogema. |
| mapf-visualizer (Keisuke Okumura) | [kei18/mapf-visualizer](https://github.com/kei18/mapf-visualizer) | Lightweight visualizer for MAPF instance playback and solver result inspection. |
| SMART Simulator (organization) | [smart-mapf](https://github.com/smart-mapf) | Organization hosting simulator and ecosystem projects for realistic lifelong MAPF studies. |
| SMART Simulator Demo | [smart-mapf demo](https://smart-mapf.github.io/demo/) | Browser demo for quickly testing and viewing SMART simulator behavior. |
| LSMART | [smart-mapf/lifelong-smart](https://github.com/smart-mapf/lifelong-smart) | Lifelong Scalable Multi-Agent Realistic Testbed for long-horizon MAPF research. |
| MAFIS | [stasis-industries/mafis](https://github.com/stasis-industries/mafis) | a system for measuring what happens when things go wrong |

### Review Repos

| Repository | Link | Description |
| ---------- | ---- | ----------- |
| mapf-ml-review (Jean-Marc Alkazzi) | [mapf-ml-review](https://github.com/jeanmarcalkazzi/mapf-ml-review) • [website](https://jeremarc.com/projects/ml-review/) | A continuously updated living survey tracking Machine Learning approaches to solving the MAPF Problem by the author of [A Comprehensive Review on Leveraging Machine Learning for Multi-Agent Path Finding](https://ieeexplore.ieee.org/abstract/document/10506521/) |

## Websites　&#x1f5a5;
- [mapf.info](https://mapf.info/)
- [Pathfinding Benchmarks](https://movingai.com/benchmarks/index.html)
- [Project "Multi-Agent Path Planning (MAPF)"](https://idm-lab.org/project-p.html)
- [A Project on Multi-Agent Path Finding](https://modelai.gettysburg.edu/2020/mapf/)
- [Foundations of Multi-Agent Path Finding](https://jiaoyangli.me/research/mapf/)
- [Introduction to Multi-Agent Path Planning](https://kei18.github.io/note/posts/mapf-tutorial/) (ja : マルチエージェント経路計画の紹介)


## Videos　&#x1f3a5;
- [Lecture 9: Multi-Robot Path Planning(2021)](https://www.youtube.com/watch?v=VJkFHIUHHXw)
- [AAMAS-22 Tutorial on Recent Advances in Multi-Agent Path Finding(2022)](https://www.youtube.com/watch?v=H3wRCZf_Mrs)
- [ICRA25: Multi-Agent Path Finding Using Conflict-Based Search and Structural-Semantic Topometric Maps(2025)](https://www.youtube.com/watch?v=j3UU694Ils0)
- [How to Coordinate Thousands of Robots Efficiently and Robustly(2025)](https://www.youtube.com/watch?v=c1_q8Eo34rU)
- [Upgrading Multi-Agent Pathfinding for the Real World(2026)](https://www.youtube.com/watch?v=XeZTyUS8ZF0)
- [Autonomy Talks - Keisuke Okumura : From Scalable MAPF to High-Performance Multi-Robot Coordination(2026)](https://www.youtube.com/watch?v=xI84VltsVRw) (ja : Autonomy Talks - 奥村 圭介: スケーラブルなMAPFから高性能なマルチロボット協調まで) 
- [IROS-26 Tutorial on Scalable Multi-Robot Planning: From MAPF Algorithms to Real Robotic Systems(2026)](https://www.youtube.com/watch?v=EkfmFfDh9N0)

---

> References
> - [awesome-mapf](https://github.com/joonyeol-sim/awesome-mapf?tab=readme-ov-file) ```Reference list used for literature search```
> - [pogema](https://github.com/Cognitive-AI-Systems/pogema) ```Used for creating demos of assets```
> - [mapf-ml-review bibliography-macro.bib](https://github.com/jeanmarcalkazzi/mapf-ml-review/blob/master/bibliography-macro.bib) ```Venue macro conventions adapted for the BibTeX bibliography```
