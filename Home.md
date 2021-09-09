
Step-01:<br/>
I have taken three articles regarding three car companies and Autonomous. Copied the content to text file, Created three different folders each named Audi,BMW,Tesla. Then those three were combined and put into one CSV file(News_Dataset.csv)<br/>
<br/>
Step-02:<br/>
The generated CSV file is loaded into jupyter to view the data as different plots and pickle file is generated.For creating plots we have installed altair packages.
Reading CSV file:
![CSV](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%201.55.40%20PM.png)
Graph showing number of articles:<br/>
![Number of articles](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%204.17.32%20PM.png)
<br/>
%of Articles in each category:<br/>
![%of articles in each category](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%204.21.08%20PM.png)
<br/>
%No of letters in articles:<br/>
![No of articles in category](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%209.16.45%20PM.png)<br/>
Plot showing Category vs NewsLength<br/>
![Category vs NewsLength](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%209.24.36%20PM.png)<br/>
Creating a pickle file:<br/>
![Creating pickle file](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%209.29.19%20PM.png)<br/>
<br/>
Step-03:<br/>
I have removed all the extra data, converted the uppercase to lowercase and deleted all punctuations. 
Created X train,Y train and Xtest and Ytest datasets. Xtrain and Ytrain are used to predict the Xtest and Ytest.
Creation of test and train dataset:<br/>
![Test and train dataset](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%209.33.42%20PM.png)<br/>
<br/>
Step-04:<br/>
Using Xtest,Ytest,Xtrain and Ytrain we tried to predict the accuracy but we are facing errors in this step. Below is the screenshot:<br/>
![RandomForestClassifier](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%209.50.36%20PM.png)<br/>
Error we are facing:<br/>
![Error](https://github.com/keerthanapinikeshi/5222FeatureEngineering/blob/main/Screenshot%202021-09-08%20at%209.52.45%20PM.png)<br/>
 

 

