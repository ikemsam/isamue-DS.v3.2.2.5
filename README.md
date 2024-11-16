# A/B Test Analysis Projects

## Table of Contents
- **Introduction**
- **Fast Food Marketing Campaign A/B Test Analysis**
  - **Objective**
  - **Context**
  - **Target Metric**
  - **Structure**
- **Cookie Cats A/B Test Analysis**
  - **Objective**
  - **Context**
  - **Target Metrics**
  - **Structure**
- **Prerequisites**
- **Installation**
- **Usage**
- **Data Sources**
- **Contributing**
- **License**
- **Authors and Acknowledgments**

## Introduction
This repository contains two A/B test analysis projects: one for evaluating the effectiveness of marketing campaigns for a fast-food chain and another for assessing the impact of a game mechanic change on player engagement in the Cookie Cats game.

## Fast Food Marketing Campaign A/B Test Analysis

### **Objective**
Evaluate the effectiveness of three marketing campaigns on sales of a new menu item.

### **Context**
Three promotions were implemented in various locations, and sales were tracked over four weeks.

### **Target Metric**
Weekly sales of the new menu item (SalesInThousands).

### **Structure**
#### **1. Data Preparation & Importing Of Libraries**
- Load, clean, and aggregate data.

#### **2. Data Analysis**
- Report sample size, variant proportions, and check for sample ratio mismatch.
- Perform normality and homogeneity of variance tests.

#### **3. Statistical Calculations**
- Conduct statistical tests (e.g., t-test, Mann-Whitney U test) to compare sales.
- Report treatment effect, confidence interval, and p-value.

#### **4. Decision, Calculations, and Visualization**
- Interpret results, visualize differences, and summarize impact.
- Create plots and a dashboard using Dash and Plotly.

## Cookie Cats A/B Test Analysis

### **Objective**
Determine the impact of moving the first gate from level 30 to 40 on player engagement and retention.

### **Context**
Players were randomly assigned to control (level 30) or experimental (level 40) groups.

### **Target Metrics**
- Number of game rounds played in the first 14 days (sum_gamerounds).
- Player retention rates (retention_1 and retention_7).

### **Structure**
#### **1. Data Preparation**
- Load, clean, and aggregate data.

#### **2. Data Analysis**
- Report sample size, variant proportions, and check for sample ratio mismatch.

#### **3. Calculations, Decision, and Visualization**
- Conduct statistical tests (e.g., binomial test, chi-square test) to compare metrics.
- Report treatment effect, confidence interval, and p-value.
- Interpret results and visualize differences.

## Prerequisites
- Python 3.8 or later
- Required libraries: pandas, numpy, scipy, matplotlib, seaborn, dash, plotly

## Installation
To set up the environment, run the following command:
```bash
pip install -r requirements.txt
