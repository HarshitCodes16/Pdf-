# Assignment 1 – PDF Parameter Estimation

## Objective
The goal of this assignment is to use the NO2 feature from the air quality dataset, apply a transformation on the data, and estimate the parameters of a probability density function.

## Dataset
- Source: Kaggle Air Quality Dataset  
- File used: `data.csv`  
- Feature used: `no2`

## Steps Performed
1. Loaded the dataset using pandas.
2. Selected the NO2 column and removed missing values.
3. Computed parameters `ar` and `br` using the roll number.
4. Applied transformation:
5. Calculated mean and variance of transformed data.
6. Estimated PDF parameters λ, μ, and c.

## Formulas Used

ar = 0.05 * (r mod 7)
br = 0.3 * ((r mod 5) + 1)

z = x + ar * sin(br * x)

mu = mean(z)
variance = var(z)

lambda = 1 / (2 * variance)
c = 1 / sqrt(2 * pi * variance)


## Libraries Used
- pandas  
- numpy  

## How to Run
1. Place `data.csv` in the same directory as the Python script.
2. Update your roll number in the code.
3. Run the script:



python filename.py


## Output
The program prints:
- lambda
- mu
- c
