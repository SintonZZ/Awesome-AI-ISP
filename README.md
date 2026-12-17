# Awesome-AI-ISP
A list of awesome AI-ISP works. 
## 📜 Content
- [ISP render](#isp-render)
- [Dataset](#dataset)
- [Image denoise](#image-denoise)
- [Video denoise](#video-denoise)
- [HDR](#hdr)
- [TMO](#tmo)
- [AWB](#awb)
- [Demosaicing](#demosaicing)
- [Purple Fringing Removal](#purple-fringing-removal)
- [Image retouching](#image-retouching)
- [Low-Light enhancement](#low-light-enhancement)
- [Super-Resolution](#super-resolution)
- [Resources](#resources)

## ISP render
- Learning to See in the Dark. [[CVPR 2018]](https://openaccess.thecvf.com/content_cvpr_2018/papers/Chen_Learning_to_See_CVPR_2018_paper.pdf) [[code]](https://github.com/cchen156/Learning-to-See-in-the-Dark)
- Dnf: Decouple and feedback network for seeing in the dark. [[CVPR 2023]](https://openaccess.thecvf.com/content/CVPR2023/papers/Jin_DNF_Decouple_and_Feedback_Network_for_Seeing_in_the_Dark_CVPR_2023_paper.pdf) [[code]](https://github.com/Srameo/DNF)
- Learning to See in the Extremely Dark. [[ICCV 2025]](https://arxiv.org/pdf/2506.21132) [[code]](https://github.com/JianghaiSCU/SIED)
- Modular Neural Image Signal Processing. [[SIGGRAPH ASIA 2026]](https://arxiv.org/pdf/2512.08564)
- Learned Lightweight Smartphone ISP with Unpaired Data. [[CVPRW 2025]](https://arxiv.org/pdf/2505.10420) [[code]](https://github.com/AndreiiArhire/Learned-Lightweight-Smartphone-ISP-with-Unpaired-Data)
- MOD-ISP: A Modular, Open, and Differentiable Image Signal Processor. [[project]](https://modisp.github.io/)
## Dataset
- CycleISP: Real Image Restoration via Improved Data Synthesis. [[CVPR2020 Oral]](https://arxiv.org/abs/2003.07761) [[code]](https://github.com/swz30/CycleISP)
- Day-to-Night Image Synthesis for Training Nighttime Neural ISPs. [[CVPR 2022]](https://openaccess.thecvf.com/content/CVPR2022/papers/Punnappurath_Day-to-Night_Image_Synthesis_for_Training_Nighttime_Neural_ISPs_CVPR_2022_paper.pdf) [[code]](https://github.com/SamsungLabs/day-to-night)
- RawGen: Learning Camera Raw Image Generation.[[ECCV 2026]](https://arxiv.org/abs/2604.00093) [[project]](https://dy112.github.io/rawgen-page/)
## Image denoise
- Architecture
  - (**PMRID**) Practical Deep Raw Image Denoising on Mobile Devices. [[ECCV 2020]](https://link.springer.com/chapter/10.1007/978-3-030-58539-6_1) [[code]](https://github.com/MegEngine/PMRID)
  - (**NBNet**) NBNet: Noise Basis Learning for Image Denoising with Subspace Projection. [[CVPR 2021]](https://openaccess.thecvf.com/content/CVPR2021/papers/Cheng_NBNet_Noise_Basis_Learning_for_Image_Denoising_With_Subspace_Projection_CVPR_2021_paper.pdf) [[code]](https://github.com/MegEngine/NBNet)
  - (**NAFNet**) Simple Baselines for Image Restoration. [[ECCV 2022]](https://arxiv.org/pdf/2204.04676.pdf) [[code]](https://github.com/megvii-research/NAFNet)
  - (**CGNet**) CascadedGaze: Efficiency in Global Context Extraction for Image Restoration. [[TMLR 2024]](https://arxiv.org/abs/2401.15235) [[code]](https://github.com/Ascend-Research/CascadedGaze)
  - (**SplitterNet**) Real-World Mobile Image Denoising Dataset with Efficient Baselines. [[CVPR 2024]](https://openaccess.thecvf.com/content/CVPR2024/papers/Flepp_Real-World_Mobile_Image_Denoising_Dataset_with_Efficient_Baselines_CVPR_2024_paper.pdf) [[code]](https://github.com/rflepp/SplitterNet-Efficient-Mobile-Denoising-Models-CVPR2024)
  - **TinyLUT**: Tiny Look-Up Table for Efficient Image Restoration at the Edge. [[NeurIPS 2024]](http://proceedings.neurips.cc/paper_files/paper/2024/file/9b01c4a7d3fc49875dad3c13848bcd9e-Paper-Conference.pdf) [[code]](https://github.com/Jonas-KD/TinyLUT)
  - Real Image Denoising with Knowledge Distillation for **High-Performance Mobile NPUs**. [[paper]](https://arxiv.org/html/2605.03680v1) [[code]](https://github.com/ABrain-One/NN-Dataset)
  - Efficient **Real-Time** Raw-to-Raw Denoising for Extreme Low-Light Ultra HD Video on Mobile Devices. [[CVPR 2026]](https://openaccess.thecvf.com/content/CVPR2026/papers/Pochimireddy_Efficient_Real-Time_Raw-to-Raw_Denoising_for_Extreme_Low-Light_Ultra_HD_Video_CVPR_2026_paper.pdf)
- Noise Modeling
  - (**ELD**) Physics-based Noise Modeling for Extreme Low-light Photography. [[TPAMI 2021]](https://arxiv.org/pdf/2108.02158.pdf) [[code]](https://github.com/Vandermode/ELD)
  - (**SFRN**) Rethinking Noise Synthesis and Modeling in Raw Denoising. [[ICCV 2021]](https://openaccess.thecvf.com/content/ICCV2021/papers/Zhang_Rethinking_Noise_Synthesis_and_Modeling_in_Raw_Denoising_ICCV_2021_paper.pdf)  [[code]](https://github.com/zhangyi-3/Noise-Synthesis)
  - (**PNGAN**) Learning to Generate Realistic Noisy Images via Pixel-level Noise-aware Adversarial Training. [[NeurIPS 2021]](https://arxiv.org/abs/2204.02844)  [[code]](https://github.com/caiyuanhao1998/PNGAN)
  - (**PMN**) Learnability Enhancement for Low-Light Raw Image Denoising: A Data Perspective. [[TPAMI 2023]](https://ieeexplore.ieee.org/document/10207751) [[code]](https://github.com/megvii-research/PMN/tree/TPAMI) [[ZhiHu]](https://zhuanlan.zhihu.com/p/651674070) 
  - (**LLD**) Physics-Guided ISO-Dependent Sensor Noise Modeling for Extreme Low-Light Photography. [[CVPR 2023]](https://openaccess.thecvf.com/content/CVPR2023/papers/Cao_Physics-Guided_ISO-Dependent_Sensor_Noise_Modeling_for_Extreme_Low-Light_Photography_CVPR_2023_paper.pdf)
  - (**LED**) Lighting Every Darkness in Two Pairs: A Calibration-Free Pipeline for RAW Denoising. [[ICCV 2023]](https://arxiv.org/abs/2308.03448) [[ZhiHu]](https://zhuanlan.zhihu.com/p/648242095) [[code]](https://github.com/Srameo/LED)
  - (**LRD**) Towards General Low-Light Raw Noise Synthesis and Modeling. [[ICCV 2023]](https://openaccess.thecvf.com/content/ICCV2023/papers/Zhang_Towards_General_Low-Light_Raw_Noise_Synthesis_and_Modeling_ICCV_2023_paper.pdf) [[code]](https://github.com/fengzhang427/LRD)
  - (**S2R**) From Synthetic to Real: A Calibration-free Pipeline for Few-shot Raw Image. [[CVPR 2024]](https://openaccess.thecvf.com/content/CVPR2024W/MIPI/papers/Li_From_Synthetic_to_Real_A_Calibration-free_Pipeline_for_Few-shot_Raw_CVPRW_2024_paper.pdf)
  - Noise Modeling in One Hour: Minimizing Preparation Efforts for Self-supervised Low-Light RAW Image Denoising. [[CVPR 2025]](https://arxiv.org/pdf/2505.00045) [[code]](https://github.com/SonyResearch/raw_image_denoising)
  - (**PNNP**) Learning Physics-Informed Noise Models from Dark Frames for Low-Light Raw Image Denoising. [[TPAMI 2026]](https://arxiv.org/abs/2310.09126) [[code]](https://github.com/fenghansen/PNNP/tree/main)
  - **2-Shots in the Dark**: Low-Light Denoising with Minimal Data Acquisition. [[CVPR 2026]](https://arxiv.org/pdf/2512.03245) [[code]](https://github.com/IVRL/2-Shots-in-the-Dark)
  - YOND: Practical Blind Raw Image Denoising Free From Camera-Specific Data Dependency. [[TPAMI 2026]](https://arxiv.org/html/2506.03645v2) [[code]](https://github.com/fenghansen/YOND_public)
- Dateset-related
  - Unprocessing Images for Learned Raw Denoising. [[CVPR 2019]](https://openaccess.thecvf.com/content_CVPR_2019/papers/Brooks_Unprocessing_Images_for_Learned_Raw_Denoising_CVPR_2019_paper.pdf) [[code]](https://github.com/timothybrooks/unprocessing)
  - Learning Raw Image Denoising with Bayer Pattern Unification and Bayer Preserving Augmentation. [[CVPR 2019]](https://openaccess.thecvf.com/content_CVPRW_2019/papers/NTIRE/Liu_Learning_Raw_Image_Denoising_With_Bayer_Pattern_Unification_and_Bayer_CVPRW_2019_paper.pdf) [[code]](https://github.com/Jiaming-Liu/BayerUnifyAug)
  - Improving Image Restoration by Revisiting Global Information Aggregation. [[ECCV 2022]](https://link.springer.com/chapter/10.1007/978-3-031-20071-7_4) [[code]](https://github.com/megvii-research/TLC)
  - Learning to See in the Extremely Dark. [[ICCV 2025]](https://arxiv.org/pdf/2506.21132) [[code]](https://github.com/JianghaiSCU/SIED)
  
## Video denoise
- **EDVR**: Video Restoration with Enhanced Deformable Convolutional Networks. [[CVPR 2019]](https://openaccess.thecvf.com/content_CVPRW_2019/papers/NTIRE/Wang_EDVR_Video_Restoration_With_Enhanced_Deformable_Convolutional_Networks_CVPRW_2019_paper.pdf) [[code]](https://github.com/xinntao/EDVR)
- **FastDVDnet**: Towards Real-Time Deep Video Denoising Without Flow Estimation. [[CVPR 2020]](https://openaccess.thecvf.com/content_CVPR_2020/html/Tassano_FastDVDnet_Towards_Real-Time_Deep_Video_Denoising_Without_Flow_Estimation_CVPR_2020_paper.html) [[code]](https://github.com/m-tassano/fastdvdnet)
- (**RViDeNet**) Supervised Raw Video Denoising with a **Benchmark Dataset** on Dynamic Scenes. [[CVPR 2020]](https://openaccess.thecvf.com/content_CVPR_2020/papers/Yue_Supervised_Raw_Video_Denoising_With_a_Benchmark_Dataset_on_Dynamic_CVPR_2020_paper.pdf) [[code]](https://github.com/cao-cong/RViDeNet)
- (**EMVD**) Efficient multi-stage video denoising with recurrent spatio-temporal fusion. [[CVPR 2021]](https://openaccess.thecvf.com/content/CVPR2021/papers/Maggioni_Efficient_Multi-Stage_Video_Denoising_With_Recurrent_Spatio-Temporal_Fusion_CVPR_2021_paper.pdf) [[code]](https://github.com/Baymax-chen/EMVD)
- (**Improved EMVD**) Improved EMVD for RAW video denoising. [[paper]](https://gretsi.fr/data/colloque/pdf/2022_zheng966.pdf)
- Dancing under the stars: video denoising in starlight. [[CVPR 2022]](https://openaccess.thecvf.com/content/CVPR2022/papers/Monakhova_Dancing_Under_the_Stars_Video_Denoising_in_Starlight_CVPR_2022_paper.pdf) [[code]](https://github.com/monakhova/starlight_denoising/tree/main)
- Towards Real-World Video Denosing: A Practical Video Denosing Dataset and Network. [[paper]](https://arxiv.org/pdf/2207.01356) [[code]](https://github.com/Marinyyt/PVDD)
- (**ShiftNet**) A Simple Baseline for Video Restoration with Grouped Spatial-temporal Shift. [[CVPR 2023]](https://openaccess.thecvf.com/content/CVPR2023/papers/Li_A_Simple_Baseline_for_Video_Restoration_With_Grouped_Spatial-Temporal_Shift_CVPR_2023_paper.pdf) [[code]](https://github.com/dasongli1/Shift-Net)
- (**BRVE**) Binarized Low-light Raw Video Enhancement. [[CVPR 2024]](https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_Binarized_Low-light_Raw_Video_Enhancement_CVPR_2024_paper.pdf) [[code]](https://github.com/zhanggengchen/BRVE)
- **Rvideformer**: Efficient raw video denoising transformer with a larger benchmark dataset. [[TCSVT 2025]](https://arxiv.org/abs/2305.00767) [[code]](https://github.com/cao-cong/RViDeformer)

## HDR
- Deep high dynamic range imaging of dynamic scenes. [[SIGGRAPH 2017]](https://people.engr.tamu.edu/nimak/Data/SIGGRAPH17_HDR_LoRes.pdf) [[code]](https://github.com/TH3CHARLie/deep-high-dynamic-range)
- Attention-guided network for ghost-free high dynamic range imaging. [[CVPR 2019]](https://openaccess.thecvf.com/content_CVPR_2019/papers/Yan_Attention-Guided_Network_for_Ghost-Free_High_Dynamic_Range_Imaging_CVPR_2019_paper.pdf) [[code]](https://github.com/qingsenyangit/AHDRNet)
- ADNet: Attention-guided Deformable Convolutional Network for High Dynamic Range Imaging. [[CVPR 2021]](https://openaccess.thecvf.com/content/CVPR2021W/NTIRE/papers/Liu_ADNet_Attention-Guided_Deformable_Convolutional_Network_for_High_Dynamic_Range_Imaging_CVPRW_2021_paper.pdf) [[code]](https://github.com/liuzhen03/ADNet)
- Ghost-free High Dynamic Range Imaging with Context-aware Transformer. [[ECCV 2022]](https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136790336.pdf) [[code]](https://github.com/megvii-research/HDR-Transformer)
- HDRFlow: Real-Time HDR Video Reconstruction with Large Motions. [[CVPR 2024]](https://openaccess.thecvf.com/content/CVPR2024/papers/Xu_HDRFlow_Real-Time_HDR_Video_Reconstruction_with_Large_Motions_CVPR_2024_paper.pdf) [[code]](https://github.com/OpenImagingLab/HDRFlow)

## TMO
- Deep tone mapping operator for high dynamic range images. [[TIP 2019]](https://arxiv.org/pdf/1908.04197) [[code]](https://github.com/Aakanksha-Rana/DeepTMO)

## Image retouching
- (**HDRNet**) Deep Bilateral Learning for Real-Time Image Enhancement.[[ACM TOG 2017]](https://groups.csail.mit.edu/graphics/hdrnet/data/hdrnet.pdf) [[code]](https://groups.csail.mit.edu/graphics/hdrnet/)
- (**CSRNet**) Conditional sequential modulation for efficient global image retouching.[[ECCV 2020]](https://arxiv.org/pdf/2009.10390) [[code]](https://github.com/hejingwenhejingwen/CSRNet)
- (**3D-LUT**) Learning Image-adaptive 3D Lookup Tables for High Performance Photo Enhancement in Real-time.[[TPAMI 2020]](https://arxiv.org/pdf/2009.14468) [[code]](https://github.com/HuiZeng/Image-Adaptive-3DLUT)
- **SepLUT**: Separable Image-adaptive Lookup Tables for Real-time Image Enhancement. [[ECCV 2022]](https://arxiv.org/abs/2207.08351) [[code]](https://github.com/ImCharlesY/SepLUT)
- **AdaInt**: Learning Adaptive Intervals for 3D Lookup Tables on Real-time Image Enhancement. [[CVPR 2022]](https://arxiv.org/pdf/2204.13983) [[code]](https://github.com/ImCharlesY/AdaInt)
- Learning Tone Curves for Local Image Enhancement. [[IEEE ACCESS 2022]](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9784427) [[code]](https://github.com/SamsungLabs/ltmnet)
- **RSFNet**: A White-Box Image Retouching Approach using Region-Specific Color Filters. [[ICCV 2023]](https://arxiv.org/pdf/2303.08682) [[code]](https://github.com/vicky0522/rsfnet)
- (**LLF-LUT**) High-resolution photo enhancement in real-time: a laplacian pyramid network.[[TPAMI 2025]](https://arxiv.org/pdf/2510.11613) [[code]](https://github.com/fengzhang427/LLF-LUT)
- (**BPAM**) Learning Pixel-adaptive Multi-layer Perceptrons for Real-time Image Enhancement.[[ICCV 2025]](https://openaccess.thecvf.com/content/ICCV2025/papers/Lou_Learning_Pixel-adaptive_Multi-layer_Perceptrons_for_Real-time_Image_Enhancement_ICCV_2025_paper.pdf)[[code]](https://github.com/CVL-UESTC/BPAM)

## Low-Light enhancement
- Dataset
  - (**UHD-LOL**) Ultra-High-Definition Low-Light Image Enhancement: A Benchmark and Transformer-Based Method. [[AAAI 2023]](https://openreview.net/pdf/3d81c11d75e8c6334873dd75f3cb81c1ea917ee9.pdf?utm_source=chatgpt.com)
  - (**UHD-LL**) Embedding Fourier for Ultra-High-Definition Low-Light Image Enhancement. [[ICLR 2023]](https://openreview.net/pdf?id=5N0wtJZ89r9)
  - Towards Realistic Low-Light Image Enhancement via ISP–Driven Data Modeling. [[TIP 2026]](https://arxiv.org/pdf/2504.12204) [[code]](https://github.com/wzhsysu/LLIE)
  - Seeing in the Dark: Synthesizing Underexposure for More Robust Underwater Image Augmentation. [[WACV 2026]](https://openaccess.thecvf.com/content/WACV2026W/WVAQ/papers/Awad_Seeing_in_the_Dark_Synthesizing_Underexposure_for_More_Robust_Underwater_WACVW_2026_paper.pdf)
- Architecture
  - (**Zero-DCE**) Learning to Enhance Low-Light Image via Zero-Reference Deep Curve Estimation. [[TPAMI 2021]](https://arxiv.org/pdf/2103.00860.pdf) [[code]](https://github.com/Li-Chongyi/Zero-DCE)
  - (**RUAS**) Retinex-inspired unrolling with cooperative prior architecture search for low-light image enhancement. [[CVPR 2021]](https://openaccess.thecvf.com/content/CVPR2021/papers/Liu_Retinex-Inspired_Unrolling_With_Cooperative_Prior_Architecture_Search_for_Low-Light_Image_CVPR_2021_paper.pdf) [[code]](https://github.com/KarelZhang/RUAS)
  - (**SCI**) Toward Fast, Flexible, and Robust Low-Light Image Enhancement. [[CVPR 2022(Oral)]](https://openaccess.thecvf.com/content/CVPR2022/html/Ma_Toward_Fast_Flexible_and_Robust_Low-Light_Image_Enhancement_CVPR_2022_paper.html) [[code]](https://github.com/vis-opt-group/SCI)
  - **Retinexformer**: One-stage Retinex-based Transformer for Low-light Image Enhancement. [[ICCV 2023]](https://openaccess.thecvf.com/content/ICCV2023/papers/Cai_Retinexformer_One-stage_Retinex-based_Transformer_for_Low-light_Image_Enhancement_ICCV_2023_paper.pdf) [[code]](https://github.com/caiyuanhao1998/Retinexformer)
  - **HVI**: A New Color Space for Low-light Image Enhancement. [[CVPR 2025]](https://arxiv.org/abs/2502.20272) [[code]](https://github.com/Fediory/HVI-CIDNet)
  - Hardware-aware Low Light Image Enhancement on Edge. [[CVPR Workshops 2026]](https://openaccess.thecvf.com/content/CVPR2026W/WiCV/papers/Vajrala_Hardware-Aware_Low_Light_Image_Enhancement_on_Edge_CVPRW_2026_paper.pdf)
  - Controllable Optimizable Gamma Correction as Efficient Image Luminance Adapter. [[BMVA 2026]](https://www.bmva-archive.org.uk/bmvc/2026/assets/papers/00511.pdf)

## AWB
- Dataset
  - Color Checker. [[CVPR 2008]](https://www.microsoft.com/en-us/research/wp-content/uploads/2008/01/CVPR08-ColorConst.pdf) [[Download]](https://www2.cs.sfu.ca/~colour/data/shi_gehler/)
  - NUS-8 [[JOSA.A 2014]](https://www.cse.yorku.ca/~mbrown/pdf/ColorConstancyJOSAv10.pdf) [[Download]](https://yorkucvil.github.io/projects/public_html/illuminant/illuminant.html)
  - INTEL-TAU: A Color Constancy Dataset. [[paper]](https://arxiv.org/abs/1910.10404) [[Download]](https://etsin.fairdata.fi/dataset/f0570a3f-3d77-4f44-9ef1-99ab4878f17c)
  - The **Cube++** Illumination Estimation Dataset. [[IEEE ACCESS 2020]](https://arxiv.org/abs/2011.10028) [[project]](https://github.com/Visillect/CubePlusPlus)
- Fundamental
  - Effective Learning-Based Illuminant Estimation Using Simple Features. [[CVPR 2015]](https://openaccess.thecvf.com/content_cvpr_2015/papers/Cheng_Effective_Learning-Based_Illuminant_2015_CVPR_paper.pdf)
  - Color Constancy Using CNNs. [[CVPR 2015]](https://openaccess.thecvf.com/content_cvpr_workshops_2015/W03/papers/Bianco_Color_Constancy_Using_2015_CVPR_paper.pdf)
  - (**CCC**) Convolutional Color Constancy. [[ICCV 2015]](https://arxiv.org/pdf/1507.00410)
  - (**DS-Net**) Deep Specialized Network for Illuminant Estimation. [[ECCV 2016]](https://link.springer.com/content/pdf/10.1007/978-3-319-46493-0_23.pdf)
  - **FC4**: Fully Convolutional Color Constancy with Confidence-Weighted Pooling.[[CVPR 2017]](https://openaccess.thecvf.com/content_cvpr_2017/papers/Hu_FC4_Fully_Convolutional_CVPR_2017_paper.pdf)
  - (**FFCC**) Fast Fourier Color Constancy. [[CVPR 2017]](https://arxiv.org/pdf/1611.07596) [[MATLAB]](https://github.com/google/ffcc) [[Python]](https://github.com/shuwei666/ffcc-python)
  - Quasi-Unsupervised Color Constancy. [[CVPR 2019]](https://openaccess.thecvf.com/content_CVPR_2019/papers/Bianco_Quasi-Unsupervised_Color_Constancy_CVPR_2019_paper.pdf) [[project]](https://claudio-unipv.github.io/quasi-unsupervised-cc/)
  - (**C4**) Cascading convolutional color constancy. [[AAAI 2020]](https://cdn.aaai.org/ojs/6966/6966-13-10195-1-10-20200525.pdf)
  - **CLCC**: Contrastive Learning for Color Constancy. [[CVPR 2021]](https://arxiv.org/pdf/2106.04989)
  - (**TLCC**) Transfer Learning for Color Constancy via Statistic Perspective. [[AAAI 2022]](https://ojs.aaai.org/index.php/AAAI/article/view/20135)
  - Time-Aware Auto White Balance in Mobile Photography. [[ICCV 2025]](https://openaccess.thecvf.com/content/ICCV2025/papers/Afifi_Time-Aware_Auto_White_Balance_in_Mobile_Photography_ICCV_2025_paper.pdf) [[code]](https://github.com/SamsungLabs/time-aware-awb)

- Cross-Camera
  - (**SIIE**) Sensor-Independent Illumination Estimation for DNN Models. [[BMVC 2019]](https://arxiv.org/abs/1912.06888) [[project]](https://yorkucvil.github.io/projects/public_html/siie/index.html)
  - (**SST**) Cross-dataset Color Constancy Revisited Using Sensor-to-Sensor Transfer. [[BMVC 2020]](https://www.bmva-archive.org.uk/bmvc/2020/assets/papers/0082.pdf)
  - (**C5**) **Cross-Camera** Convolutional Color Constancy. [[ICCV 2021]](https://arxiv.org/pdf/2011.11890) [[code]](https://github.com/mahmoudnafifi/C5)
  - (**DALCC**) Domain Adversarial Learning for Color Constancy. [[IJCAI 2022]](https://www.ijcai.org/proceedings/2022/0236.pdf)
  - Color Constancy: How to Deal with Camera Bias? [[BMVC 2023]](https://papers.bmvc2023.org/0643.pdf)
  - (**DMCC**) Effective **cross-sensor** color constancy using a dual-mapping strategy. [[JOSA A 2024]](https://arxiv.org/pdf/2311.11773) [[code]](https://github.com/shuwei666/DMCC-Cross-sensor-color-constancy)
  - **GCC**: Generative Color Constancy via Diffusing a Color Checker. [[CVPR 2025]](https://openaccess.thecvf.com/content/CVPR2025/html/Chang_GCC_Generative_Color_Constancy_via_Diffusing_a_Color_Checker_CVPR_2025_paper.html) [[project]](https://chenwei891213.github.io/GCC/)
  - Learning **Camera-Agnostic** White-Balance Preferences. [[ICCV 2025]](https://openaccess.thecvf.com/content/ICCV2025W/MIPI/papers/Zhao_Learning_Camera-Agnostic_White-Balance_Preferences_ICCVW_2025_paper.pdf) [[code]](https://github.com/SamsungLabs/aesthetics-pref-awb)
  - **CCMNet**: Leveraging Calibrated Color Correction Matrices for **Cross-Camera** Color Constancy. [[ICCV 2025]](https://openaccess.thecvf.com/content/ICCV2025/papers/Kim_CCMNet_Leveraging_Calibrated_Color_Correction_Matrices_for_Cross-Camera_Color_Constancy_ICCV_2025_paper.pdf) [[project]](https://www.dykim.me/projects/ccmnet)
  - White-Balance First, Adjust Later: Cross-Camera Color Constancy via Vision-Language Evaluation. [[CVPR 2026]](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_White-Balance_First_Adjust_Later_Cross-Camera_Color_Constancy_via_Vision-Language_Evaluation_CVPR_2026_paper.pdf)
  - (**HybridCC**) Multi-Block-Attention-based Color Constancy. [[ECCV 2026]](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7700.pdf) [[code]](https://github.com/OguzhanUlucan/HybridCC)
- Pure Color
  - (**PCC**) Color constancy from a **pure color** view. [[JOSA A 2023]](https://shuweiyue.com/pdf/josa-pcc2023.pdf) [[code]](https://github.com/shuwei666/Color-Constancy-PCC/)
  - (**ePPC**) Color Constancy From a **Pure Color** View: An Edge-Aware Algorithm for a Wider Application.[[code]](https://github.com/NonBee98/epcc)
  - **SAFE**: Scene-Aware Feature Modulation for Color Constancy with Learned Color Space in Pure-Color Scenes. [[paper]](https://arxiv.org/html/2608.13967v1)
- Multi-illuminant
  - Large Scale Multi-Illuminant (LSMI) Dataset for Developing White Balance Algorithm Under Mixed Illumination. [[ICCV 2021]](https://openaccess.thecvf.com/content/ICCV2021/html/Kim_Large_Scale_Multi-Illuminant_LSMI_Dataset_for_Developing_White_Balance_Algorithm_ICCV_2021_paper.html?utm_source=chatgpt.com)
  - Robust pixel-wise illuminant estimation algorithm for images with a low bit-depth.[Optics Express 2024] [[code]](https://github.com/shuwei666/Robust-pixel-wise-illuminant-estimation)
  - (**AID**) Attentive Illumination Decomposition Model for Multi-Illuminant White Balancing. [[CVPR 2024]](https://openaccess.thecvf.com/content/CVPR2024/papers/Kim_Attentive_Illumination_Decomposition_Model_for_Multi-Illuminant_White_Balancing_CVPR_2024_paper.pdf)
  - (**IFFCC**) Integral Fast Fourier Color Constancy. [[CVPR 2025]](https://openaccess.thecvf.com/content/CVPR2025/papers/Wei_Integral_Fast_Fourier_Color_Constancy_CVPR_2025_paper.pdf)
- Night-time
  - Nighttime Color Constancy Using Robust Gray Pixels. [[JOSA A 2024]](https://opg.optica.org/josaa/abstract.cfm?uri=josaa-41-3-476)
  - NightCC: Nighttime Color Constancy via Adaptive Channel Masking. [[CVPR 2024]](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_NightCC_Nighttime_Color_Constancy_via_Adaptive_Channel_Masking_CVPR_2024_paper.pdf)
  - **RL-AWB**: Deep Reinforcement Learning for Auto White Balance Correction in Low-Light Night-time Scenes. [[ECCV 2026]](https://arxiv.org/abs/2601.05249) [[project]](https://ntuneillee.github.io/research/rl-awb/)

## Demosaicing
- Joint Demosaicing and Denoising with Self Guidance. [[CVPR 2020]](https://openaccess.thecvf.com/content_CVPR_2020/papers/Liu_Joint_Demosaicing_and_Denoising_With_Self_Guidance_CVPR_2020_paper.pdf) [[code]](https://github.com/laulampaul/sgnet)
- Joint Denoising and Demosaicking with Green Channel Prior for Real-world Burst Images. [[TIP 2021]](https://arxiv.org/pdf/2101.09870) [[code]](https://github.com/GuoShi28/GCP-Net)

## Purple Fringing Removal
- **DCA-LUT**: Deep Chromatic Alignment with 5D LUT for Purple Fringing Removal. [[AAAI 2026]](https://arxiv.org/pdf/2511.12066)

## Super-Resolution
- (**CARN**)Fast, Accurate, and Lightweight Super-Resolution with Cascading Residual Network.[[ECCV 2018]](https://arxiv.org/pdf/1803.08664)
- (**IMDN**)Lightweight Image Super-Resolution with Information Multi-distillation Network.[[ACM MM 2019]](https://arxiv.org/pdf/1909.11856v1) [[code]](https://github.com/Zheng222/IMDN)
- (**RFDN**)Residual Feature Distillation Network for Lightweight Image Super-Resolution.[[AIM 2020 1st]](https://arxiv.org/abs/2009.11551) [[code]](https://github.com/njulj/RFDN)
- **Real-ESRGAN**: Training Real-World Blind Super-Resolution with Pure Synthetic Data. [[ICCV 2021]](https://openaccess.thecvf.com/content/ICCV2021W/AIM/papers/Wang_Real-ESRGAN_Training_Real-World_Blind_Super-Resolution_With_Pure_Synthetic_Data_ICCVW_2021_paper.pdf) [[code]](https://github.com/xinntao/real-esrgan)
- ShuffleMixer: An Efficient ConvNet for Image Super-Resolution.[[NeurIPS 2022]](https://arxiv.org/pdf/2205.15175) [[code]](https://github.com/sunny2109/ShuffleMixer)
- (**SPAN**)Swift Parameter-free Attention Network for Efficient Super-Resolution.[[CVPR 2024 NTIRE's ESR Challenge 1st place]](https://arxiv.org/abs/2311.12770) [[code]](https://github.com/hongyuanyu/SPAN)
- Distillation-Supervised Convolutional Low-Rank Adaptation for Efficient Image Super-Resolution.[[CVPR 2025 NTIRE's ESR Challenge 1st place]](https://arxiv.org/abs/2504.11271) [[code]](https://github.com/Yaozzz666/DSCF-SR/)
- EchoSR: Efficient Context Harnessing for Lightweight Image Super-Resolution. [[Information Fusion 2026]](https://arxiv.org/pdf/2605.17470) [[code]](https://github.com/funnyWang-Echoes/EchoSR)

## Resources
- NTIRE (New Trends in Image Restoration and Enhancement)
- MIPI (Mobile Intelligent Photography and Imaging)
- MAI (Mobile AI Workshop)
- AIM (Advances in Image Manipulation)
- [Infinite-ISP](https://github.com/10x-Engineers/Infinite-ISP?tab=readme-ov-file)
- [fast-openISP](https://github.com/QiuJueqin/fast-openISP)
- [Awesome-Low-Level-Vision-Research-Groups](https://github.com/Kobaayyy/Awesome-Low-Level-Vision-Research-Groups)
