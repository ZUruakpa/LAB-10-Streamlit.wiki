# Lab 10 Report
By Z Uruakpa
23 April 2025

## Summary
In this lab, I worked with my preffered chosen AI (Gemini) to develop an app software that recalls given data in a provided database using python programming language. The lab was divided into three parts. 

In Part 1: As per following lab instructions, I asked Gemini to generate a python function that crated a mapped illustration of certain locations based on given data. This data was in the form of a tabular databased saved on an excel file and each location was grouped into different attributes like water quality measurement sites and longitude and Latitude
In part 2: I asked my AI to generate a function that filters specified attributes of another data set and plots specified data into a graph
Part 3: I creted an app that reacalls both databases from part 1 and 2 and display specified values and dates 

The AI generated my requested functions in a modifiable manner

## Methods and Results
### Part 1
In the first part of the lab, I was required to request my AI to develop a code that accessed a given downloaded file of water quality measurement sites and their locations. I asked Gemini to do this and uploaded the given file as specified. Gemini did not disappoint and displayed my requested code

My Gemini prompt: "generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition."

Given Data: 
[station (1).csv](https://github.com/user-attachments/files/19901317/station.1.csv)


Generated Code:

![Screenshot (45)](https://github.com/user-attachments/assets/28b6c6b6-a60a-4550-a3f8-56fb8960d00d)



### Part 2
The second part of the lab required me to ask Gemini to generate a code that accessed a different database of different materials and elements grouped into different properties. I asked Gemini to access the given data file and create a code that allowed me to map specified attributes of any two selected elements

Gemini Prompt: "Please generate a Python function that accesses a database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.
Please modify the code such that you can ask for two characteristics at the same time"

Given data: 
[narrowresult (1).csv](https://github.com/user-attachments/files/19901320/narrowresult.1.csv)


Generated code:
![Screenshot (46)](https://github.com/user-attachments/assets/fa65c113-9da0-44aa-9829-a66bef91366f)
![Screenshot (47)](https://github.com/user-attachments/assets/592f640b-dca1-495a-8775-71e820bc9165)


### Part 3
Part 3 required to create an app using the streamlit software and had me request gemini to create a function that accesed the two previous databases and call up any requested range of values and locations

App Link:
Unfortunaltely in this step I ran into issues resolving code errors that did not allow proper app development

AI prompt:
"please create an streamlit app that allows the user to upload both databases in the below codes. The app should be able to search for a contaminant in the databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show"

Generated code:
![Screenshot (48)](https://github.com/user-attachments/assets/46e3a2f8-ff2a-47f2-b25f-44884e5e2a12)
![Screenshot (49)](https://github.com/user-attachments/assets/8054abed-f01c-4c2f-803d-39dab8292272)
![Screenshot (50)](https://github.com/user-attachments/assets/3182a129-883d-493b-a1fe-07c8bd730d2c)
![Screenshot (51)](https://github.com/user-attachments/assets/203ce748-65ca-4753-991d-8bcf93242621)
![Screenshot (52)](https://github.com/user-attachments/assets/6c15dccd-586b-4ec5-bd27-49bb33c08b99)

![Screenshot (53)](https://github.com/user-attachments/assets/f1386442-91c2-4a57-bcb8-5e0d80b6c2ac)


## Conclusion
This lab really helped me understand the usefulness of AI and how it can help in programming and code error correctrion. I learnt how to ask AI to generate codes and troubleshoot them, and how to programm apps to access given codes and databases

