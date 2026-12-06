# Working with Historical Data in Excel Using Power Query and Power Pivot

## Project Overview
[Historical Data Analysis Using Excel.docx](https://github.com/user-attachments/files/35943106/Historical.Data.Analysis.Using.Excel.docx)

In this project, I explored how to manage, prepare, and analyze historical date data in Excel using data from the **TSQL2012 database**.

The main objective was to create a Date Table, establish relationships between tables, and prepare the data for analysis using Power Pivot.

## Project Steps

### 1. Importing Data from the Database

First, four tables were imported from the TSQL2012 database into Excel and then loaded into Power Query.

After reviewing the table structures, three date columns related to the order process were identified:

- Order Date
- Ship Date
- Required Date

### 2. Creating a Date Table

Since the dataset contained three different date columns, I decided to create a separate Date Table to support analysis based on all three date types.

The required date range was defined from the beginning of 2006 to the end of 2008.

Two approaches were considered for creating the Date Table:

**Method 1: Using the SEQUENCE Function in Excel**

The first approach involved using Excel's SEQUENCE function to generate a list of dates.

**Method 2: Using M Language in Power Query**

I chose to use **M Language in Power Query** to create the Date Table.

With the help of ChatGPT, I wrote and executed the required M code to generate a table containing all dates within the specified range.

### 3. Preparing the Date Table for Relationships

Since the main tables contained three different date columns, I created three duplicate versions of the Date Table.

Each version was intended to be connected to one of the following columns:

- Order Date
- Ship Date
- Required Date

This approach allowed each date type to be analyzed independently.

### 4. Creating Relationships Between Tables

After preparing the tables, I established relationships between them in the Excel Data Model.

I also created a relationship diagram to visualize the data model and clearly understand how the Date Tables were connected to the main tables.

### 5. Loading Data into Power Pivot and Analysis

In the final step, I used Power Pivot to work with the tables and their relationships.

I then used Pivot Tables and their analytical features to explore and analyze the prepared data.

## Tools and Skills Used

- Microsoft Excel
- Power Query
- M Language
- Power Pivot
- Excel Data Model
- Table Relationships
- Pivot Tables
- Date Table Creation
- Data Transformation

## Learning Objectives

- Gaining practical experience working with historical date data.
- Understanding how to create a Date Table using Power Query.
- Learning how to establish relationships between multiple tables.
- Understanding how to work with multiple date columns in a data model.
- Exploring Power Pivot capabilities for data analysis.[Working with Historical Data in Excel Using Power Query and Power Pivot.xlsx](https://github.com/user-attachments/files/35942977/Working.with.Historical.Data.in.Excel.Using.Power.Query.and.Power.Pivot.xlsx)

