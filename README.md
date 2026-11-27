# Ex.No: 02 LINEAR AND POLYNOMIAL TREND ESTIMATION
Date:
### AIM:
To Implement Linear and Polynomial Trend Estiamtion Using Python.

### ALGORITHM:
Import necessary libraries (NumPy, Matplotlib)

Load the dataset

Calculate the linear trend values using least square method

Calculate the polynomial trend values using least square method

End the program
### PROGRAM:
```python

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Load the dataset
data = pd.read_csv("weatherHistory.csv")

# Step 2: Preprocessing
data['Formatted Date'] = pd.to_datetime(
    data['Formatted Date'], utc=True
)
data.set_index('Formatted Date', inplace=True)

# Calculate monthly average temperature
monthly_data = data['Temperature (C)'].resample('ME').mean()

# Create numerical time values
x = np.arange(len(monthly_data))
y = monthly_data.values

# A - LINEAR TREND ESTIMATION

# Calculate linear trend using least squares
linear_coeff = np.polyfit(x, y, 1)
linear_trend = np.polyval(linear_coeff, x)

print("A - LINEAR TREND ESTIMATION")
print("Slope:", linear_coeff[0])
print("Intercept:", linear_coeff[1])

# Plot linear trend
plt.figure(figsize=(12, 6))
plt.plot(monthly_data.index, y, label='Actual Temperature')
plt.plot(monthly_data.index, linear_trend,
         color='red', label='Linear Trend')
plt.title('Linear Trend Estimation')
plt.xlabel('Date')
plt.ylabel('Temperature (C)')
plt.legend()
plt.grid()
plt.show()


# B - POLYNOMIAL TREND ESTIMATION

# Calculate polynomial trend using least squares
poly_coeff = np.polyfit(x, y, 2)
poly_trend = np.polyval(poly_coeff, x)

print("\nB - POLYNOMIAL TREND ESTIMATION")
print("Polynomial Coefficients:", poly_coeff)

# Plot polynomial trend
plt.figure(figsize=(12, 6))
plt.plot(monthly_data.index, y, label='Actual Temperature')
plt.plot(monthly_data.index, poly_trend,
         color='green', label='Polynomial Trend')
plt.title('Polynomial Trend Estimation')
plt.xlabel('Date')
plt.ylabel('Temperature (C)')
plt.legend()
plt.grid()
plt.show()

print("\nTrend estimation completed successfully.")


```
### OUTPUT

A - LINEAR TREND ESTIMATION
<img width="1597" height="907" alt="image" src="https://github.com/user-attachments/assets/c242a023-cf1f-44b9-96f0-5dd53b438f78" />

B- POLYNOMIAL TREND ESTIMATION
<img width="1731" height="954" alt="image" src="https://github.com/user-attachments/assets/e9e251ed-4f94-4dba-bc21-ee9422b216df" />


### RESULT:
Thus the python program for linear and Polynomial Trend Estiamtion has been executed successfully.
