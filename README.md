🛒 Indian E-Commerce Multi-Platform Marketplace Analysis

📌 Project Overview
This project performs a deep-dive analysis of an expansive Indian E-Commerce dataset, totaling ₹94.34M in sales. Using Power BI, I engineered a dashboard that tracks fulfillment efficiency, regional demand across 46 states, and provides a critical Price Comparison Matrix across India's leading e-commerce giants (Amazon, Flipkart, Myntra, Ajio, and Limeroad).

📊 Key Insights
Sales Velocity: Achieved a massive peak in September and October, with monthly sales reaching up to 4.6K units, likely driven by the Indian festive season.

Fulfillment Strategy: 69% of orders are fulfilled via Amazon (FBA), while 31% are merchant-fulfilled, highlighting a heavy reliance on platform logistics for scalability.

Regional Demand: Identified top-performing states using geospatial mapping, with high order density concentrated in major urban hubs across India.

Product Dominance: The "Kurta" and "Kurta Set" categories emerged as the highest revenue generators, contributing significantly more than western wear categories like Tops or Gowns.

Competitive Pricing: Created a cross-platform price tracker showing that while MRP remains standardized at ₹1695 for lead items, platform-specific discounting varies significantly.

🛠️ Technical Toolkit
Cross-Platform Analytics: Developed a comparative pricing table to track SKU performance across 5+ major marketplaces simultaneously.

Logistics Tracking: Monitored Courier Status in real-time, identifying that 94.35% of orders were successfully shipped, with a 5.65% unshipped rate requiring operational intervention.

Advanced Data Visualization:

Line & Area Charts: To track seasonal "PCS sold" trends.

Donut Charts: For breakdown of Fulfillment (Amazon vs. Merchant) and Courier Status.

Geospatial Bubble Maps: To visualize order volume by Indian state.

Data Transformation: Normalized pricing data from various platform exports into a single, unified view for executive decision-making.

📂 Repository Structure

├── .Report/                   # Power BI report metadata and layout

├── .SemanticModel/            # Data relationships and cross-platform DAX measures

├── India_Ecommerce_Data/      # Large CSV datasets (managed via Git LFS)

├── Ecommerce-Dataset-Analysis.pbip # Main Power BI Project file

└── README.md                  # Project documentation

<img width="663" height="369" alt="E-Commerce dataset analysis" src="https://github.com/user-attachments/assets/dd462bf8-8448-4b84-84ef-9b5a8b604da5" />

