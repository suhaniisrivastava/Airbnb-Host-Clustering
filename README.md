# Airbnb Host Clustering - Data Science Project

##  Project Overview
This project applies **unsupervised machine learning (clustering)** to Airbnb data in order to group hosts into meaningful segments such as **casual hosts, professional property managers, budget hosts, and premium hosts**.  

By analyzing host behavior (pricing, availability, reviews, and occupancy), we uncover insights that can help **Airbnb, hosts, and guests** make better decisions.  

---

##  Dataset
The data comes from [Inside Airbnb](http://insideairbnb.com/get-the-data.html), which provides public Airbnb listings.  

We used three files:  
- `listings.csv` → Host & property details (price, location, availability, number of listings).  
- `calendar.csv` → Daily availability & price per listing.  
- `reviews.csv` → Guest reviews with date and listing reference.  

---

##  Project Workflow
1. **Data Cleaning & Preparation**  
   - Cleaned `price` columns, handled missing values.  
   - Merged `listings`, `calendar`, and `reviews` into a **host-level dataset**.  
   - Engineered features:  
     - Average price  
     - Occupancy rate  
     - Number of reviews  
     - Availability days  
     - Number of listings per host  

2. **Feature Scaling & Preprocessing**  
   - Standardized features using `StandardScaler`.  

3. **Clustering Techniques**  
   - **KMeans** (Elbow Method + Silhouette Score to determine optimal clusters).  
   - **DBSCAN** for density-based clustering.  
   - **PCA** for dimensionality reduction and visualization.  

4. **Visualization**  
   - PCA scatter plots of clusters.  
   - Geospatial scatter plots (latitude vs longitude).  
   - Heatmaps of cluster profiles.  

5. **Cluster Profiling & Business Interpretation**  
   - Identified host types: Casual Hosts, Professional Managers, Budget Hosts, Premium Hosts.  

---

##  Key Insights
- **Casual Hosts** → Few listings, lower prices, moderate availability.  
- **Professional Hosts** → Many listings, higher prices, year-round availability.  
- **Budget Hosts** → Low prices, high occupancy, attract price-sensitive travelers.  
- **Premium Hosts** → High prices, niche/luxury properties with fewer reviews.  

---

##  Business Value
- **For Airbnb**: Better policy design, fraud detection, and host engagement.  
- **For Hosts**: Benchmark against peers and optimize pricing/availability.  
- **For Guests**: Transparency in host type, improving trust and decision-making.  

---

##  Tech Stack
- **Python**: pandas, numpy, scikit-learn, seaborn, matplotlib  
- **Machine Learning**: KMeans, DBSCAN, PCA  
- **Visualization**: Seaborn, Matplotlib 

---

##  Next Steps
- Extend analysis with **Hierarchical Clustering**.  
- Analyze **review sentiment** to complement clustering.  
- Build an **interactive dashboard** for visualization (Tableau/Power BI).  

---

##  Author
 Suhani Srivastava  
*(Data Analyst | Aspiring Data Scientist)*  

