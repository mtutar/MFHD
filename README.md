# MFHD
MFHD: A Multi-Featured Hand-Written Dataset

MFHD is a publicly available Turkish handwriting dataset, collected from 20,000 individual participants, containing 4 different types of features (gender, age, education, and hobby). This dataset consists of a total of 1.360.000 images in 68 classes in 3 different types, including lowercase letters (29 classes and 580000 images), uppercase letters (29 classes and 580000 images), and digits (10 classes and 200000 images) in the Turkish alphabet.

Feature information such as age, gender, education, and hobby in the forms are kept in the CSV file named MFHD-Feature. The feature file consists of 20001 rows and 5 columns. The first line contains the label information, and the following lines contain the feature information of each form. The contents of the MFHD feature file are shown below.

        MFHD-Feature.csv 
            Form-id,Age,Gender,Education,Hobby 
            1,8,Male,Primary-School,Sport
            2,8,Male,Primary-School,Sport
            .
            20000,28,Female,College+,TV

Labeling information contained in the MFHD-Feature file is explained below.

Form-id: It consists of numbers from 1 to 20000 and it indicates the information of the participants who filled out the form.

Age: It consists of numbers ranging from 5 to 64. It refers to the age information of the participant who filled out the form.

Gender: It consists of male and female information. It refers to the gender information of the participant who filled out the form. The Distribution of the participants according to the gender is as the following: 10000 men and 10000 women. 

Education: It consists of the primary, middle, high school, and college information and indicates the educational status of the participant who filled out the form. In order to ensure an equal distribution of educational status, participants at the associate, undergraduate, graduate, and doctoral levels were labeled as "college+". The Distribution of the participants according to their educational status is as the following: 5000 primary-schools, 5000 middle-schools, 5000 high-schools, and 5000 college+.

Hobby: It consists of books, TV, internet, games, sports, music, pictures, and travel information. It expresses the hobby information of the participant who filled out the form. The Distribution of the participants according to the hobby information is as the following: 5268 books, 1893 TV, 4804 Internet, 1945 games, 2285 sports, 2179 music, 766 paintings, and 860 travels.

Age information in our dataset was collected in 4 groups (between 5-11, 12-19, 20-30 and 31-65), taking into account the developmental stages of the individual. According to the age group of the participants; 6448 people are in the age range of 5-11, 9245 people are in the age range of 12-19, 3748 people are in the age range of 20-30 and 559 people are between 31-65. 

During the experiments, a random sample was taken according to the smallest number of features in 20000 forms in order to ensure the equal distribution (Bias) situation in the age group and hobby situation. These sample datasets, for the age group, are named MFHD-LA, MFHD-UA, and MFHD-DA, respectively, according to lower case, upper case and digits. Likewise, sample datasets used for the hobby are named MFHD-LH, MFHD-UH, and MFHD-DH, respectively, with respect to lowercase, uppercase letters, and digits. These sample datasets, which were prepared according to age group and hobby status, were also shared.

The distribution graph of the MFHD dataset by gender, education level, and age group is shown in below.

![mfhd-son](https://github.com/mtutar/MFHD/blob/main/mfhd-son.png)

MFHD dataset consists of Latin letters that exist in the Turkish alphabet. The dataset consists of image sets classified in 3 different types (lowercase, uppercase, and digit) and 1 feature file. These classifications are stated below and these names were used in the experiments conducted in the article.

MFHD file structure consists of 4 parts. The first part contains MFHD-Feature.csv, the second part contains the MFHD-L cluster, the third part contains the MFHD-U cluster, and the fourth part contains the MFHD-D cluster.

MFHD-L (MFHD-Lower Case): It contains lowercase letters found in the MFHD dataset where the lowercase letters range from 'a' to 'z' in the Turkish alphabet. Numbers from 1 to 29 are matched with the 29 lowercase letters in the order it corresponds to the Turkish alphabet. For example; The letter a is labeled '1' and the letter z is labeled '29'.

MFHD-U (MFHD-Upper Case): It contains uppercase letters found in the MFHD dataset where the uppercase letters range from 'A' to 'Z' in the Turkish alphabet. Numbers from 1 to 29 are matched with the 29 uppercase letters in the order that it corresponds to the Turkish alphabet. For example; The letter A is labeled '1' and the letter Z is labeled '29'.

MFHD-D (MFHD-Digits):It contains the digits found in the MFHD dataset. Each digit is given its numerical value as a label.

In the classification processes, \%80 training and \%20 testing rates were applied.

MFHD-L, MFHD-U and MFHD-D datasets were used to determine the gender and educational status of the characters. Likewise, MFHD-LA, MFHD-UA, MFHD-DA and MFHD-LH, MFHD-UH, MFHD-DH sample sets were used to obtain age and hobby feature information, respectively. Characters consist of 2 classes (male and female) according to gender and 4 classes (primary-school, middle-school, high-school, and college+) according to education level. Similarly, there are 4 classes according to age group (5-11 to age, 12-19 to age, 20-30 to age, 31-65 to age) and 8 classes (book, TV, Internet, game, sports, music, painting, and travel) according to the hobbies. 

While classifying according to gender and education level, 20000 images were used for each character, since the number of features was equal. However, since there was no equal distribution according to age group and hobby status, classification was made based on the smallest sample. As the smallest sample for the age group included 559 participants in the 31-65 class, 2236 images were used while for the hobby, 6128 images were used since the lowest participation was 766 in the painting class.
