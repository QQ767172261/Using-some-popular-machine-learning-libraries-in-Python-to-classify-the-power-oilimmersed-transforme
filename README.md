电力油浸变压器故障数据集（DGA），五种气体类型 用来做电力油浸变压器故障诊断 对电力油浸变压器故障数据集进行分析和建模。
@[toc]
以下文字及代码仅供参考，
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8a343a0a5e724e29b4252f0a610881b2.png)

电力油浸变压器故障数据集（DGA），五种气体类型：H2 CH4 C2H6 C2H4 C2H2。包括低能放电、低温放电、高能放电、高温放热、局部放电、正常、中温过热。数据集可以用来故障诊断。一共337条数据。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/79c6625f642e49e3a02b71f4daf49876.png)


数据集为Excel 数量用来训练和测试
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5cc55cee3b0e43d6b4943f14b2894378.png)


电力油浸变压器故障诊断数据集（DGA），构建机器学习模型来对变压器的状态进行分类。使用Python一些流行机器学习库，如Pandas、Scikit-learn等，来进行数据预处理、模型训练以及评估。

下面是一个从数据准备到模型部署的基本流程示例。

### 1. 安装依赖

首先确保安装了必要的Python包：

```bash
pip install pandas scikit-learn matplotlib seaborn
```

### 2. 数据加载与预处理

假设你的数据集是CSV格式，并且包含气体浓度值（H2, CH4, C2H6, C2H4, C2H2）和故障类型标签。以下是如何加载并初步处理这些数据：

```python
import pandas as pd

# 加载数据集
data = pd.read_csv('path_to_your_dataset.csv')

# 查看数据集基本信息
print(data.info())
print(data.head())

# 检查缺失值情况
print(data.isnull().sum())

# 假设'fault_type'列包含了故障类型的标签
X = data[['H2', 'CH4', 'C2H6', 'C2H4', 'C2H2']]
y = data['fault_type']

# 对类别型标签进行编码
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
y = le.fit_transform(y)

# 数据标准化
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)
```

### 3. 划分数据集

将数据集划分为训练集和测试集，以便评估模型性能：

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)
```

### 4. 模型选择与训练

可以选择不同的分类算法，这里以随机森林为例：

```python
from sklearn.ensemble import RandomForestClassifier

# 初始化模型
clf = RandomForestClassifier(n_estimators=100, random_state=42)

# 训练模型
clf.fit(X_train, y_train)
```

### 5. 模型评估

评估模型在测试集上的表现：

```python
from sklearn.metrics import classification_report, accuracy_score

# 预测
y_pred = clf.predict(X_test)

# 输出准确率和详细分类报告
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred, target_names=le.classes_))
```

### 6. 构建简易GUI界面（可选）

为了使模型更易于使用，可以构建一个简单的GUI界面。这里使用tkinter作为示例：

```python
import tkinter as tk
from tkinter import messagebox

def predict_fault():
    try:
        h2 = float(h2_entry.get())
        ch4 = float(ch4_entry.get())
        c2h6 = float(c2h6_entry.get())
        c2h4 = float(c2h4_entry.get())
        c2h2 = float(c2h2_entry.get())
        
        input_data = [[h2, ch4, c2h6, c2h4, c2h2]]
        scaled_input = scaler.transform(input_data)
        prediction = clf.predict(scaled_input)
        result = le.inverse_transform(prediction)[0]
        messagebox.showinfo("Prediction", f"The predicted fault type is: {result}")
    except Exception as e:
        messagebox.showerror("Input Error", "Please enter valid numbers.")

root = tk.Tk()
root.title("Transformer Fault Diagnosis")

tk.Label(root, text="H2").grid(row=0)
tk.Label(root, text="CH4").grid(row=1)
tk.Label(root, text="C2H6").grid(row=2)
tk.Label(root, text="C2H4").grid(row=3)
tk.Label(root, text="C2H2").grid(row=4)

h2_entry = tk.Entry(root)
ch4_entry = tk.Entry(root)
c2h6_entry = tk.Entry(root)
c2h4_entry = tk.Entry(root)
c2h2_entry = tk.Entry(root)

h2_entry.grid(row=0, column=1)
ch4_entry.grid(row=1, column=1)
c2h6_entry.grid(row=2, column=1)
c2h4_entry.grid(row=3, column=1)
c2h2_entry.grid(row=4, column=1)

tk.Button(root, text='Predict', command=predict_fault).grid(row=5, column=1, sticky=tk.W, pady=4)

root.mainloop()
```

一个基本框架，根据实际情况可能需要调整代码细节。对电力油浸变压器故障数据集进行分析和建模。
