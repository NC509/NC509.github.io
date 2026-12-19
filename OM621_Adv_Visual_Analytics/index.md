# OM621-Advanced-Visual-Analytics

## Background
This is the work that I have completed for my OM621: Advanced Visual Analytics from my Master of Science Business Analytics program. In this Repository we will go over my assignments that has allowed me to practice story telling with data. 

# Assignments 

## Assignment 1: 
The first assignment was a practice of gathering essential narrative context within a fictitious example of a local company having an inventory issue, causing customer satisfaction to decrease. Our goal is to choose a company/ local business to practice our story telling structure. Our goal is to provide essential context artifacts such as: "Who, What, and How", 3-minute pitch, the big idea sheets, and a story board.

### The Story
The San Diego Best Buy store region has been suffering major product delays. These
product delivery delays have been causing issues in the store location and the trust of the
customers to deliver these products at a reasonable time. Through our customer satisfaction
survey, we have noticed a decrease in satisfaction rates, particularly regarding the waiting time of
when the customer makes the order to the time they can attain their item. Stores have surveyed
they are having a difficult time receiving the products that are in demand that are supposed to be
in store or online available for shoppers to purchase. Additionally, these delays are causing
problems higher up the chain for estimating product delivery and resulting in higher than
necessary operation costs.
After investigating this issue through data regarding the stores, supply chain, and logistics
operations we have discovered why we are having this problem. There are major signs of delays
from the internal operations of the RDC. We have discovered there have been machine sorting
calibration errors where the machine constantly goes down or is sorting the wrong item into the
wrong bay. This causes human intervention into the automation system of sorting result in the
departure time to be later than expected. Another reason is the routing system from RDC to MEC
as well to RDC to store location. The routing system is not updated during difficult external route
conditions, leading the drivers to have longer times on route under different times of the days or
weeks. With the accumulation of these operation issues, I believe this is the result of your
delivery delays.

<img width="488" height="272" alt="image" src="https://github.com/user-attachments/assets/0bc7a370-ca2e-4641-85d8-66cdc8cf7939" />

### Potential Solution:
I would envision a successful solution to this problem through the process as stated
earlier to investigate potential areas of focus and to strategize improvements. In this scenario if
there were issues with internal operation of the RDC and MEC, and issues with the actual
delivery process within this supply chain the best course of action would to find a reason why. If
the sorting machines are having errors or breaking, then it would be best to get technicians to fix
and recalibrate the sorters. With the tracking system there would have to be a major software
update to provide those drivers with a better way to navigate difficult external obstacles like
weather or traffic. Focusing on potential issues through data with third party carriers may cause
the company to either change negotiations of contracts between companies or find a way to
restructure the operation to reduce the loss of money and time.

### View more
To view my entire report for this assignment, please of to my [OM621 Assignment 1](https://github.com/NC509/OM621-Advanced-Visual-Analytics/tree/main/Assignment%201).

## Assignment 2: 
In this assignment we want to continue with the idea of Transportation Cost Estimation and Forecasting task from the previous assignment. In the first assignment we focused on the essential context, but now we want to apply this to given transaction data. We have this dataset from a data partner at the request of our main stakeholder, the director of supply chain.

## Goal:
Our goal is to discover and visualize historical findings within this data set that answers the following questions: 
1. Which manufacturing site has placed the most transportation tasks?
1. Does the answer change when you break the visualization down by region?
1. Which transportation mode has been utilized the most?
1. How is delay distributed across regions? How about across Sites?
1. Is there a relationship between the delay feature and invoice amount? Does this relationship hold across different regions? How about different manufacturing sites?
1. What is the distribution of delay across different transportation modes?
1. Lastly, is there seasonality for invoice cost amounts over the time recorded?

### Findings: 
In the final question we wanted to see if there is seasonality. We are able to do this by aggregating the invoice every month to understand the seasonality throughout the time measured. 

We show the seasonality in this code block below: 

```
TR_TS = ggplot(data = Month_shipping_date, mapping = aes(x = "shipping_date", y = "usda_invoice_amount"))

TR_TS = (
    TR_TS + geom_point() + geom_line() +
    labs(title = "Invoice Amount Overtime by Shipping Date", 
         caption = "There is a seasonal trend of lower shipping dates in the beginning of the calendar year, \n and a rise until the end of the year.",
         x = "Shipping Date", 
         y = "Invoice Amount") + 
    scale_y_continuous(labels = lambda y: ["$ {:,.0f}".format(val) for val in y]) +
    theme_tufte()  
)

TR_TS
```
<img width="600" height="600" alt="Invoice Amount Overtime by Shipping Date" src="https://github.com/user-attachments/assets/91368415-1d87-46a8-899b-21a1c1647528" />


To see more of this assignment, please view my [OM621 Assignment 2](https://github.com/NC509/OM621-Advanced-Visual-Analytics/tree/main/Assignment%202).


## Assignment 3: 
In this assignment we want to create an interactive Transportation Cost Estimation and Forecasting dashboard in Microsoft Power Bi. The data used is not the same as last time, but it is a similar transportation invoice data set.

## Goal
Our goal is to make an intractable dashboard containing four pages that show the analysis and understanding of this transportation data. 
These pages are the following: 

#### Overview: 
- This page displays total costs and average delays across manufacturing sites through carded visuals. 
- Additionally, there is a column chart visual displaying the invoice amounts per modes of transpiration by the region delivered.
- All pages allow the user to filter the year, divisions, sites, destinations, and modes for further analysis. 

##### Dashboard Overview
<img width="671" height="379" alt="image" src="https://github.com/user-attachments/assets/f2f1cd3b-6442-4add-bf03-16ce3727a77d" />

#### Delay Analysis: 
- This page shows the average delay by mode of transportation, counts of days delayed by modes of transportation, and the average delay by months based on the mode type.

##### Dashboard Delay Analysis:
<img width="671" height="379" alt="image" src="https://github.com/user-attachments/assets/350e0b65-f1c8-46d4-bf39-5245aeaa9c4a" />

#### Forecasting by Mode: 
- This page shows the forecast of invoice costs for year 2025. This forecast can be viewed in different ways of modes of transportation, divisions, sites, and destinations.  

##### Dashboard Forecasting by Mode:
<img width="671" height="379" alt="image" src="https://github.com/user-attachments/assets/e94ecb3f-0d7b-4254-8552-2e851b2c6808" />

#### Data, Terms, & Conditions: 
- Lastly, this page shows the overview of this dashboard, the source, helpful resources used to make the dashboard, and the glossary of features shows.

##### Dashboard Data, Terms, & Conditions:
<img width="671" height="379" alt="image" src="https://github.com/user-attachments/assets/daca23d5-cd59-4209-a8aa-48e32524de80" />


# Conclusion
Through these assignments we were able to learn the process of telling a story through data. We traverse this practice by laying out the logical thinking in the problem through assessing who our audience is, how can we make a solution, what tools we need to solve this, and lastly how to tell that story. In doing this we understand the historical trends as well the  possibilities that may occur in the future. 

View all the content in [My OM621 Repository](https://github.com/NC509/OM621-Advanced-Visual-Analytics)

[Back to main page](https://nc509.github.io/)
