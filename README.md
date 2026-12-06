# Zhicheng Shen

I am a dual-degree BEng student in **Electronic Information Engineering** at Zhejiang Gongshang University and **Robotics and Electrical Engineering** at the University of Sussex.

My research asks where a mobile system should sense, transmit, and compute when spectrum, energy, and processing capacity are limited. I work on UAV-assisted networks, the Internet of Vehicles, and edge computing, using mathematical optimization and reinforcement learning.

[ORCID](https://orcid.org/0009-0002-5329-4201) · [Publications](#publications) · [Software and engineering](#software-and-engineering)

## Research

### UAV-assisted edge computing for connected vehicles

**Research assistant with [Prof. Zhengguo Sheng](https://profiles.sussex.ac.uk/p355346-zhengguo-sheng/about), University of Sussex · June–August 2026**

Buildings can obscure a driver's view of cross traffic. A UAV can provide another sensing viewpoint, provided the system can process and deliver the observations in time. I studied how traffic risk could guide UAV placement and the allocation of communication and computing resources around these blind spots.

I built a dynamic risk model using vehicle density, mean speed, and time-to-collision indicators. I then modeled 3D UAV movement, sensing coverage, air-to-ground links, and the trade-offs between running inference on an onboard neural processing unit and offloading it to a mobile edge server. I formulated the resulting constrained optimization problem and designed a hierarchical multi-agent PPO framework for UAV movement, task association, and resource allocation.

I led the system modeling, mathematical formulation, algorithm design, and manuscript preparation for this project. A first-author manuscript is in preparation, and simulation development and evaluation are the next stage.

## Publications

### Integrated UAV-enabled disaster recovery

Bo Ma, Yujie Feng, Yuxuan Huang, **Zhicheng Shen**, Heng Kuang, and Chuanhuang Li. *Ad Hoc Networks*, vol. 187, article 104181, 2026. [Publisher record](https://doi.org/10.1016/j.adhoc.2026.104181)

The study jointly optimizes power, bandwidth, and trajectories for communication and charging UAVs in a post-disaster setting. I contributed MATLAB simulation work to this collaboration.

<p>
<a href="assets/adhoc-networks-fig3-trajectories.png"><img src="assets/adhoc-networks-fig3-trajectories.png" alt="Published plots of communication and charging UAV trajectories for 240-second and 360-second missions" width="760"></a>
</p>

*Published Fig. 3 from Ma et al. The original 240 s and 360 s trajectory panels are shown side by side.*

### Cross-layer security for UAV networks

**Zhicheng Shen** and Chenfei Jiao. *IEEE EIECT*, pp. 542–547, 2025. [IEEE Xplore](https://doi.org/10.1109/EIECT68017.2025.11332160)

In this first-author survey, I examined how learning-based control, reconfigurable surfaces, cooperative jamming, and federated language-model defenses address different security problems. The paper compares the assumptions and deployment costs behind these approaches.

<p>
<a href="assets/eiect-fig1-network-system.png"><img src="assets/eiect-fig1-network-system.png" alt="Original system illustration from the IEEE survey on cross-layer UAV network security" width="560"></a>
</p>

*Published Fig. 1. System illustration from Shen and Jiao, IEEE EIECT 2025.*

## Challenge Cup · Historic-building inspection

**Team lead · National First Prize, main competition, 19th Challenge Cup (2025).** [University award announcement](https://youth.zjgsu.edu.cn/2025/1112/c4175a207796/page.htm)

Our project, **Jianzhu Shizhe (鉴筑史者)**, combines UAV-based surveys and ground inspection with a cloud platform for analyzing damage and maintaining inspection records. The team used visual and thermal observations to guide follow-up measurements, including ultrasound, at historic sites.

I led the student team, coordinated data collection, remote processing, and archiving, and developed and deployed a domain-specific model based on DeepSeek-R1 to analyze defects and assist with inspection reports. I also contributed to the UAV communication and interference-mitigation work. [System repository](https://github.com/Zhicheng-Alexcris/JianZhuShiZhe2024) · [AAdLLM](https://github.com/Zhicheng-Alexcris/AAdLLM)

<p>
<a href="assets/challenge-cup-jiaxing-field-inspection.jpg"><img src="assets/challenge-cup-jiaxing-field-inspection.jpg" alt="A team member using ultrasonic instruments on a historic brick wall in Jiaxing" width="560"></a>
</p>

*Field inspection in Jiaxing, Zhejiang. Photograph from Fig. 7 of our Challenge Cup national finals project report.*

## Software and engineering

- **UAV communication security.** A PyTorch DDPG actor–critic excerpt, a runnable CPU example, and recorded simulation plots. [Code and results](https://github.com/Zhicheng-Alexcris/UAV-Communication-Security)
- **Communication-aware UAV path planning.** A Python comparison of distance-only and communication-aware A*. The default simulated route eliminated 86.7 m of weak-signal travel with a 6.8% increase in path length. [Implementation](https://github.com/Zhicheng-Alexcris/Simulation-of-Communication-Aware-UAV-Path-Planning-Based-on-2D-Grid-Maps) · [Route comparison](assets/uav-path-comparison.png)
- **Computer vision internship.** At Hangzhou Manniu Network Technology, I prepared test samples and evaluated person detection and face recognition for intelligent cameras.

**Selected academic honors.** Chinese National Scholarship, awarded twice, and the Zhejiang Provincial Government Scholarship.
