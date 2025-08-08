# Data_Visualization - Univariate Analysis (Level 1)

Data Visualization is something that Visual representation or Statistical representation of a data whereas in large files analysing datas is a difficult thus we can make it a good usage of it.  
Today,I have created a dataframe of Employee data and worked on it to get a good understanding.  
# Types
1.Line plot  
2.Bar graph  
3.Piechart  
4.Histogram   
5.Box plot  

*Lets Begin*
import matplotlib.pyplot as plt  
import pandas as pd

data={"sal":[1000,50000,8000,60000,80000,700005,450000]}    
df=pd.DataFrame(data)

# To add a column to an existing dataframe 
df["Dept"]="HR","IT","Finance","IT","Finance","Accounts","Backend"  

# Line Graph
plt.plot(df['sal'],color='red',linestyle=':',marker='o',linewidth='2')   
plt.grid()  
plt.show()  

# Bar
count=df['Dept'].value_counts()  
plt.bar(count.index,count,color='blue',width=0.5,align='center')  
plt.xlabel('Dept')  
plt.ylabel('Count')  
plt.show()

# Pie
plt.pie(df['Dept'].value_counts,color='Blue',autopct='%1.2f%%',explode=[0,0.1,0,0.1,0],label=df['Dept'].unique(),shadow=True)   
plt.title(Departments)

# Box
plt.boxplot(df['sal'])  
plt.show()

# Histogram
plt.hist(df['sal'],patch_artist=True)  
plt.title(Salary Distribution)  
plt.show()









