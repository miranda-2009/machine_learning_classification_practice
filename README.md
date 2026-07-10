# Machine Learning Classification Practice

本專案收錄四個機器學習分類練習，使用 Python、Pandas 與 Scikit-learn 完成資料前處理、特徵選擇、資料切分、標準化、模型訓練、預測與模型評估。

## 專案內容

| Notebook | 主題 | 模型 | 說明 |
| --- | --- | --- | --- |
| `stock_price_classification.ipynb` | 股票漲跌分類預測 | SVM（SVC） | 使用成交量比例與收盤價比例建立特徵，預測股票漲跌類別 |
| `credit_card_default_prediction.ipynb` | 信用卡違約分類預測 | Logistic Regression | 使用信用卡資料建立二元分類模型，預測是否違約 |
| `titanic_survival_prediction.ipynb` | 鐵達尼號生存預測 | Gaussian Naive Bayes | 將類別欄位編碼並進行標準化，預測乘客是否生還 |
| `diabetes_classification_prediction.ipynb` | 糖尿病分類預測 | Logistic Regression | 使用懷孕次數、胰島素、BMI 與年齡等特徵進行分類預測 |

## 練習重點

- 使用 Pandas 讀取與整理資料
- 處理缺失值與類別型資料
- 建立機器學習特徵 `X` 與標籤 `y`
- 使用 `train_test_split` 切分訓練集與測試集
- 使用 `StandardScaler` 進行特徵標準化
- 建立 SVM、Logistic Regression 與 Gaussian Naive Bayes 分類模型
- 使用 Accuracy、正確分類筆數與 Confusion Matrix 評估模型

## 使用技術

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 專案結構

```text
machine-learning-classification-practice/
├── README.md
├── Data/
└── notebooks/
    ├── stock_price_classification.ipynb
    ├── credit_card_default_prediction.ipynb
    ├── titanic_survival_prediction.ipynb
    └── diabetes_classification_prediction.ipynb
```

## 執行方式

1. 安裝 Python 與 Jupyter Notebook。
2. 安裝所需套件：

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. 將各 Notebook 使用的 CSV 資料集放在程式指定的相對路徑。
4. 啟動 Jupyter Notebook：

```bash
jupyter notebook
```

5. 開啟想執行的 `.ipynb` 檔案，依序執行各個 Cell。

## 學習目的

這組練習主要用於熟悉監督式學習中的分類問題，並比較不同分類演算法在不同資料集上的基本應用方式。內容著重於完整的機器學習流程，而非追求最佳模型表現。

## 備註

本專案為機器學習課程練習作品。資料集需依各 Notebook 中的路徑設定自行準備。
Data資料夾裡面有所需的資料集，需自行複製使用。


# Machine Learning Classification Practice

This repository contains four machine learning classification exercises. The projects use Python, Pandas, and Scikit-learn to perform data preprocessing, feature selection, train-test splitting, feature scaling, model training, prediction, and model evaluation.

## Project Overview

| Notebook                                   | Topic                               | Model                | Description                                                                                           |
| ------------------------------------------ | ----------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------- |
| `stock_price_classification.ipynb`         | Stock Price Movement Classification | SVM (SVC)            | Uses trading volume ratios and closing price ratios as features to predict stock price movement       |
| `credit_card_default_prediction.ipynb`     | Credit Card Default Prediction      | Logistic Regression  | Builds a binary classification model to predict whether a credit card customer will default           |
| `titanic_survival_prediction.ipynb`        | Titanic Survival Prediction         | Gaussian Naive Bayes | Encodes categorical features and applies feature scaling to predict passenger survival                |
| `diabetes_classification_prediction.ipynb` | Diabetes Classification Prediction  | Logistic Regression  | Uses features such as number of pregnancies, insulin level, BMI, and age to predict diabetes outcomes |

## Learning Focus

* Reading and processing data with Pandas
* Handling missing values and categorical data
* Defining machine learning features `X` and target labels `y`
* Splitting data into training and testing sets using `train_test_split`
* Applying feature scaling with `StandardScaler`
* Building classification models using SVM, Logistic Regression, and Gaussian Naive Bayes
* Evaluating model performance using accuracy, the number of correct predictions, and confusion matrices

## Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

## Project Structure

```text
machine-learning-classification-practice/
├── README.md
├── Data/
└── notebooks/
    ├── stock_price_classification.ipynb
    ├── credit_card_default_prediction.ipynb
    ├── titanic_survival_prediction.ipynb
    └── diabetes_classification_prediction.ipynb
```


## How to Run

1. Install Python and Jupyter Notebook.

2. Install the required packages:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. The required datasets are available in the `Data` folder. Copy the appropriate dataset files to the relative paths specified in each Notebook before running the code.

4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the desired `.ipynb` file and run the cells in order.

## Learning Objectives

These exercises are designed to provide hands-on practice with classification problems in supervised machine learning and to explore how different classification algorithms can be applied to different datasets.

The main focus is on understanding and implementing the complete machine learning workflow rather than achieving the highest possible model performance.

## Notes

This repository contains practice exercises completed as part of a machine learning course.

The datasets required by the Notebooks are included in the `Data` folder. Before running a Notebook, copy the required dataset files to the relative paths specified in the corresponding Notebook.
