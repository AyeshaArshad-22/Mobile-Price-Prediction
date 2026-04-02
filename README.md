# Mobile Price Prediction & EDA

This project delivers a data-driven exploration of the Pakistani smartphone landscape, transitioning from raw data cleaning to multivariate visualizations to determine which features most significantly impact market value.

## Overview
By analyzing the correlations between hardware specifications, display technology, and connectivity, this study identifies the primary drivers of retail pricing and defines the distinct characteristics of budget, mid-range, and premium device segments.

## Key Objectives
* **Identify Drivers:** Pinpoint technical features with the strongest influence on price.
* **Brand Analysis:** Compare hardware distributions across different manufacturers.
* **Market Segmentation:** Define hardware benchmarks and trends for different price tiers.

## Dataset & Features
The analysis is based on a dataset of **533 devices** described by **21 features**, including:
* **Performance:** RAM (1–16 GB), Storage (16–512 GB), and GPU categories.
* **Display & Hardware:** AMOLED support, Refresh Rates (60Hz–144Hz), and Battery capacity (3000–8000 mAh).
* **Connectivity:** 5G support, NFC, and Type-C connectivity.

## Analysis Methodology
The project follows a systematic three-stage EDA approach:
1.  **Univariate Analysis:** Established baseline ranges for individual features and detected statistical outliers.
2.  **Bivariate Analysis:** Investigated direct relationships between specifications and cost (e.g., RAM vs. Price).
3.  **Multivariate Analysis:** Utilized Pairplots and Heatmaps to observe how core specs collectively shift a device into the premium market segment.

## Key Insights
* **Primary Factor:** RAM capacity is the single most influential driver of smartphone costs.
* **Premium Markers:** 5G support, AMOLED displays, and high refresh rates (90Hz+) act as the major separators between mid-range and premium models.
* **Clustering:** Budget models cluster tightly around low storage and RAM configurations, whereas premium models exhibit much higher specification variance.

## Tools Used
* **Language:** Python
* **Libraries:** Pandas, NumPy, Seaborn, Matplotlib

---
**Author:** Ayesha Arshad
