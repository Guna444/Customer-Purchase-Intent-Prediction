## Customer Purchase Intent Prediction (Apache Spark + Scala)

This project predicts whether an online visitor is likely to complete a purchase based on how they behave during a browsing session. Using Apache Spark with Scala, it cleans and prepares real e-commerce session data, builds a classification model, and evaluates how well the model can identify purchase intent.

### What’s inside
- End-to-end Spark ML pipeline (preprocessing → features → training → evaluation)
- Classification using **Random Forest (Spark MLlib)**
- Exported outputs for **Tableau** visualizations and insights

### Tech stack
- **Apache Spark (Scala)**
- **Spark MLlib**
- **Random Forest Classifier**
- **Tableau** (for dashboards)

### Dataset (high-level)
Session-level browsing features such as:
- Page values
- Exit rates
- Product-related duration
- Visitor type
- Month (and other session attributes)
DATASET INFO: https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset

### Workflow
1. Data cleaning + handling missing values  
2. Encoding categorical columns (e.g., **Month**, **Visitor Type**)  
3. Feature engineering with **VectorAssembler**  
4. Training a **Random Forest** model  
5. Evaluation using **Accuracy** and **F1-score**  
6. Exporting results for analysis and visualization in Tableau  

### Results (current)
- **Accuracy:** ~90%  
- **F1 Score:** ~0.89  

### Key takeaways
- **Page values** and **exit rates** are strong signals of purchase intent  
- **Returning visitors** tend to convert more often than new visitors  
- Higher engagement generally increases the probability of purchase  

### Visualizations
A Tableau dashboard is used to explore:
- Model performance metrics  
- Customer behavior patterns  
- Feature influence on purchase decisions  

### How to run
1. Install Apache Spark  
2. Put the dataset in the configured input path  
3. Run the Scala code (Spark Shell or IntelliJ)  
4. Export the output and open it in Tableau for visualization  

### Project goal
To better understand what drives online purchases and support smarter e-commerce decisions using scalable, data-driven modeling.
