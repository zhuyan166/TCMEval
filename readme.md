# 决明测评系统
### TCM Evaluation System (TCMEval)

<a href="https://github.com/zhuyan166/TCMEval">
  <img src="https://github.com/zhuyan166/TCMEval/blob/main/figs/TCM_bench_logo.png" alt="Logo">
</a>

TCM-Eval: A Comprehensive and Professional Benchmark System for Traditional Chinese Medicine (TCM)

<h1 align="center">
  <a href="">
    <img src="https://img.shields.io/badge/releases-v0.1-red" />
  </a>
  <a href="">
    <img src="https://img.shields.io/badge/docs-v1.0-yellow" />
  </a>
  <a href="">
    <img src="https://img.shields.io/badge/TCM-Benchmark-blue" />
  </a>
  <a href="">
    <img src="https://img.shields.io/badge/LICENSE-CC BY 4.0-brightgreen" />
  </a>
</h1>

([English](readme.md)) | ([简体中文](readme_zh.md))

## Table of Contents

- [Introduction](#introduction)
- [Updates](#updates)
- [Directory Structure](#directory-structure)
- [Organizers](#organizers)
- [Citation](#citation)

### Introduction

The Traditional Chinese Medicine Evaluation System (TCM-Eval) is a comprehensive benchmark system developed by the Xingxi Shuxia Team, whose members have expertise in traditional Chinese medicine (TCM) theory and medical informatics.

TCM-Eval provides a collection of basic and advanced benchmark datasets covering various areas of traditional Chinese medicine, including basic research, clinical research, medical informatics, and policy and management. It is designed to comprehensively assess research outcomes, technological capabilities, and related performance in the TCM field. It can also serve as an assessment resource for TCM education, supporting the evaluation of knowledge and competencies and contributing to the development of the TCM field.

### Updates

**[2026/03/23]**

- Released **TCM Prescription Auditing Question-Answering Benchmark Dataset** v1.0, together with the corresponding answers.

**[2025/10/27]**

- Released **Syndrome Differentiation Thought of Traditional Chinese Medicine Dataset** v1.0, together with the corresponding answers.

**[2024/06/07]**

- Released **Chinese Postgraduate Examination Dataset for TCM** v0.1.

**[2024/06/01] Released v0.1**

- Initialized the project.
- Released **Syndrome Differentiation Thought of Traditional Chinese Medicine Dataset** v0.1.
- Released **TCM Formula Classification Dataset** v0.1.

### Directory Structure

```text
TCMEval/
├── ARCHITECTURE.md
├── LICENSE.txt
├── README.md
├── evaluation/
│   ├── TCMEval-SDT/
│   │   ├── train.json
│   │   ├── test.json
│   │   └── readme.md
│   ├── TCMEval-Formula/
│   │   ├── TCMEval-Formula-example.xlsx
│   │   └── readme.md
│   ├── TCMEval-CPE/
│   │   ├── TCMEval-CPE-example.xlsx
│   │   └── readme.md
│   └── TCMEval-PA/
│       ├── script/
│       └── readme.md
├── readme.md
└── data/
```

### Organizers

- Yan Zhu, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Lihong Liu, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Suyuan Peng, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Keyu Yao, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Zhe Wang, Institute of Basic Medical Sciences, Chinese Academy of Medical Sciences
- Yuyan Huang, Institute of Basic Theory of Traditional Chinese Medicine, China Academy of Chinese Medical Sciences

#### Students

- Meng Hao, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Keqian Li, School of Medical Information Engineering, Changchun University of Chinese Medicine; Suzhou Hospital of Xiyuan Hospital, China Academy of Chinese Medical Sciences
- Baifeng Wang, Beijing University of Chinese Medicine
- Yiwei Lu, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Ting Cheng, Institute of Information on Traditional Chinese Medicine, China Academy of Chinese Medical Sciences
- Weiqi Wang, School of Medical Information Engineering, Changchun University of Chinese Medicine

### Citation

If you find our work useful for your research, please consider citing the following publications and datasets.

**Chinese Postgraduate Examination Dataset**

```bibtex
@misc{wang2024TCMEval-CPE,
  title={Performance of GPT-4 and Mainstream Chinese Large Language Models on the Chinese Postgraduate Examination Dataset: Potential for AI-assisted Traditional Chinese Medicine},
  author={Baifeng Wang, Meiwei Zhang, Zhe Wang, Keyu Yao, Meng Hao, Junhui Wang, Suyuan Peng, Yan Zhu},
  publisher={GitHub},
  howpublished={\url{https://github.com/zhuyan166/TCMEval/tree/main/evaluation/TCMEval-CPE}},
  year={2024}
}
```

**TCM Formula Classification Dataset**

```bibtex
@article{wang2023bibm,
  title={Traditional Chinese Medicine Formula Classification Using Large Language Models},
  author={Zhe Wang, Keqian Li, Quanying Ren, Keyu Yao, Yan Zhu},
  journal={2023 IEEE International Conference on Bioinformatics and Biomedicine (BIBM)},
  year={2023}
}
```

**TCMEval-SDT**

```bibtex
@article{wang2025scidata,
  title={TCMEval-SDT: a benchmark dataset for syndrome differentiation thought of traditional Chinese medicine},
  author={Zhe Wang, Meng Hao, Suyuan Peng, et al.},
  journal={Scientific Data},
  year={2025}
}
```

Or:

Wang, Z., Hao, M., Peng, S. et al. TCMEval-SDT: a benchmark dataset for syndrome differentiation thought of traditional Chinese medicine. *Scientific Data* 12, 437 (2025). https://doi.org/10.1038/s41597-025-04772-9

**TCMEval-PA**

```bibtex
@article{wang2025scidata,
  title={TCMEval-PA: a question-answering benchmark dataset for the prescription audit of Traditional Chinese Medicine},
  author={Baifeng Wang et al.},
  journal={Scientific Data},
  year={2025}
}
```

Or:

Wang, B., Lu, Y., Wang, Z. et al. TCMEval-PA: a question-answering benchmark dataset for the prescription audit of Traditional Chinese Medicine. *Scientific Data* 13, 79 (2026). https://doi.org/10.1038/s41597-025-06387-6

- [ ] To be updated

> [!NOTE]
> **If you are interested in contributing to the development of TCM benchmark datasets or participating in related benchmark construction efforts, please feel free to contact us at [zhuyan166@126.com](mailto:zhuyan166@126.com).**
