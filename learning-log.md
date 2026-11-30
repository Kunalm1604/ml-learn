# Learning Log

## 2026-11-28 - Types of machine learning
Concept: Supervised learns X -> y from labelled data. Unsupervised has only X and finds groups or structure (clustering, PCA). Reinforcement learns by trial and error from rewards.
Shaky on: how unsupervised output can feed a supervised model (cluster IDs as features, PCA before training).

## 2026-11-28 - Python libraries for ML
Concept: NumPy = fast array maths, pandas = DataFrames for EDA/cleaning, Matplotlib = base plots, Seaborn = one-line statistical charts. In Colab, load CSVs by mounting Google Drive.
Code:
    from google.colab import drive; drive.mount('/content/drive')
    df = pd.read_csv('/content/drive/MyDrive/ML Course/insurance.csv')
Shaky on: nothing yet.

## 2026-11-28 - Exploratory data analysis (EDA)
Concept: First look at the data: shape, info, describe, missing values, histograms for skew, box plots for outliers, heatmap for correlation. describe()'s 25/50/75% are the values at those sorted positions.
Code:
    df.describe(); df.isnull().sum()
    sns.histplot(df[col], kde=True, bins=20)
Shaky on: percentiles are values at sorted positions, not evenly spaced numbers.

## 2026-11-28 - Handling missing values
Concept: Drop, or impute with mean (symmetric), median (skewed/outliers) or mode (categorical). Advanced: KNN, regression imputation, interpolation.
Shaky on: when to choose mean vs median.

## 2026-11-28 - Data cleaning
Concept: Work on a copy; remove duplicates, fix data types, unify inconsistent categories, fix impossible values, handle outliers.
Code:
    df_cleaned = df.copy(); df_cleaned.drop_duplicates(inplace=True)
Shaky on: nothing yet.

## 2026-11-28 - inplace vs reassignment in pandas
Concept: inplace=True changes the DataFrame and returns None. Default returns a new DataFrame that must be saved with df = .... get_dummies has no inplace, so always reassign.
Code:
    df_cleaned = pd.get_dummies(df_cleaned, columns=['region'], drop_first=True, dtype=int)
Shaky on: thought inplace=False only "shows" the df; it returns a new one.

## 2026-11-28 - Notebook execution order (Colab)
Concept: Colab memory follows the order cells were run. Deleting a cell doesn't undo it; running .map() twice gives NaN. Fix with Runtime > Restart session and run all.
Shaky on: nothing yet.

## 2026-11-28 - Outlier detection and capping
Concept: IQR method (outside Q1 - 1.5*IQR or Q3 + 1.5*IQR) or z-score (|z| > 3). Remove clear errors; cap or log-transform real extremes.
Shaky on: the IQR formula and the 1.5 rule.

## 2026-11-28 - Box plot reading (fences, whiskers, min/max)
Concept: Box = Q1 to Q3, line = median. Fence = calculated limit (not drawn). Whisker ends at the last real point inside the fence. Points beyond are circles; min/max equal the whisker end only if there are no outliers on that side.
Code:
    sns.boxplot(x=df['charges'])
Shaky on: mixing up fence, whisker end and min/max.

## 2026-11-28 - Label vs One-Hot encoding
Concept: Label encoding for ordered categories, one-hot for unordered. Binary columns give the same 0/1 either way. drop_first=True avoids the dummy variable trap; dtype=int gives 1/0. Don't astype(int) the whole df (cuts decimals).
Code:
    df_cleaned['smoker'] = df_cleaned['smoker'].map({'no': 0, 'yes': 1})
    df_cleaned = pd.get_dummies(df_cleaned, columns=['region'], drop_first=True, dtype=int)
Shaky on: nothing yet.

## 2026-11-28 - Skewed data and feature transformation
Concept: Right skew = long right tail, mean > median (charges). Left skew = mean < median. Log, sqrt, Box-Cox pull the tail in toward a normal shape.
Code:
    np.log1p(df['charges'])
Shaky on: telling right from left skew by mean vs median.

## 2026-11-28 - Feature scaling (normalization vs standardization)
Concept: Min-max -> 0 to 1; standardization -> mean 0, std 1. Scale inputs only, not the target or 0/1 columns. Fit on train only to avoid leakage. Trees don't need scaling.
Code:
    scaler = StandardScaler(); df_cleaned[cols] = scaler.fit_transform(df_cleaned[cols])
Shaky on: when to choose normalization vs standardization.

## 2026-11-28 - Feature engineering
Concept: Make new features: split dates, combine columns, bin numbers into categories (pd.cut fixed edges, pd.qcut equal-size groups), then encode.
Code:
    pd.cut(df['bmi'], bins=[0, 18.5, 24.9, 29.9, float('inf')], labels=['Underweight','Normal','Overweight','Obese'])
Shaky on: nothing yet.

## 2026-11-28 - Feature selection
Concept: Keep useful features. Filter methods: correlation (numeric-numeric), chi-square (category-category), ANOVA F (numeric-category). Embedded: Lasso, tree importances.
Shaky on: which filter test fits which data type.

## 2026-11-28 - Pearson correlation with p-value
Concept: pearsonr returns (r, p). r = strength/direction of a linear relation; p = chance of such an r if the true correlation were 0. p < 0.05 = real. is_smoker r about 0.79 with charges.
Code:
    pearsonr(df_cleaned['is_smoker'], df_cleaned['charges'])[0]
Shaky on: nothing yet.

## 2026-11-28 - Chi-square test for feature selection
Concept: Bin the numeric target with qcut, crosstab each 0/1 feature against it, run chi2_contingency; p < 0.05 -> keep. Large p = "fail to reject H0", not "accept".
Code:
    chi2_stat, p_val, _, _ = chi2_contingency(pd.crosstab(df_cleaned[col], df_cleaned['charges_bin']))
Shaky on: nothing yet.

## 2026-11-28 - Showing multiple outputs in a notebook cell
Concept: Only the last line of a cell is auto-displayed. Use display()/print(), or set InteractiveShell.ast_node_interactivity = "all" once.
Code:
    display(df.describe()); print(df.duplicated().sum())
Shaky on: nothing yet.

## 2026-11-28 - Hidden missing values (zeros) and mean imputation
Concept: Missing values stored as 0 (cholesterol, blood pressure) aren't caught by isnull(). Take the mean of non-zero rows only, then replace 0 with it.
Code:
    ch_mean = df.loc[df['Cholesterol'] != 0, 'Cholesterol'].mean()
    df['Cholesterol'] = df['Cholesterol'].replace(0, ch_mean).round(2)
Shaky on: nothing yet.

## 2026-11-28 - Multiple plots with subplots
Concept: Plots in one cell share the current figure and overlap. plt.subplot(r, c, n) or fig, axes = plt.subplots(r, c) with ax=axes[i, j] gives a grid; plt.tight_layout() fixes overlap.
Code:
    fig, axes = plt.subplots(2, 2, figsize=(12, 8))
    sns.countplot(x=df['Sex'], hue=df['HeartDisease'], ax=axes[0, 0])
Shaky on: nothing yet.

## 2026-11-28 - EDA plots for a classification target
Concept: Check class balance with value_counts().plot(kind='bar'); compare features across classes with countplot(hue=target), boxplot(x=target, y=feature), violinplot (box + density); heatmap for correlations.
Code:
    sns.violinplot(x='HeartDisease', y='Age', data=df)
Shaky on: nothing yet.

## 2026-11-28 - One-hot encoding a whole DataFrame
Concept: pd.get_dummies(df, drop_first=True, dtype=int) with no columns= encodes every text column and leaves numbers alone. Save it as a new variable (df_encoded), not df.encode.
Code:
    df_encoded = pd.get_dummies(df, drop_first=True, dtype=int)
Shaky on: wrote df.encode = ..., which sets an attribute instead of creating a variable.

## 2026-11-28 - QUIZ RESULT
Score: 19/22 (video 1 MCQ quiz, easy level - see feedback, next quizzes harder)
Weak spots: Handling missing values (mean vs median with outliers), inplace vs reassignment in pandas (df = df.drop_duplicates(inplace=True) gives None), Feature scaling (standardization gives mean 0 / std 1, not a fixed range)

## 2026-11-28 - Linear regression
Concept: Predicts a number with h(x) = theta0 + theta1*x1 + ...; training finds the thetas that minimise MSE. Nominal categories must be one-hot encoded (label encoding invents an order).
Code:
    model = LinearRegression().fit(X_train, y_train); y_pred = model.predict(X_test)
Shaky on: scaler fit on all rows before the split (leakage) and label-encoded nominal columns fed to linear regression in the notebook.

## 2026-11-28 - Cost function (MSE)
Concept: J = (1/2m) * sum(h(x_i) - y_i)^2. Squared errors averaged over m rows; the 1/2 only cancels the 2 from differentiating and does not move the minimum.
Shaky on: nothing noted.

## 2026-11-28 - Gradient descent and learning rate
Concept: theta_j := theta_j - alpha * dJ/dtheta_j, repeated until J stops falling. alpha too small = slow, too large = overshoot and diverge. Steps shrink near the minimum as the slope goes to 0; scaling features speeds it up.
Shaky on: nothing noted.

## 2026-11-28 - R squared
Concept: R2 = 1 - SS_res/SS_tot, share of variation explained vs predicting the mean; can be negative on test. Train R2 never drops when adding a feature (new theta can be 0), test R2 can.
Code:
    r2_score(y_test, y_pred)
Shaky on: mixing up which R2 (train / CV / test) a statement is about.

## 2026-11-28 - Adjusted R squared
Concept: 1 - (1-R2)(n-1)/(n-p-1); penalises extra features on training data. Always <= R2 on the same data. Weak with many rows; not used in CV or needed on test.
Code:
    adjusted_r2 = 1 - (1 - r2) * (n - 1) / (n - p - 1)
Shaky on: comparing train adjusted R2 with test R2 as if from the same data.

## 2026-11-28 - Train, validation and test sets
Concept: train learns thetas, validation (or CV) makes choices, test gives one honest final score. Choosing by test score picks the luckiest model and inflates the score.
Shaky on: calling the data used for choosing "test" instead of "validation".

## 2026-11-28 - Cross-validation
Concept: k-fold on the training data: train on k-1 folds, score the held-out fold, average. Compare feature sets by mean CV R2 (plain R2, not adjusted), then test once.
Code:
    cross_val_score(LinearRegression(), X_train[cols], y_train, cv=5, scoring='r2').mean()
Shaky on: nothing noted.

## 2026-11-28 - Overfitting vs underfitting (bias and variance)
Concept: overfit = low bias, high variance (train high, test low). Underfit = high bias, LOW variance (both low). Train-test gap = variance, low overall = bias.
Shaky on: nothing noted (slide had underfitting as high variance, which is wrong).

## 2026-11-28 - Ridge and Lasso regression
Concept: Ridge adds lambda*sum(theta^2), shrinks all thetas; Lasso adds lambda*sum(|theta|), can set thetas to exactly 0 (feature selection). They fix overfitting only; large lambda underfits. Scale first, choose alpha by CV.
Code:
    Lasso(alpha=0.1).fit(X_train_scaled, y_train).coef_
Shaky on: nothing noted.

## 2026-11-28 - Multicollinearity
Concept: two features strongly correlated with each other (year vs mileage -0.71) make linear regression thetas unstable. Drop one, combine, or use Ridge.
Shaky on: nothing noted.

## 2026-11-28 - Pearson vs Spearman correlation
Concept: both -1 to 1. Pearson = linear, outlier-sensitive, default of df.corr(). Spearman = rank-based, catches monotonic curves, robust to outliers.
Code:
    df.corr(numeric_only=True, method='spearman')
Shaky on: nothing noted.

## 2026-11-28 - Choosing EDA plots by feature type
Concept: category vs target -> box plot (compare medians); number vs target -> scatter (line vs curve, outliers); heatmap for numeric correlation and multicollinearity. Car data needs: strip model names, drop year 2060, engineSize 0 = missing, log mileage, check mpg ~200.
Shaky on: cleaning found in the plots not yet applied.

## 2026-11-29 - QUIZ RESULT
Score: 13/20 (chunk 1 quiz, videos 1-2, hard interactive MCQ)
Weak spots: Adjusted R squared (n-1 over n-p-1 arithmetic; adj > R2 on same data is impossible), R squared (computing SS_res/SS_tot by hand), Cross-validation (plain R2 not adjusted; small gap inside fold spread = tie, pick simpler), Multicollinearity (fix = drop one or Ridge, not Spearman), Pearson vs Spearman correlation (Spearman only catches monotonic relations), Cost function (MSE) (1/2 halves the gradient, same minimum)
