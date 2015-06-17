# **Welcome to the hw2_chicago_data_challenge wiki!**
## **Name of the Project is 'highBirthRate'**

Github repository URL: https://github.com/parinam/hw2_chicago_data_challenge/
Structure of github repository 'hw2_chicago_data_challenge'

1. 'tests' folder which has two files namely: 
   * testData' folder: (https://github.com/parinam/hw2_chicago_data_challenge/tree/master/tests), consisting of all the test data of unit test cases and 
   * Unit Test Case file: 'highBirthRateTest.php'[Comments to each method and execution steps are in the file]
2. Two csv files namely:
   * Public_Health_Statistics_-_Births_and_birth_rates_in_Chicago__by_year__1999___2009.csv
   * Public_Health_Statistics_-_Low_birth_weight_in_Chicago__by_year__1999___2009.csv
3. README.md- describing high level description of the homework
4. highBirthRate.php - Program to call the methods, print out the output based on user input- Console Based.[Comments to what the program does and execution steps are in the file]
5. highBirthRatelib.php - Actual Program which describes what method(s) you used to connect the data to a "solution". [Comments are added for each method along with the steps to execute] 

### **Two Data sets involved:**
The data sets were taken from 'City of Chicago Data Portal at https://data.cityofchicago.org/'.
#### First Data Set:
1. Public Health Statistics - Births and birth rates in Chicago, by year, 1999 – 2009- https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Births-and-birth-rates-in/4arr-givg
#### **Second Data Set:**
2. Public Health Statistics - Low birth weight in Chicago, by year, 1999 – 2009- https://data.cityofchicago.org/Health-Human-Services/Public-Health-Statistics-Low-birth-weight-in-Chica/fbxr-9u99

#### **What problem I am trying to solve**:
1. I am trying to solve 'High Birth Rate' for the year 1999 and 2000 by correlating the two datasets: 'Public Health Statistics - Births and birth rates in Chicago, by year, 1999 – 2009' and 'Public Health Statistics - Low birth weight in Chicago, by year, 1999 – 2009' 
2. Parsed the two data sets and stored in an array 
3. I calculated 'High Birth Rate' for each community area under Chicago by using self defined correlation as given in the 'highBirthRatelib.php' file 

#### **What method(s) were used to connect the data to a "solution**:
Description of each method is described in docblocks in file highBirthRatelib.php

1. public function parseTotalBirth1999Csv($file)
2. public function getAreaIdInfo()
3. public function checkFilePath($file)
4. public function parseLowBirthWeight1999Csv($file)
5. public function setAreaIDInfo($file)
6. public function getHighBirth1999($total_births, $low_birth_weight) 
7. public function parseTotalBirth2000Csv($file)
8. public function parseLowBirthWeight2000Csv($file)
9. public function getHighBirth2000($total_births, $low_birth_weight)

#### **Unit Test Cases**
There are 13 unit test cases for the above methods which runs in less than 30 ms. The test data for testing the unit test cases is under: https://github.com/parinam/hw2_chicago_data_challenge/tree/master/tests/testData

1. public function testForInvalidFile()
2. public function testNoFileProvided()
3. public function testAreaInfo()
4. public function testAreaInfoWithOnlyHeader()
5. public function testParseTotalBirthCsv()
6. public function testParseTotalBirth99NotChicago()
7. public function testParseLowBirthWeight99Csv()
8. public function testParseLowBirth99OnlyHeader()
9. public function testParseTotalBirth2000Csv()
10. public function testParseTotalBirth2000NotChicago()
11. public function testParseLowBirthWeight2000Csv()
12. public function testParseLowBirth2000OnlyHeader()
13. public function testHighBirthWeight()