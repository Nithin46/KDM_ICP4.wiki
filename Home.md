In this assignment, I have learned how to create a spark project and installing Hadoop & Java, and then performing Spark Session on that.
 
I have performed the below operations on the data

### Actions:
1. Printing all the Column names using column().
   **data.columns** ->This will print all the column names present in the input file.
2. Printing only the 'n' number of rows using a "limit()" function.
   **data.limit(3).collect()** -> Limits the result count to the number specified.
3. Returns the first row using first().
   **data.first()** -> It will return first row as output

### Transformations:
1. Grouping the data using groupBy()
   **op1 = data.groupBy('gender').count()** # It will group the data based on "Gender" and display the count of each
2. Ordering the data using orderBy()
   **op2 = data.orderBy('InternetService').take(4)** # It will order the data based on "InternetService".
3. Filter the rows using the given condition [I have used where()]
   **data.where(data.tenure == 34).collect()** # It will print all the rows where tenure is equal to 34

All the mentioned operations are mentioned below.

[Google Colab](https://colab.research.google.com/drive/15_ECqAhB_cwoHwQtEEez3Bsf7QdT3HTj#scrollTo=zm76_zq3IzJx&uniqifier=1)

[Github](https://github.com/Nithin46/KDM_ICP4)

[Youtube Video](https://youtu.be/Tax8LnqF7VQ)

### Screenshots:

![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/setting%20Pyspark.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Installing%20Hadoop%2C%20Pyspark.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Creating%20the%20Sparksession.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Loading%20the%20.csv%20file.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Actions_Op1.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Actions_Op2%2C3.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Transfermations_Op1%2C2.png)
![](https://github.com/Nithin46/KDM_ICP4/blob/main/Documents/Transfermations_Op3.png)