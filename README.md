# RMT52 - An End-to-End Residential Data Intensive App
### **AVM & Recommender System for Housing in Bandung, 2026**

## Project Overview
**RMT52** is a property intelligence platform designed to empower professional realtors and investors with data-driven decision-making tools in the Bandung housing market. The application features an **Automated Valuation Model (AVM)** and a sophisticated **Recommender System** that integrates traditional property specs with critical spatial insights, such as proximity to public facilities and environmental risk factors.

## Background & Business Logic
Buying a home involves a complex interplay of variables: safety, comfort, accessibility, and future investment value. Traditional listings often lack the environmental context necessary for a holistic evaluation. 

**RMT52** bridges this gap by consolidating multiple data sources into a comprehensive model. This allows stakeholders to analyze not just the property itself, but the entire ecosystem surrounding it, providing a strategic B2B solution for the real estate industry.

## Data Acquisition & Pipeline
Our data is synthesized through a multi-stream pipeline:
* **Web Scraping:** Systematic extraction of Bandung housing listings (Price, Address, Description, and Building Specs).
* **Geospatial Integration:** Mapping coordinates of essential landmarks (Schools, Hospitals, Toll Gates, Bus Stops, and Malls) using **Geopy** and **Google Maps API**.
* **Environmental Profiling:** Specialized feature engineering for flood-prone areas and traffic congestion zones in Bandung.

## Database Architecture
Designed for scalability and intensive data handling:
* **PostgreSQL & PostGIS:** Our primary relational engine, utilizing PostGIS for high-performance geospatial queries and distance calculations.
* **Apache Airflow:** Orchestrates the end-to-end ETL process, automating recurring web scraping and database maintenance to ensure data freshness.
* **Data Integration:** Merging disparate sources (Scraped data + Geospatial APIs) into a unified, queryable schema.

## Modeling & Methodology
We utilize a hybrid modeling approach to capture the non-linear nature of real estate pricing:

1.  **XGBoost (Regression):**
    * **Objective:** Market price prediction (AVM).
    * **Metrics:** Achieved **89% Accuracy**, **70% Convergence**, and a **10% Median Error** (16.5% overall variance).
2.  **K-Nearest Neighbors (KNN - Recommender):**
    * **Objective:** To provide area and property recommendations based on user-weighted preferences.
    * **Metrics:** Internally consistent at **n=6** with an **80% Agree Rate**.

**Model Synergy:** The XGBoost model provides the baseline financial valuation, while the KNN engine filters recommendations based on the user's "weighted" lifestyle needs (e.g., prioritizing proximity to schools over price).

## Outputs & Inference
The application delivers a high-intensity data interface including:
* **Automated Valuation:** Real-time price estimates based on live market data.
* **Location Scoring:** Quantified scores for accessibility and safety.
* **Comprehensive Inference:** A results engine that outputs not just a list, but an analysis of *why* a property is a match, including flood risk and resell potential.
* **Smart Query Parsing:** Leveraging an inference engine to parse natural language inputs into structured filters.

## Tech Stack
* **Languages:** Python (Pandas, Scikit-Learn, TensorFlow/Keras)
* **Data Engineering:** Apache Airflow, PostgreSQL, PostGIS
* **Geospatial:** Geopy, Nominatim, Google Maps Geocoding API
* **Deployment:** Streamlit, Docker, Hugging Face

## Project Team & Roles
* **Nanda:** Database Architecture, PostGIS Implementation, & Airflow Pipelines.
* **Devi:** Data Acquisition & Web Scraping Lead.
* **Diko:** Business Intelligence, Analysis & Visualization.
* **Boni:** Machine Learning Strategy & Lead Modeling.

## Future Improvements
* **LLM Query Engine:** Transitioning from structured filters to a full AI Chatbot that parses user intent into search parameters.
* **Mortgage Integration:** Real-time financial modeling including bank interest rates and credit simulations.
* **Multi-Platform Consolidation:** Scaling the scraping pipeline to include multiple national real estate portals.

---

### **Contact & Contribution**
Developed as a strategic showcase of **Analytical Thinking** and **Practical Data Treatment**. For B2B inquiries or technical collaboration, please reach out via GitHub or LinkedIn.