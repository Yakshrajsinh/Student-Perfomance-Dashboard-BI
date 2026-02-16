# 🎓 Student Performance Dashboard (Power BI)

## 📌 Project Overview

The **Student Performance Dashboard** is an interactive Power BI report designed to analyze and monitor student academic performance, attendance, and behavior metrics.

This project demonstrates:

- Data modeling using Star Schema
- DAX calculations (measures & categorization logic)
- Interactive visualizations
- Drillthrough functionality
- Conditional formatting
- Bookmark navigation
- Custom tooltips

---

## 🗂 Dataset Structure

### 📘 Students (Dimension Table)
- StudentID (Primary Key)
- Name
- Class
- Section
- Gender

### 📊 Scores (Fact Table)
- StudentID (Foreign Key)
- Subject
- Term
- Score
- MaxScore

### 📅 Attendance (Fact Table)
- StudentID (Foreign Key)
- Date
- Status (Present/Absent)

### ⚠ Behavior (Fact Table)
- StudentID (Foreign Key)
- Date
- BehaviorType

---

## 🏗 Data Model

A **Star Schema** model was implemented:

Students (1) → Scores (*)
Students (1) → Attendance (*)
Students (1) → Behavior (*)

- One-to-Many relationships
- Single-direction filtering
- Students table used as
