# Logo
![](https://github.com/umarani-devarapally99/expiry_date_validation_AI_project/blob/main/logo/expire%20logo.jpg)

# Introduction:

In retail stores, managing product expiry dates efficiently is critical to minimizing waste and maximizing profitability. This project explores the development of an automated expiry date management system, focusing on decoding barcode and QR code data, Optical Character Recognition (OCR), and manual data entry. While traditional barcodes and QR codes lack expiry date information, leveraging OCR and a structured dataset enables tracking and forecasting. Additionally, machine learning models predict expiry timelines, and recommendation systems facilitate early clearance sales, offering a comprehensive solution to expiry date management.

# Literature Review:

# Project code:-
https://github.com/umarani-devarapally99/expiry_date_validation_AI_project/blob/main/dataset.csv
https://github.com/umarani-devarapally99/expiry_date_validation_AI_project/blob/main/data_structure%20(1).ipynb
https://github.com/umarani-devarapally99/expiry_date_validation_AI_project/blob/main/Expiry_date_validation_project_file1.ipynb
https://github.com/umarani-devarapally99/expiry_date_validation_AI_project/blob/main/expiry_date_validation_project_file2%20(2).ipynb



# Analysis: 
The project adopted a phased approach:
Phase 1: Barcode decoding revealed product identifiers but not expiry dates.
Phase 2: QR code decoding contained promotional data but no expiry information.
Phase 3: OCR successfully extracted expiry dates from product labels but faced limitations with low-resolution images.
Phase 4: A structured dataset of 50 products was manually created, including attributes such as product name, price, quantity, and expiry date.
Phase 5: Machine learning models were employed to predict expiry dates, and recommendation techniques facilitated clearance sales.

# Limitations:
1.	Barcodes and QR codes generally lack expiry date information.
2.	OCR accuracy is limited by image quality and text noise.
3.	Real-time scanning of all products is impractical for large inventories.
4.	Manual data entry is labor-intensive and prone to human error.

# Results:
1.	OCR achieved moderate success in extracting expiry dates from labels.
2.	Decision Tree models provided accurate predictions for products nearing expiry, with the highest performance among tested algorithms.
3.	Recommendation systems effectively identified products suitable for clearance sales.

# Conclusion/Discussion:

 The project demonstrated that automated expiry date management is feasible with a combination of barcode decoding, OCR, and machine learning. However, the absence of expiry data in barcodes and QR codes remains a significant limitation. The integration of manual data entry and structured datasets proved crucial for effective tracking. Machine learning models and recommendation systems enhance decision-making for inventory management.

