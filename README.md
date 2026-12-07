**MFHD: A Multi-Featured Handwritten Dataset**

MFHD (Multi-Featured Handwritten Dataset) is a large-scale handwriting dataset designed to support research beyond conventional handwritten character recognition. In addition to character and digit recognition, MFHD enables the investigation of demographic attributes associated with handwriting, particularly **gender** and **educational background**.

The dataset was collected from **20,000 unique participants** and contains a total of **1,360,000 handwritten images**. The participants are equally distributed by gender and across four educational levels, providing a large and balanced resource for handwriting recognition and demographic attribute analysis.

MFHD consists of two main datasets:

* **MFHD-D:** Handwritten digits from 0 to 9.

* **MFHD-TR:** Handwritten uppercase and lowercase characters from the Turkish alphabet.

MFHD-TR is further divided into:

* **MFHD-TRU:** Uppercase Turkish characters.

* **MFHD-TRL:** Lowercase Turkish characters.

**Dataset Overview**

**MFHD-D**

MFHD-D contains **200,000 handwritten digit images** collected from 20,000 individuals.

Each participant contributed handwritten samples of all ten digits. In addition to digit labels, the dataset provides demographic information that enables research on predicting attributes of the writer from individual handwritten digits.

**MFHD-TR**

MFHD-TR contains **1,160,000 handwritten Turkish character images** and is divided into two subsets:

* **MFHD-TRU:** 580,000 uppercase character images.

* **MFHD-TRL:** 580,000 lowercase character images.

Each subset contains the **29 letters of the Turkish alphabet**.

Together, MFHD-D and MFHD-TR contain:

**1,360,000 handwritten images from 20,000 unique individuals.**


**Demographic Attributes**

A distinguishing feature of MFHD is the demographic information associated with the handwriting samples.

The dataset is balanced with respect to **gender**:

* 10,000 female participants

* 10,000 male participants

Participants are also equally distributed across four **educational levels**:

* Elementary school

* Middle school

* High school

* Postsecondary education

Each educational group contains **5,000 participants**.

These annotations enable MFHD to support not only conventional handwriting recognition tasks but also research investigating whether demographic attributes of a writer can be inferred from handwriting patterns.

The demographic classification tasks can therefore be formulated as:

* **Gender classification:** 2 classes

* **Education-level classification:** 4 classes

This structure makes MFHD suitable for research in handwriting analysis, computer vision, pattern recognition, biometrics, forensics, demographic attribute analysis, and related machine learning applications.


**Dataset Structure**

The MFHD repository is organized into four main components:

1. **MFHD-Feature.csv**

      Contains the metadata and demographic information associated with the handwriting samples.

2. **MFHD-D**

      Contains handwritten digit images from 0 to 9.

3. **MFHD-TRL**

      Contains handwritten lowercase Turkish character images.

4. **MFHD-TRU**

      Contains handwritten uppercase Turkish character images.

The relationship between the handwriting samples and their associated demographic attributes is illustrated below.


**Experimental Protocol**

In the experiments reported in the accompanying paper, the datasets were divided into:

* **80% training data**

* **20% testing data**

Several state-of-the-art deep learning architectures were evaluated for handwriting recognition and demographic attribute analysis.

For detailed information about dataset construction, preprocessing, experimental settings, evaluated models, benchmark results, and analyses, please refer to the accompanying paper.


**Dataset Access**

The MFHD dataset and its associated files are **publicly available** through this repository for academic research, scientific research, and educational purposes.

Researchers, students, and educators **do not need to request permission or contact the authors** before using the dataset for non-commercial research or educational purposes.

Use of the dataset is subject to the terms below.


**Terms of Use**

**1. Academic, Research, and Educational Use**

MFHD may be freely downloaded and used for **academic research, scientific research, and educational purposes**.

No prior permission from the authors is required for such non-commercial use.


**2. Commercial Use**

Use of MFHD for **commercial purposes requires prior written permission from the dataset authors.**

Commercial use includes, but is not limited to, incorporating the dataset into commercial products or services, using it to develop or evaluate proprietary commercial systems, or otherwise using the dataset primarily for commercial benefit.

Companies, organizations, or individuals interested in commercial use of MFHD should contact the authors to discuss permission, licensing, and permitted uses.


**3. Citation**

If you use the MFHD dataset in your research, publication, thesis, report, project, or other academic work, please cite the following paper:

**Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis**

**Mehmet Tutar and Serdar Ciftci**

**Paper:** https://arxiv.org/abs/2612.07856

@misc{tutar2026MFHD,

      title={Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis}, 
      
      author={Mehmet Tutar and Serdar Ciftci},
      
      year={2026},
      
      eprint={2612.07856},
      
      archivePrefix={arXiv},
      
      primaryClass={cs.CV},
      
      url={https://arxiv.org/abs/2612.07856}, 
      
}

**4. Redistribution**

Users should not redistribute modified, repackaged, or derivative versions of MFHD in a manner that could create confusion regarding the original source, authorship, or official version of the dataset.

When providing others with access to MFHD, we recommend linking directly to the official repository:

https://github.com/mtutar/MFHD


**5. User Responsibility**

Users are responsible for ensuring that their use of MFHD complies with all applicable laws, regulations, ethical requirements, and institutional policies.

Users assume full responsibility for how the dataset and any models, analyses, or applications derived from it are used.


**6. Disclaimer**

MFHD is provided **"as is"**, without warranties of any kind, either express or implied.

The dataset authors shall not be held responsible for any claims, damages, losses, or liabilities arising from the use, misuse, or inability to use the dataset.


**7. Governing Law**

These terms of use shall be governed by and interpreted in accordance with the laws of the **Republic of Türkiye.**


**Commercial Licensing and Inquiries**

MFHD is freely available for academic, scientific, and educational use.

For **commercial use, commercial licensing, or other uses not covered by the terms above**, please contact the dataset authors to discuss the intended application and obtain prior written permission.


**Paper**

For comprehensive information about MFHD, including the data collection procedure, dataset characteristics, experimental methodology, benchmark models, results, and analyses, please refer to:

**Mehmet Tutar and Serdar Ciftci**
**“Beyond Character Recognition: A Multi-Featured Handwriting Dataset for Demographic Attribute Analysis”**
arXiv, 2026.

https://arxiv.org/abs/2612.07856
