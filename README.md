# Zhicheng Shen

I study how connected vehicles and UAVs can share limited wireless and computing resources. My work spans V2X and mobile edge computing, multi-agent reinforcement learning, and sensing systems for historic buildings.

[Education](#education) · [Research](#research-experience) · [Publications](#publications) · [Honors](#honors) · [Skills](#technical-skills)

## Education

**University of Sussex** · BEng in Robotics and Electrical Engineering · **Ranked first in my major.**

Sussex Artificial Intelligence Institute (Hangzhou)

## Research experience

### UAV-assisted edge computing for connected vehicles

**Research assistant · University of Sussex · June–August 2026**  
Supervised by [Prof. Zhengguo Sheng](https://profiles.sussex.ac.uk/p355346-zhengguo-sheng/about).

A vehicle approaching an urban blind spot needs additional observations in time to act on them. I studied where to position UAVs for a better view, and how to schedule communications and inference when network capacity and onboard computing are limited.

- I modeled dynamic traffic risk from vehicle density, speed, and time-to-collision indicators, and connected it to 3D UAV movement, sensing coverage, air-to-ground links, and onboard and edge computing.
- I formulated a constrained risk-minimization problem and designed a hierarchical multi-agent PPO framework for UAV movement, task association, resource allocation, and edge offloading.
- I led the literature review, mathematical derivation, system modeling, and manuscript preparation. A first-author manuscript is in preparation. Simulation development and performance evaluation are the next stage.

### Jianzhu Shizhe (鉴筑史者) · AI-assisted historic-building inspection

**Team lead · National Undergraduate Training Program for Innovation and Entrepreneurship · May 2024–December 2025**

I led an eight-member team that combined UAV imagery and thermal surveys with close-range infrared and ultrasonic inspection. I coordinated data collection, remote processing, and archiving, contributed to the UAV communication and interference-mitigation design, and developed and deployed **AAdLLM**, a DeepSeek-R1-based model for interpreting defects and generating inspection records.

<p><a href="https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/challenge-cup-inspection-workflow.jpg"><img src="assets/challenge-cup-inspection-workflow.jpg" width="760" alt="National finals defense slide showing multisensor data acquisition, analysis, 3D inspection, and AAdLLM report generation"></a></p>

*System workflow from slide 6 of our national finals defense.*

The platform stores inspection findings against 3D models of each site. In the two case studies below, the team collected visual, thermal, and other close-range observations, analyzed them in the cloud platform, and generated reports with AAdLLM.

<p><a href="https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/challenge-cup-platform-case-studies.jpg"><img src="assets/challenge-cup-platform-case-studies.jpg" width="740" alt="The project platform displaying site reconstructions and inspection records for Ziyun Temple and Wangdian Granary"></a></p>

*Inspection platform views for Ziyun Temple (left) and Wangdian Granary (right), from slides 10 and 11. [3D reconstruction detail from slide 8](https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/challenge-cup-3d-reconstruction.jpg).*

| Reported acquisition reliability | Multimodal processing confidence | Reported archiving accuracy |
| ---: | ---: | ---: |
| 94% | 0.93 | 94% |

The project received the **National First Prize** in the main track of the 19th Challenge Cup, the university’s first win at this level for a science and engineering project in the main competition. [University award announcement](https://youth.zjgsu.edu.cn/2025/1112/c4175a207796/page.htm)

**Shan Jixiang**, former director of the Palace Museum, provided a written recommendation for the project.

<p><a href="https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/challenge-cup-shan-jixiang-endorsement.jpg"><img src="assets/challenge-cup-shan-jixiang-endorsement.jpg" width="760" alt="Shan Jixiang and his written recommendation for Jianzhu Shizhe on the national finals defense slide"></a></p>

*Project endorsement shown on slide 22 of our Challenge Cup national finals defense.*

[AAdLLM project overview](https://github.com/Zhicheng-Alexcris/AAdLLM/blob/main/README.md)

## Publications

### Integrated UAV-enabled disaster recovery

Bo Ma, Yujie Feng, Yuxuan Huang, **Zhicheng Shen**, Heng Kuang, and Chuanhuang Li. *Ad Hoc Networks*, vol. 187, article 104181, 2026. [DBLP record](https://dblp.org/rec/journals/adhoc/MaFHSKL26.html) · DOI `10.1016/j.adhoc.2026.104181`

The study jointly optimizes power, bandwidth, and trajectories for communication and charging UAVs in a post-disaster setting. I contributed MATLAB simulation work to this collaboration.

<p>
<a href="https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/adhoc-networks-fig3-trajectories.png"><img src="assets/adhoc-networks-fig3-trajectories.png" alt="Published plots of communication and charging UAV trajectories for 240-second and 360-second missions" width="760"></a>
</p>

*Published Fig. 3 from Ma et al. The original 240 s and 360 s trajectory panels are shown side by side.*

### Cross-layer security for UAV networks

**Zhicheng Shen** and Chenfei Jiao. *IEEE EIECT*, pp. 542–547, 2025. DOI `10.1109/EIECT68017.2025.11332160`

In this first-author survey, I examined how learning-based control, reconfigurable surfaces, cooperative jamming, and federated language-model defenses address different security problems. The paper compares the assumptions and deployment costs behind these approaches.

<p>
<a href="https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/eiect-fig1-network-system.png"><img src="assets/eiect-fig1-network-system.png" alt="Original system illustration from the IEEE survey on cross-layer UAV network security" width="560"></a>
</p>

*Published Fig. 1. System illustration from Shen and Jiao, IEEE EIECT 2025.*

## Software and engineering

- **UAV communication security.** Public PyTorch DDPG actor–critic code, a CPU example, and recorded simulation plots. [Code and results](https://github.com/Zhicheng-Alexcris/UAV-Communication-Security)
- **Communication-aware UAV path planning.** A reproducible Python comparison of distance-only and communication-aware A*. The communication-aware route eliminated 86.7 m of weak-signal travel in the default scenario with a 6.8% increase in path length. [Implementation](https://github.com/Zhicheng-Alexcris/Simulation-of-Communication-Aware-UAV-Path-Planning-Based-on-2D-Grid-Maps) · [Route comparison](https://github.com/Zhicheng-Alexcris/Zhicheng-Alexcris/blob/main/assets/uav-path-comparison.png)
- **AI visual algorithm internship, Hangzhou Manniu Network Technology.** I prepared evaluation samples and tested person detection and face recognition for intelligent cameras.

## Honors

- **Chinese National Scholarship**, awarded twice. I am the only student in my college to have received it twice to date.
- **National First Prize**, 19th Challenge Cup, main track (2025). Team lead for Jianzhu Shizhe.
- **Zhejiang Provincial Gold Award**, China International College Students’ Innovation Competition (2025).
- **Zhejiang Provincial Government Scholarship** (2024).

## Intellectual property

I have **11 registered software copyrights**, all independently authored. My software includes tools for ultrasonic wall-defect signal analysis and heritage inspection.

| Patent or application | Status |
| --- | --- |
| AI-based UAV for wall-defect detection | Granted utility model. Second inventor. |
| Joint time–frequency analysis of ultrasound under uncoupled conditions | Invention application under substantive examination |
| Historical-building archive data processing with association queries and clustering | Invention application under substantive examination |
| AI-based system for building structural health assessment | Invention application accepted for filing |

## Technical skills

| Area | Tools and methods |
| --- | --- |
| **Programming** | <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/python/python-original.svg" width="18" alt=""> Python &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/matlab/matlab-original.svg" width="18" alt=""> MATLAB &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/c/c-original.svg" width="18" alt=""> C &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/cplusplus/cplusplus-original.svg" width="18" alt=""> C++ |
| **Machine learning** | <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/pytorch/pytorch-original.svg" width="18" alt=""> PyTorch &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/numpy/numpy-original.svg" width="18" alt=""> NumPy &nbsp; DDPG, MAPPO, and domain-specific LLM deployment |
| **Traffic and network simulation** | <img src="https://raw.githubusercontent.com/eclipse-sumo/sumo/main/docs/web/docs/images/sumo-logo.svg" width="24" alt=""> SUMO &nbsp; V2X, air-to-ground link and SINR modeling, and mobile edge offloading |
| **Optimization and scientific writing** | Convex optimization, wireless resource allocation, and <img src="https://raw.githubusercontent.com/devicons/devicon/32fe1d3b3f36ad11f90ab94f7db59738139c2bf6/icons/latex/latex-original.svg" width="20" alt=""> LaTeX |

<sub>Tool icons from <a href="https://devicon.dev/">Devicon</a> and <a href="https://eclipse.dev/sumo/">Eclipse SUMO</a>.</sub>
