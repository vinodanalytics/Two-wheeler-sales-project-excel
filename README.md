# 🏍️ Two Wheeler Sales Analysis — Excel Project

## 📊 Project Overview

**Two Wheeler Sales Analysis** is an **Excel-based data analytics project** focused on understanding customer demographics and identifying patterns in two-wheeler purchasing behavior.

The project uses **Microsoft Excel** to clean and organize customer data, create **Pivot Tables**, build interactive **Slicers**, and develop a visually appealing **Dashboard** with charts.

The analysis explores how factors such as **gender, income, age, education, marital status, region, and commute distance** relate to customers' decisions to purchase a bike.

---

## 🎯 Project Objectives

* Analyze customer demographics and purchasing behavior.
* Understand the relationship between customer income and bike purchases.
* Compare bike purchases across different gender groups.
* Analyze purchase behavior based on commute distance.
* Identify purchasing patterns across different age brackets.
* Use Pivot Tables to summarize large amounts of data.
* Create an interactive Excel Dashboard using Slicers and Charts.
* Present business insights in an easy-to-understand visual format.

---

## 🛠️ Tools & Technologies

| Tool                | Purpose                              |
| ------------------- | ------------------------------------ |
| **Microsoft Excel** | Data analysis and visualization      |
| **Pivot Tables**    | Data summarization and comparison    |
| **Slicers**         | Interactive filtering                |
| **Charts & Graphs** | Data visualization                   |
| **Excel Dashboard** | Interactive presentation of insights |

---

# 📁 Project Structure

The Excel workbook `Two_Wheeler_Sales_Project.xlsx` contains three main sheets:

### 1. `bike_buyers`

Contains the customer-level dataset used for the analysis.

### 2. `Pivot Tables`

Contains summarized data created using Excel Pivot Tables.

### 3. `Dashboards`

Contains the interactive Bike Sales Dashboard with Slicers and charts.

---

# 📂 Dataset Information

The dataset contains **1,026 customer records** with **14 attributes** related to customer demographics and bike purchasing behavior.

## Dataset Fields

| Column               | Description                                      |
| -------------------- | ------------------------------------------------ |
| **ID**               | Unique customer identifier                       |
| **Marital Status**   | Customer marital status — Married / Single       |
| **Gender**           | Customer gender — Male / Female                  |
| **Income**           | Annual customer income in Indian Rupees          |
| **Children**         | Number of children                               |
| **Education**        | Highest education level                          |
| **Occupation**       | Customer occupation category                     |
| **Home Owner**       | Whether the customer owns a home                 |
| **Cars**             | Number of cars owned                             |
| **Commute Distance** | Distance travelled to work                       |
| **Region**           | Customer region                                  |
| **Age**              | Customer age                                     |
| **Age Brackets**     | Adolescent / Middle Age / Old                    |
| **Purchased Bike**   | Whether the customer purchased a bike — Yes / No |

---

# 📸 1. Customer Dataset

The `bike_buyers` sheet contains the raw customer data used for the analysis.

It includes demographic information such as **marital status, gender, income, education, occupation, home ownership, number of cars, commute distance, region, age**, and **bike purchase status**.

<img width="1917" height="1020" alt="Screenshot 2026-08-26 160246" src="https://github.com/user-attachments/assets/119f809f-93e8-4663-8caa-a6113a9185f8" />


### 🔎 What this sheet provides

* Customer-level information
* Demographic attributes
* Financial information
* Transportation-related information
* Bike purchase status
* Structured data suitable for Pivot Table analysis

---

# 📊 2. Pivot Table Analysis

Pivot Tables were created to summarize the dataset and identify important purchasing patterns.

The project includes analysis of:

* Average income by gender and bike purchase status
* Bike purchases by age bracket
* Bike purchases by commute distance

<img width="1917" height="1017" alt="Screenshot 2026-08-26 160146" src="https://github.com/user-attachments/assets/6e15769a-3c3f-4820-b49d-e2c1dd805042" />


## 📌 Pivot Table 1 — Average Income

The first Pivot Table compares the **average income of customers who purchased a bike with those who did not**, separated by gender.

| Gender      | Did Not Purchase |   Purchased |
| ----------- | ---------------: | ----------: |
| Female      |          ₹85,000 |     ₹68,750 |
| Male        |          ₹78,182 |     ₹72,727 |
| **Overall** |      **₹80,000** | **₹71,053** |

### Insight

Customers who did **not purchase a bike** have a higher average income than customers who purchased one.

This indicates that **income alone does not determine whether a customer purchases a bike**.

---

# 🚲 Pivot Table 2 — Commute Distance

The second Pivot Table analyzes bike purchases based on the customer's commute distance.

| Commute Distance   |     No |    Yes |  Total |
| ------------------ | -----: | -----: | -----: |
| 0–1 Miles          |      2 |      9 |     11 |
| 1–2 Miles          |      2 |      3 |      5 |
| 2–5 Miles          |      4 |      3 |      7 |
| 5–10 Miles         |      3 |      2 |      5 |
| More than 10 Miles |      4 |      2 |      6 |
| **Total**          | **15** | **19** | **34** |

### Insight

Customers with a **0–1 mile commute** show the highest number of bike purchases in the displayed Pivot Table, with **9 purchases out of 11 customers**.

This suggests that shorter commuting distances may be associated with higher bike purchasing behavior.

---

# 👥 Pivot Table 3 — Age Brackets

The third Pivot Table analyzes purchases across different customer age groups.

| Age Bracket |     No |    Yes |  Total |
| ----------- | -----: | -----: | -----: |
| Adolescent  |      1 |      4 |      5 |
| Middle Age  |     12 |     13 |     25 |
| Old         |      2 |      2 |      4 |
| **Total**   | **15** | **19** | **34** |

### Insight

The **Middle Age** group contains the largest number of customers in the displayed analysis.

The **Adolescent** group has the highest purchase proportion, with **4 out of 5 customers** purchasing a bike.

---

# 📈 3. Interactive Excel Dashboard

The `Dashboards` sheet provides an interactive **Bike Sales Dashboard**.

The dashboard uses **Slicers, Pivot Tables, and Charts** to make the analysis easier to explore.

<img width="1917" height="1016" alt="Screenshot 2026-08-26 155727" src="https://github.com/user-attachments/assets/09f1c268-19b6-4e22-8cad-1c8e2a3de992" />


---

## 🎛️ Interactive Slicers

The dashboard includes slicers for:

* **Marital Status**
* **Region**
* **Education**

These slicers allow users to filter the dashboard and explore purchasing behavior for specific customer segments.

For example, users can select a particular region or education level and analyze how the charts change.

---

# 📊 Dashboard Visualizations

## 1. Average Income Per Purchase

This bar chart compares the average income of customers who:

* Purchased a bike
* Did not purchase a bike

The comparison is further divided by:

* Female
* Male

### Purpose

This visualization helps identify whether income differs significantly between bike buyers and non-buyers.

---

## 2. Customer Commute

The line chart displays bike purchase counts across different commute distance categories:

* 0–1 Miles
* 1–2 Miles
* 2–5 Miles
* 5–10 Miles
* More than 10 Miles

### Purpose

This visualization helps identify how commuting distance may influence bike purchasing behavior.

---

## 3. Customer Age Brackets

The line chart compares bike purchases across three age groups:

* Adolescent
* Middle Age
* Old

### Purpose

This visualization helps identify which age groups show stronger bike purchasing behavior.

---

# 🔍 Key Business Insights

### 💰 1. Income vs. Bike Purchase

The average income of customers who did not purchase a bike is **₹80,000**, compared with **₹71,053** for customers who purchased a bike.

Therefore, higher income does not necessarily mean a higher probability of purchasing a bike.

---

### 🚲 2. Commute Distance

Customers with a **0–1 mile commute** show strong bike purchasing behavior.

In the displayed Pivot Table:

**9 out of 11 customers** in this group purchased a bike.

This may indicate that bikes are attractive for customers with short-distance commuting requirements.

---

### 👥 3. Age Group

The **Middle Age** category contains the largest number of customers in the displayed analysis.

The **Adolescent** group has a high purchase proportion, with **4 out of 5 customers** purchasing a bike.

---

### 🎓 4. Customer Segmentation

The use of **Education, Region, and Marital Status slicers** allows the dashboard to segment customers and analyze purchasing behavior across different demographic groups.

---

# 🧠 Skills Demonstrated

This project demonstrates practical skills in:

* Microsoft Excel
* Data Cleaning and Organization
* Data Analysis
* Pivot Tables
* Pivot Charts
* Excel Slicers
* Dashboard Development
* Data Visualization
* Customer Segmentation
* Business Insight Generation
* Analytical Thinking

---

# 🔄 Project Workflow

```text
Raw Customer Data
       ↓
Data Organization
       ↓
Excel Analysis
       ↓
Pivot Tables
       ↓
Pivot Charts
       ↓
Slicers
       ↓
Interactive Dashboard
       ↓
Business Insights
```

---

# 🚀 How to Use the Project

### Step 1 — Download the Repository

Clone or download this GitHub repository.

### Step 2 — Open the Excel Workbook

Open:

```text
Two_Wheeler_Sales_Project.xlsx
```

using Microsoft Excel.

### Step 3 — Explore the Dataset

Go to the:

```text
bike_buyers
```

sheet to view the customer-level data.

### Step 4 — Explore Pivot Tables

Open:

```text
Pivot Tables
```

to view the summarized analysis.

### Step 5 — Explore the Dashboard

Open:

```text
Dashboards
```

and use the available **Slicers** to interactively filter the charts.

---

# 📌 Project Files

```text
Two-Wheeler-Sales-Project/
│
├── Two_Wheeler_Sales_Project.xlsx
│
├── screenshots/
│   ├── bike_buyers_data.png
│   ├── pivot_tables.png
│   └── bike_sales_dashboard.png
│
└── README.md
```

---

# 🔮 Future Improvements

The project can be extended by adding:

* Power BI Dashboard
* More advanced Excel KPIs
* Purchase percentage calculations
* Education-wise purchase analysis
* Occupation-wise purchase analysis
* Income group segmentation
* Monthly/yearly sales trends if time-based data is available
* Advanced statistical analysis
* Predictive modeling for bike purchase probability

---

# 📌 Conclusion

The **Two Wheeler Sales Analysis** project demonstrates how Microsoft Excel can be used to transform customer-level data into meaningful business insights.

By combining **Pivot Tables, Slicers, Pivot Charts, and an interactive Dashboard**, the project makes it easier to understand customer purchasing patterns based on **income, gender, age, commute distance, education, marital status, and region**.

This project demonstrates practical **Excel data analytics and visualization skills** and can be used as a portfolio project for **Data Analyst / Business Analyst entry-level roles**.

---
