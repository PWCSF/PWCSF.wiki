# Welcome to the PWCSF wiki!  
***
import statsmodels.api as sm
import seaborn as sns

import pandas as pd
import numpy as np
from pandas import Series



xxx = Series([1,4,5,6,7,8])
yyy = Series([1,15,26,34,50,61])

XX = np.column_stack((xxx, xxx**2,xxx**3))   #再创建一个 k×2 的 array，两列分别为 x1 和 x2。我们需要 x2 为 x1 的平方   本质！！！
print(XX)
XX = sm.add_constant(XX)             #补充常数项  在 array 上加入一列常项 1      #  !!!!!!!!!小心sm.add_constant(XX)里面是XX本身！！
print(XX)
result = (sm.OLS(yyy,XX)).fit() 
print(result.summary())


#画出数据和拟合线
fig, ax = plt.subplots(figsize=(8,8))          #图像格数的大小
ax.plot(xxx, yyy, 'o', label="data")
ax.plot(xxx, result.fittedvalues, 'r', label="OLS")
ax.legend(loc='best')


***

***
