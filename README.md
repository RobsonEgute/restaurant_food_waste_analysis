## Restaurant Food Waste Analysis – Power BI Dashboard Project


![alt text](/images/Screenshot%202025-12-15%20122103.png)

## Project Overview
The **Restaurant Food Waste Analysis Dashboard** is a Power BI project designed to analyze, monitor, and reduce food waste in a restaurant or catering business.  
The dashboard provides both **high-level insights** and **detailed drill-through analysis** to help stakeholders understand:
- Which food types generate the most waste
- How waste varies by events, seasons, locations, and preparation methods
- Behavioral patterns related to purchasing and pricing
- Opportunities to optimize inventory, menu planning, and operations

The project consists of **two main pages**:
1. **Main Dashboard (Overview Page)**
2. **Drill-Through Dashboard (Detailed Analysis Page)**

---

## Page 1: Restaurant Food Waste Analysis Dashboard (Overview)

![alt text](/images/Screenshot%202025-12-15%20122103.png)


This page presents a **summary-level view** of total food waste across multiple dimensions. It is designed for executives and operations managers who need quick insights.

---

### 1. KPI Cards (Top Section)

At the top of the dashboard, KPI cards provide a snapshot of total waste quantities:

- **Total Meat Waste (g)** – 13K  
- **Total Vegetable Waste (g)** – 5,794  
- **Total Fruits Waste (g)** – 9,667  
- **Total Dairy Waste (g)** – 11K  
- **Total Baked Goods Waste (g)** – 12K  
- **Total Food Waste (g)** – 51K  

**Purpose:**
- Instantly communicates the scale of food waste
- Helps identify major contributors at a glance
- Useful for tracking performance over time if connected to filters or date slicers

---

### 2. Waste by Quantity and Food Type (Combo Chart)

**Question Answered:**  
*What is the amount of waste by quantity and food type?*

**Visual Type:**  
- Column chart for **Total Food Quantity**
- Line chart for **Total Waste Quantity**

**Food Categories:**
- Meat  
- Baked Goods  
- Dairy Products  
- Fruits  
- Vegetables  

**Insights:**
- Meat and baked goods show the highest total quantities
- Waste quantity trends reveal inefficiencies relative to production
- Vegetables, while lower in total quantity, still contribute to waste and require better portion control

---

### 3. Total Waste by Event Type

**Question Answered:**  
*What is the total waste by event type?*

**Visual Type:** Column Chart

**Event Types:**
- Corporate Events
- Social Gatherings
- Weddings
- Birthday Events

**Insights:**
- Corporate and social gatherings generate the highest waste
- Weddings, despite being large events, show comparatively lower waste
- Helps improve forecasting for specific event types

---

### 4. Total Waste by Season

**Question Answered:**  
*What is the total waste by season?*

**Visual Type:** Column Chart

**Seasons:**
- Winter
- Summer
- All Seasons

**Insights:**
- Waste is highest in winter and during all-season operations
- Seasonal demand planning can help reduce over-preparation
- Menu adjustments may be required based on seasonal consumption patterns

---

### 5. Total Waste by Geographical Location

**Question Answered:**  
*What is the total waste by geographical location?*

**Visual Type:** Column Chart

**Locations:**
- Suburban
- Urban
- Rural

**Insights:**
- Suburban locations produce the highest food waste
- Rural areas show lower waste, possibly due to smaller operations
- Enables location-specific waste reduction strategies

---

### 6. Waste by Purchase History

**Question Answered:**  
*What is the amount of waste by purchase history?*

**Visual Type:** Column Chart

**Categories:**
- Regular Customers
- Occasional Customers

**Insights:**
- Regular customers contribute to significantly higher waste
- Indicates overproduction driven by demand assumptions
- Helps improve demand prediction models

---

### 7. Waste by Preparation Method

**Question Answered:**  
*What is the amount of waste by preparation method?*

**Visual Type:** Column Chart

**Methods:**
- Sit-down Dinner
- Finger Food
- Buffet

**Insights:**
- Buffet-style service generates the most waste
- Sit-down dining results in better portion control
- Suggests operational changes to reduce buffet waste

---

## Page 2: Drill-Through Dashboard (Detailed Analysis)

![alt text](/images/Screenshot%202025-12-15%20122152.png)

The **Drill-Through Dashboard** provides a deeper level of analysis for a selected food type.  
In this example, **Baked Goods** is selected.

---

### Drill-Through Context Cards

- **Selected Food Type:** Baked Goods  
- **Total Waste for Selected Food:** 9K  

**Purpose:**
- Maintains context while analyzing detailed dimensions
- Ensures consistency across visuals

---

### 1. Waste by Pricing Category

**Question Answered:**  
*What is the amount of waste by pricing category?*

**Visual Type:** Area / Line Chart

**Pricing Categories:**
- High
- Moderate
- Low

**Insights:**
- High-priced baked goods generate the most waste
- Indicates lower sales velocity or overproduction
- Supports dynamic pricing and batch-size optimization

---

### 2. Waste by Event Type (Drill-Through)

**Visual Type:** Column Chart

**Insights:**
- Social gatherings generate the most baked goods waste
- Weddings contribute the least
- Enables event-specific baked goods planning

---

### 3. Waste by Season (Drill-Through)

**Visual Type:** Column Chart

**Insights:**
- All-season operations create the most baked goods waste
- Winter waste exceeds summer waste
- Supports seasonal menu rationalization

---

### 4. Waste by Geographical Location (Drill-Through)

**Visual Type:** Column Chart

**Insights:**
- Suburban locations lead in baked goods waste
- Urban locations show moderate levels
- Rural locations generate the least waste

---

### 5. Waste by Purchase History (Drill-Through)

**Visual Type:** Column Chart

**Insights:**
- Regular purchases dominate baked goods waste
- Occasional buyers contribute minimally
- Highlights recurring inefficiencies in inventory planning

---

### 6. Waste by Preparation Method (Drill-Through)

**Visual Type:** Column Chart

**Insights:**
- Buffet service is the largest contributor to baked goods waste
- Confirms findings from the main dashboard
- Reinforces the need for buffet optimization strategies

---

## Key Business Benefits

- **Data-driven waste reduction strategies**
- **Improved inventory and procurement planning**
- **Better event-specific forecasting**
- **Enhanced sustainability and cost control**
- **Actionable insights through drill-through analysis**

---

## Conclusion

This Power BI project demonstrates a **comprehensive food waste analytics solution** using:
- KPI cards for high-level insights
- Interactive visuals for multidimensional analysis
- Drill-through functionality for deep dives
- Business-focused storytelling for decision-making

The dashboard empowers restaurants and catering businesses to **reduce waste, cut costs, and improve sustainability** through informed operational decisions.
