# MFHD
MFHD: A Multi-Featured Hand-Written Dataset

MFHD is a publicly available Turkish handwriting dataset, collected from 20,000 individual participants, containing 4 different types of features (gender, age, education, and hobby). This dataset consists of a total of 1.360.000 images in 68 classes in 3 different types, including lowercase letters (29 classes), uppercase letters (29 classes), and digits (10 classes) in the Turkish alphabet.

Feature information such as age, gender, education, and hobby in the forms are kept in the CSV file named MFHD-Feature. The feature file consists of 20001 rows and 5 columns. The first line contains the label information, and the following lines contain the feature information of each form. The contents of the MFHD feature file are shown below.

        MFHD-Feature.csv 
            Form-id,Age,Gender,Education,Hobby 
            1,8,Male,Primary-School,Sport
            2,8,Male,Primary-School,Sport
            .
            20000,28,Female,College+,TV

Labeling information contained in the MFHD-Feature file is explained below.
