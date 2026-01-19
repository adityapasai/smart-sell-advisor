SMART SELL ADVISOR FOR WHEAT STORAGE 

An IoT and Machine Learning Based Decision Support System 
1. Introduction 
India faces significant post-harvest losses due to improper grain storage conditions and 
delayed selling decisions. Wheat stored in godowns is highly sensitive to temperature, 
humidity, and biological activity such as mold and insect infestation. These factors cause quality degradation, weight loss, and reduced market value. 
At the same time, wheat prices fluctuate daily in commodity markets. Farmers and traders 
often rely on manual inspection and intuition to decide when to sell, which leads to 
avoidable financial losses. 
The Smart Sell Advisor project aims to solve this problem by combining real-time 
environmental sensing with market price analysis to recommend the optimal time to sell 
stored wheat. 
2. Problem Statement 
• Current grain storage systems suffer from the following limitations: 
• Manual inspection cannot detect early spoilage 
• No continuous monitoring of storage environment 
• Grain quality and market price are analysed separately 
• Sellers lack a data-driven decision system 
• As a result, wheat is often sold too late (after spoilage begins) or too early (missing 
better prices). 
3. Objective of the Project 
The main objectives of the Smart Sell Advisor are: 
• To monitor wheat storage conditions using IoT sensors 
• To detect early signs of spoilage using temperature, humidity, and gas data 
• To analyse historical wheat price trends 
• To predict remaining safe storage days 
• To provide a clear recommendation: Store or Sell 
4. System Overview 
The system is designed for single-grain implementation (wheat) to ensure accuracy and 
reliability. Sensors monitor the storage environment, while machine learning models 
analyse spoilage risk and price trends. 
Key Idea: 
Sensors measure conditions, while grain-specific logic and ML models make decisions. 
5. Hardware Components 
5.1 ESP32 Microcontroller 
• Acts as the core controller 
• Built-in Wi-Fi for cloud communication 
• Low cost and low power consumption 
5.2 DHT22 Sensors (2 units) 
• Measure temperature and relative humidity 
• Redundant sensors improve reliability 
• Suitable for wheat safe storage ranges 
5.3 MQ-135 Gas Sensor 
• Detects CO₂ and other spoilage-related gases 
• Early indicator of mold and insect activity 
• Gas data is corrected using temperature and humidity 
5.4 SD Card Module (Optional) 
• Stores data locally during network failure 
• Useful for analysis and demonstrations 
6. Software Architecture 
6.1 Embedded Software (ESP32) 
• Reads sensor data periodically 
• Applies calibration and correction formulas 
• Packages data in JSON format 
• Sends data to cloud using MQTT protocol 
6.2 Data Processing Layer 
• Python scripts aggregate sensor data 
• Historical wheat price data is fetched from public sources (NCDEX) 
• Data is cleaned and prepared for machine learning 
7. Machine Learning Model 
The system uses a regression-based ML model (XGBoost / Linear Regression) trained on 
environmental and price features. 
Input Features: 
• Temperature (°C) 
• Humidity (%) 
• CO₂ concentration (ppm) 
• Lagged wheat price trends 
Output Predictions: 
• Days of safe storage remaining 
• Expected price change (%) 
• A decision rule combines both outputs to recommend whether selling should be 
done immediately or delayed. 
8. Decision Logic 
• The final recommendation is generated using the following logic: 
• If predicted safe days are low and 
• Expected price drop is significant 
→ SELL NOW 
Example Output: 
“Safe storage remaining: 7 days 
Expected price drop: 10% 
Recommendation: SELL NOW to avoid loss” 
9. Novelty and Innovation 
• Combines grain spoilage monitoring with commodity price forecasting 
• Uses redundant sensors for higher accuracy 
• Provides actionable advice, not just raw data 
• Designed specifically for wheat storage conditions 
• Suitable for low-cost rural deployment 
• This fusion of IoT sensing and economic modeling is rarely found in traditional grain 
monitoring systems. 
10. Applications and Impact 
• Farmers and grain traders 
• Warehouses and godowns 
• Agricultural cooperatives 
• Reduction in post-harvest losses 
• Improved profit margins through informed selling decisions 
• Estimated benefit: 
• Early selling decisions can save up to ₹40,000–₹50,000 per ton of wheat. 
11. Future Scope 
• Extension to other grains (maize, rice, barley) 
• Larger dataset collection for improved ML accuracy 
12. Conclusion 
The Smart Sell Advisor provides a practical, scalable, and intelligent solution to a real 
agricultural problem. By focusing on a single grain (wheat), the system ensures accuracy 
while laying a strong foundation for future multi-grain expansion. The project demonstrates 
how IoT and machine learning can work together to deliver meaningful economic value in 
agriculture.
