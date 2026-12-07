In this section, we processed feature information from the digitized 20,000 forms. We extracted features on gender and education level from each form using our software, later checked them manually for verification, and stored them in the CSV file MFHD-Features. The CSV file consists of 20,001 rows and three columns. The first row contains the feature titles, and the rest are the features of each form. The content of the MFHD-Feature file is displayed below. 

        MFHD-Feature.csv 
            Form-id,Gender,Education 
            1,Male,Elementary-School
            2,Male,Elementary-School
            .
            20000,Female,Postsecondary

The names of the information in the MFHD-Feature file are form-id, gender, and education and are explained as follows:

Form-id: It consists of numbers from 1 to 20,000, indicating the details of the participants who filled in the form.

Gender: It refers to the information on the gender (male/female) of the participants. The distribution of participants by gender is the same, 10,000 males and 10,000 females.

Education: It consists of elementary, middle, high school, and postsecondary information and indicates the educational status of the participant who completed the form. Educational levels with college, undergraduate, graduate, and doctoral degrees are referred to as postsecondary*. The distribution of participants by their educational status is as follows: 5,000 elementary schools, 5,000 middle schools, 5,000 high schools, and 5,000 postsecondary level.

*: https://www2.ed.gov/about/offices/list/ous/international/usnei/us/edlite-structure-us.html

