Put links to papers here:
* [Exploring the Horizon: A Comprehensive Survey of Rowhammer](https://arxiv.org/pdf/2310.06950) - a very useful survey paper describing other papers in a year-to-year organization.
* [BLACKSMITH: Scalable Row Hammering in the Frequency Domain](https://comsec.ethz.ch/wp-content/files/blacksmith_sp22.pdf)
* [TWiCe: Preventing Row-hammering by Exploiting Time Window Counters](https://bpb-us-w2.wpmucdn.com/sites.coecis.cornell.edu/dist/7/89/files/2019/06/isca19-334.pdf)
* [RowHammer: A Retrospective](https://people.inf.ethz.ch/omutlu/pub/RowHammer-Retrospective_ieee_tcad19-official.pdf)
* [Fundamentally Understanding and Solving RowHammer](https://arxiv.org/pdf/2211.07613.pdf)
* [CSI:Rowhammer – Cryptographic Security and Integrity against Rowhammer](https://gruss.cc/files/csirowhammer.pdf)
* [Hydra: Enabling Low-Overhead Mitigation of Row-Hammer at Ultra-Low Thresholds via Hybrid Tracking](https://memlab.ece.gatech.edu/papers/ISCA_2022_1.pdf)
* [Revisiting RowHammer: An Experimental Analysis of Modern DRAM Devices and Mitigation Techniques](https://loisorosa.github.io/files/pdf/revisiting_rowhammer.pdf)
* [Flipping Bits in Memory Without Accessing Them: An Experimental Study of DRAM Disturbance Errors](https://research.ece.cmu.edu/safari/pubs/kim-isca14.pdf)
* [Study of proton radiation effect to row hammer fault in DDR4 SDRAMs](https://www.sciencedirect.com/science/article/pii/S0026271417305474?via%3Dihub)
* [Study of TID effects on one row hammering using gamma in DDR4 SDRAMs](https://ieeexplore.ieee.org/document/8353690/authors#authors)
* [Exploitations of Multiple Rows Hammering and Retention Time Interactions in DRAM Using X-Ray Radiation](https://ieeexplore.ieee.org/abstract/document/9558843)
* [Estimation of the Trap Energy Characteristics of Row Hammer-Affected Cells in Gamma-Irradiated DDR4 DRAM](https://ieeexplore.ieee.org/abstract/document/9706223)
* [RowPress: Amplifying Read Disturbance in Modern DRAM Chips](https://dl.acm.org/doi/pdf/10.1145/3579371.3589063)
* [Effects of Thermal Neutron Irradiation on a Self-Refresh DRAM](https://ieeexplore.ieee.org/document/9080918)
* [Neutron-induced effects on a self-refresh DRAM](https://www.sciencedirect.com/science/article/pii/S0026271421003723#bb0090)
* [High-Energy Versus Thermal Neutron Contribution to Processor and Memory Error Rates](https://ieeexplore.ieee.org/abstract/document/8975983)
* [Retention-Aware DRAM Auto-Refresh Scheme for Energy and Performance Efficiency](https://www.mdpi.com/2072-666X/10/9/590)
* [RAIDR: Retention-Aware Intelligent DRAM Refresh](https://users.ece.cmu.edu/~omutlu/pub/raidr-dram-refresh_isca12.pdf)
* [A Case for Refresh Pausing in DRAM Memory Systems](https://memlab.ece.gatech.edu/papers/HPCA_2013_1.pdf)
* [Reducing DRAM refresh power consumption by runtime profiling of retention time and dual-row activation](https://www.sciencedirect.com/science/article/pii/S0141933119302686)
* [Content Aware Refresh: Exploiting the Asymmetry of DRAM Retention Errors to Reduce the Refresh Frequency of Less Vulnerable Data](https://users.cs.utah.edu/~bojnordi/data/tc18car.pdf)
* [Neutron Radiation Testing of a TMR VexRiscv Soft Processor on SRAM-Based FPGAs](https://ieeexplore.ieee.org/abstract/document/9386126)
* [DRAM Refresh Mechanisms, Penalties, and Trade-Offs](https://ieeexplore.ieee.org/document/7070756)
* [RAMBleed: Reading Bits in Memory Without Accessing Them](https://rambleed.com/docs/20190603-rambleed-web.pdf)
* [Throwhammer: Rowhammer Attacks over the Network and Defenses](https://download.vusec.net/papers/throwhammer_atc18.pdf)
* [TeleHammer: A Formal Model of Implicit Rowhammer](https://arxiv.org/pdf/1912.03076.pdf)
* [PROTRR: Principled yet Optimal In-DRAM Target Row Refresh](https://comsec.ethz.ch/wp-content/files/protrr_sp22.pdf)
* [TRRScope: Understanding Target Row Refresh Mechanism for Modern DDR Protection](https://par.nsf.gov/servlets/purl/10351034)
* [Experiments and root cause analysis for active-precharge hammering fault in DDR3 SDRAM under 3 × nm technology](https://www.sciencedirect.com/science/article/pii/S0026271415302742)
* [ZENHAMMER: Rowhammer Attacks on AMD Zen-based Platforms](https://comsec.ethz.ch/wp-content/files/zenhammer_sec24.pdf)
* [Google Zero Blog: Exploiting the DRAM rowhammer bug to gain kernel priveledges](https://googleprojectzero.blogspot.com/2015/03/exploiting-dram-rowhammer-bug-to-gain.html)
* [Rowhammer Attacks in Dynamic Random-Access Memory and Defense Methods](https://www.mdpi.com/1424-8220/24/2/592)

Steve Guertin (from JPL) papers:
* [Here is Steve’s paper on bleeddown patterns and stuck bits](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=4638613)
* [Here is Steve’s paper on DRAM](https://dataverse.jpl.nasa.gov/file.xhtml?fileId=54077&version=1.0)
* [StuckBitMethodology_Summary_V4.pdf](https://github.com/byuccl/ddr_rowhammer/files/12233176/StuckBitMethodology_Summary_V4.pdf)
* [ImpactOfRefreshOnTIDResponseOfSDRAMs_V3 - Copy.docx](https://github.com/byuccl/ddr_rowhammer/files/12233182/ImpactOfRefreshOnTIDResponseOfSDRAMs_V3.-.Copy.docx)


DDR3 HI sat XS is ~1e-13 cm2/bit which puts neutron XS ~1E-20 cm2/bit.


[High-Performance DRAM System Design Constraints and Considerations - MS Thesis](https://api.drum.lib.umd.edu/server/api/core/bitstreams/5ec3f878-7a0d-4df8-a98f-1600b5c35e2b/content)


### Talks
* [The Story of Rowhammer - Secure Hardware, Architectures, and Operating Systems Keynote - Onur Mutlu](https://www.youtube.com/watch?v=sgd7PHQQ1AI)

* [Exploiting the DRAm Rowhammer Bug to gain Kernel Privileges – Mark Seaborn & Halvar Flake (Project Zero) - 2015](https://www.youtube.com/watch?v=0U7511Fb4to)