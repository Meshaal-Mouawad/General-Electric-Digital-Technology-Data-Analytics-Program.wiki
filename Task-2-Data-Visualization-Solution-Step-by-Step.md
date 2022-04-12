# Task 2 Data Visualization Solution Step by Step.

I have used **Python **to solve this task as it is easier and saved my time (as an engineer I am looking for the efficiency :)

The answer here is for my reference to document how I did complete my internship task, please do not use those answers to solve the same questions. It may be different than yours, **instead **try to understand the task and take the advantage to learn new skills, as well to test yourself if you are capable to **solve problems** as if you were at GE!

# Section B – What are the charts telling us? 

**Step 3 | Create your first insight**

* Create a new insight, choose ‘Chart’, create the chart off of the **manufacturing_combined** table.

* Set your new insight to be a line chart.

* A line chart is a visual aggregation of data that provides insight into the relationships of your dataset

Importing the data from the combined data set "manufacturing_combined.csv" 

## Step 4 | Setting the values of the chart
* $Create$ a run chart that will visualize the measurement of a given feature of each operation  for a given part number. 

    * We need to identify whether it is in or out of a given specification  of that given feature (required design attribute).

![image](https://user-images.githubusercontent.com/72484101/163048963-914201ce-077b-4114-8869-10f8bd48189a.png)

**Explaining** this figure is about the manufacturing specifications, we have a minimum measurement (min), maximum measurement (max), and the measurement value for the part to be accepted.

**msmts** :  measurement value for the key characteristic. Each kc must be within tolerances (min and max) for the part to be acceptable.

**max**: max value for a kc measurement. Each pn-op-kc combination should have a shared max value.

**min**: min value for a kc measurement. Each pn-op-kc combination should have a shared max value.

* $Set$ the **X** Value of the graph: **SN (Serial Number)**
     * (x value is the horizontal line from left to right)

* $Set$ the **Y** Value: **MIN, MAX, MSMTS (Measurements)**
    * (y value is the vertical line from the bottom to the top of the chart)

![image](https://user-images.githubusercontent.com/72484101/163064020-17ec7e42-2bc0-429a-81a4-838143efe20a.png)

**Visualize of The Measurement of Each Operation**

![image](https://user-images.githubusercontent.com/72484101/163064096-fcf58a73-792b-49b2-a050-b546e61cf2bb.png)


