**Team ID -**

**Team Members**
* Rella Sirisha - 30
* Sai Sree Nikitha Pateel - 26
* Mutha,Naga Venkata Satya Pranoop - 23

### Introduction
This report is about the Python basic topics including OOPS concepts.

### Objective
The main aim of the lab work is to create exposure to the Python basic concepts like Lists, Tuples, Dictionary, String operations, Sets,Object Oriented Programming, Web Scraping.Using this concepts below are the tasks performed.
* To perform arithmetic operation and compute the net amount of a bank account based a transaction log from console input.
* To create dictionary with key value pairs as names and subject with list of tuples as input.
* To Find the common and different elements in two lists.
* To Find the longest substring without repeating characters for a given string.
* To Create Airline Booking Reservation System Using OOPS Concepts.
* To program a code which download a web page containing a table using Request library, then parsing the page using Beautifusoup library and save all the information of the table in a file.

### **1. Compute Net Amount of a bank transaction**

**Approach** : To take the console input from the user and perform arithmetic operation based on the deposit or withdrawal.

**Workflow:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/bank_transcation_code.JPG)
 
**Output:**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/bank_optput.JPG)

### 2.**Creating dictionary with List of tuples**

**Approach:** Consider each tuple in the list. Initialize a dictionary. For each item in the list if the key value is already present in the dictionary then append the value to that key else create a new key value pair.

**Workflow** 

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/tuple_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/tuple_output.JPG)

### **3.List Operation to find the elements which are common and not common in the two lists**

**Approach:** Convert the given lists into sets. To get the common elements perform intersection operation on both the sets.
To get the elements which are not common - Perform Union operation on both the sets and get the difference of Union and Intersection of the given sets.

**Workflow**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/list_operations_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/list_output.JPG)

### **4. Finding the longest sub string without repeating characters**

**Approach**

Consider an input string.
* Initialize two string one to store current substring and other to store longest substring.
* Initialize the set to check the repeating characters
* loop through each character in the string and add it to the set and the current substring, if the character is not present in the set.
* If character already exists in the set then empty the set and current substring
* After adding characters to the current substring, check if the length of current substring is greater than the len of the longest subsstring. If if is greater then update the value of longest substring to the current substring.
* Print the length of the longest substring and its value. 


**Workflow**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/longest_substring.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/longest_sub_output.JPG)

### **6. Downloading a webpage containing a table and saving the information to a file**

**Approach:** Scrapping the webpage using Beautifulsoup. Looping through each row and storing the data of states and capitals in to a text file.

**Workflow**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/webScraping_code.JPG)

**Output**

![](https://github.com/NikithaPateel/Python-and-Deep-Learning/blob/master/Lab_Assignments/Lab_1/code%20and%20output/web_output.JPG)

### Conclusion:

### References: 

* https://www.geeksforgeeks.org/python-programming-language/
* https://www.tutorialspoint.com/python/python_dictionary.htm






