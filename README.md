The analysis shows that medical insurance charges are mainly influenced by a few key factors rather than all variables equally. Smoking is the most dominant factor, followed by age and number 
of children. After exploring it came out that age on alone performs better than when combined with smoking and BMI on its own does not contribute much, but when combined with smoking, its impact 
becomes significant.<br>
When comparing different models, adding region-related variables does improve the statistical scores slightly, but the improvement is very small. In real life, a simpler model with fewer variables 
performs almost equally well on new data. This suggests that including too many variables may not always add meaningful value and can make the model unnecessarily complex.<br>
Overall, the model performs well but shows a slight gap between training and test performance, indicating mild overfitting. It captures general trends effectively, but there is still room for 
improvement if more detailed data—like health history or lifestyle habits—is included. This would help in making the predictions more realistic and closer to actual insurance pricing behavior.
## Model Scores :
#### OLS Regression Results : 
R-squared:	0.841<br>
Adj. R-squared:	0.839<br>
F statistic value : 558.054745<br>
AIC:	2.124e+04<br>
BIC:	2.130e+04<br>
Root Mean Sq Error : 4537.160501367678<br>
Mean Absolute Error : 2745.2533381002904
| Predictor        | VIF Score | t-Statistic | p-Value   | Significant |
| ---------------- | --------- | ----------- | --------- | ----------- |
| age              | 1.2809    | 22.2269     | 3.88e-90  | ✅ Yes       |
| sex              | 1.0148    | 1.8926      | 0.0587    | ❌ No        |
| bmi              | 1.4007    | 0.5433      | 0.5871    | ❌ No        |
| children         | 1.0087    | 4.1592      | 3.45e-05  | ✅ Yes       |
| smoker           | 3.1285    | 36.9218     | 1.80e-192 | ✅ Yes       |
| region_northwest | 1.4867    | -1.1728     | 0.2411    | ❌ No        |
| region_southeast | 1.6249    | -2.7949     | 0.00529   | ✅ Yes       |
| region_southwest | 1.5119    | -3.2517     | 0.00118   | ✅ Yes       |
| age_smoker       | 3.3440    | -0.4576     | 0.6473    | ❌ No        |
| bmi_smoker       | 1.2989    | 24.2393     | 1.32e-103 | ✅ Yes       |
#### Model Scores with different predictor combinations : 
| Models            | R Sq     | Adj R Sq | Test R Sq | F Value    | AIC         | BIC         | RMSE        |
|------------------|----------|----------|-----------|------------|-------------|-------------|-------------|
| Only 4 features  | 0.925405 | 0.925125 | 0.835015  | 3306.141126| 21276.141631| 21296.043287| 4589.301253 |
| With regions     | 0.927040 | 0.926629 | 0.835111  | 2253.228184| 21256.430199| 21286.282682| 4587.964974 |
## Findings:
From the given dataset and multiple regression using 'Ordinary Least Squares', there is significant evidence that the features/columns in the dataset have a linear relationship with the target 
variable: 'Charges'. The model significance (F-stat) score is : 558.054745 that gives very low p_value showing that there is a significant relationship between predictors and the target variable.
<br>
<br>
Out of the 7 original features, only 3 features (age, children and smoker) have the most and usefull impact on the target when taken alone and 1 feature (bmi) when taken in combination with 
the 'smoker' column drives the most effect. It changes the R_Sq score from (0.74) to (0.92). The 'regions' column only increases the score by <b><i>0.001</b></i> <br>
Another key finding is that the difference in charges for smokers and non smokers is almost constant (25000) with the increase in age.<br>
<img width="1651" height="470" alt="2d367321-1a99-42f4-83e3-5c28e73ce903" src="https://github.com/user-attachments/assets/4d1657b7-88e0-482f-b813-4b4ca6416ec7" />
There are several patterns in the data. The target increases with the increase in age. Target also accounts for smoking parameter and increases the price by a near constant amount (as seen in the 
plot earlier). As seen in the relationship scatterplot below, rise in children also increases the base 'charge' price slightly ($ 512 as per coefficient).<br>
<img width="1634" height="453" alt="5c90a293-5768-4855-8d34-551506aae402" src="https://github.com/user-attachments/assets/01c5c425-1b06-4f3b-a313-762220406a59" />
### 3.2 Limitation and Recommendation :
The best model we selected has an adj_R_sq score of <b><i>0.92 </b></i>and the test R_sq score of <b><i>0.83</b></i>. This shows that the model has a slight overfitting of the train data and is 
having difficulty with the test/new data. <br>
However, the actual model in our code (ols2) has equal adj_R_sq and test_R_sq of <b><i>~0.84</b></i>, that accounts for the noise and using more predictors and not the selected few. 
This would be the ideal choice as it does not produce inflated score because of overfitting.<br>
<br>
The model can perform even better if we had additional data like :
1. History of diseases
2. Genetic history running in the family
3. Lifestyle (Active or Lazy)
4. Food intake quality
5. Environmental factors (like pollution)
6. Excercise frequency<br>

The model fails to account for combination of age and smoking because according to the data, the difference in charges is accounted separately for age and smoking criteria. The higher the age of 
the person, smoking can cause exponential increase in chances of a person getting health issues. The 'charge' for insurance should also account for this combination. <br>
This further can be even improved if we have additional data mentioned above, e.g : A person with history of diseases, aged 50 and smoking regularly is highly likely to develop a serious health 
condition that should be reflected in the price he is charged for the medical insurance.
