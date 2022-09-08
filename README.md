# MFHD
MFHD: A Multi-Featured Handwritten Dataset

MFHD is a good and new dataset for people who want to try learning techniques and pattern recognition methods on real-world data while spending minimal efforts on preprocessing and formatting.

MFHD dataset consists of Latin letters that exist in the Turkish alphabet. MFHD is a publicly available Turkish handwriting dataset, collected from 20,000 individual participants, containing 4 different types of features (gender, age, education, and hobby). This dataset consists of a total of 1.360.000 images in 68 classes in 3 different types, including lowercase letters (29 classes and 580000 images), uppercase letters (29 classes and 580000 images), and digits (10 classes and 200000 images) in the Turkish alphabet.

MFHD file structure consists of 4 parts. The first part contains MFHD-Feature.csv, the second part contains the MFHD-L cluster, the third part contains the MFHD-U cluster, and the fourth part contains the MFHD-D cluster.

Our in Experiments, Age information in our dataset was collected in 4 groups (between 5-11, 12-19, 20-30 and 31-65). According to the age group of the participants; 6448 people are in the age range of 5-11, 9245 people are in the age range of 12-19, 3748 people are in the age range of 20-30 and 559 people are between 31-65.

During the experiments, a random sample was taken according to the smallest number of features in 20000 forms in order to ensure the equal distribution (Bias) situation in the age group and hobby situation. These sample datasets, for the age group, are named MFHD-LA, MFHD-UA, and MFHD-DA, respectively, according to lower case, upper case and digits. Likewise, sample datasets used for the hobby are named MFHD-LH, MFHD-UH, and MFHD-DH, respectively, with respect to lowercase, uppercase letters, and digits. These sample datasets, which were prepared according to age group and hobby status, were also shared.

In the classification processes, \%80 training and \%20 testing rates were applied.

MFHD-L, MFHD-U and MFHD-D datasets were used to determine the gender and educational status of the characters. Likewise, MFHD-LA, MFHD-UA, MFHD-DA and MFHD-LH, MFHD-UH, MFHD-DH sample sets were used to obtain age and hobby feature information, respectively. Characters consist of 2 classes (male and female) according to gender and 4 classes (elementary school, middle school, high school, and college+) according to education level. Similarly, there are 4 classes according to age group (5-11 to age, 12-19 to age, 20-30 to age, 31-65 to age) and 8 classes (book, TV, Internet, game, sports, music, painting, and travel) according to the hobbies. 

While classifying according to gender and education level, 20000 images were used for each character, since the number of features was equal. However, since there was no equal distribution according to age group and hobby status, classification was made based on the smallest sample. Since the lowest participation in the age group was with 559 participants in the 31-65 age group, 2236 images were used in the experiments. Similarly, since there were 766 people in the painting class with the lowest participation in the hobby feature, 6128 images were used in the experiments.

Read the article for detailed information, experiment results and explanations about the dataset.

The distribution graph of the MFHD dataset by gender, education level, and age group is shown in below.

![mfhd-son](https://github.com/mtutar/MFHD/blob/main/mfhd-feature-structure.png)


For access to the full MFHD dataset and other commonly used subsets, you will need to agree to our terms of access.

Terms of access:
[RESEARCHER_FULLNAME] (the "Researcher") has requested permission to use the MFHD dataset (the "Dataset"). In exchange for such permission, Researcher hereby agrees to the following terms and conditions:

1. Researcher shall use the Dataset only for non-commercial research and educational purposes. 
2. Researcher accepts full responsibility for his or her use of the Dataset. 
3. Researcher may provide research associates and colleagues with access to the Dataset provided that they first agree to be bound by these terms and conditions.
4. If Researcher is employed by a for-profit, commercial entity, Researcher's employer shall also be bound by these terms and conditions, and Researcher hereby represents that he or she is fully authorized to enter into this agreement on behalf of such employer.
5. Mehmet TUTAR reserve the right to terminate Researcher's access to the Dataset at any time.
6. The law of the Republic of Turkey shall apply to all disputes under this agreement.


