# Model Selection and Hyperparameter Tuning

Machine Learning and Data Science (ENCS5341) Assignment 2, Birzeit University, December 2023. By Rama Alaqra, supervised by Dr. Yazan Abu Farha.

**Live demo:** https://rama-alaqra.github.io/model-selection-hyperparameter-tuning/
Pick a polynomial degree or a ridge penalty and watch the fitted surface and the validation error change, then compare linear and quadratic logistic regression decision boundaries.

## Question 1: Regression (data_reg.csv)

200 examples with two inputs (x1, x2) and a continuous target y, split into training (first 120), validation (next 40) and test (last 40).

- **Polynomial regression, degree 1 to 10:** degree **2** has the lowest validation MSE (**0.1799**). Degree 1 underfits (0.9118); from degree 7 the surfaces start fitting noise and validation error rises.
- **Ridge regression on a degree-8 polynomial:** of α = 0.001, 0.005, 0.01, 0.1 and 10, **α = 0.01** gives the lowest validation MSE (**0.2100**). α = 10 over-regularises (0.5038).

## Question 2: Classification (train_cls.csv, test_cls.csv)

62 training and 22 test points in two classes, with class C2 in the middle surrounded by C1.

| Model | Training accuracy | Test accuracy |
|---|---|---|
| Logistic regression, linear boundary | 66.13% | 68.18% |
| Logistic regression, quadratic features | **96.77%** | **95.45%** |

The linear model underfits: no straight line can separate a class that sits inside the other. Adding x1², x1·x2 and x2² lets the boundary close into an ellipse around C2, and the small gap between training and test accuracy shows it is not overfitting.

## Files

- [Assign2-checkpoint.ipynb](Assign2-checkpoint.ipynb): the notebook with code, outputs and plots
- [Assignment2_Report.pdf](Assignment2_Report.pdf) and [Assignment2_Report.docx](Assignment2_Report.docx): the report
- [data_reg.csv](data_reg.csv), [train_cls.csv](train_cls.csv), [test_cls.csv](test_cls.csv): the datasets
- [index.html](index.html): the interactive demo page

Built with Python, pandas, NumPy, scikit-learn and Matplotlib.

![image](https://github.com/Rama1972001/Model-Selection-and-Hyper-parameters-Tunning/assets/110572038/e1d31184-b344-4d12-889a-f1aaf7eb3eda)
![image](https://github.com/Rama1972001/Model-Selection-and-Hyper-parameters-Tunning/assets/110572038/85a7bf9d-a93d-413d-b9c7-0be6a8f295ec)
