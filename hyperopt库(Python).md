### 一、作用
Hyperopt是一个Python库，结合MongoDB可以进行分布式调参，快速找到相对较优的参数。安装的时候需要指定dev版本才能使用模拟退火调参，也支持暴力调参、随机调参等策略。

### 二、安装
#### 1.pip 安装
```pip install hyperopt```

#### 2.额外安装
##### a.分布式调参
https://github.com/hyperopt/hyperopt/wiki/Installation-Notes（需要安装MongoDB才能使用全部功能，详情见附录）

##### b.安装hyperopt-sklearn（更好配合sklearn使用）
```
git clone https://github.com/hyperopt/hyperopt-sklearn.git
cd hyperopt
pip install -e 
```

### 三、文档
https://hyperopt.github.io/hyperopt/
http://hyperopt.github.io/hyperopt-sklearn/

### 四、示例
```python
import xgboost as xgb
from hyperopt import fmin, hp, tpe
from time import clock
import pandas as pd
import numpy as np
from sklearn.datasets import load_digits
from sklearn.externals.joblib import load,dump
from sklearn.metrics import f1_score


def load_data():
    iris = load_digits(n_class=2)

    x = iris.data
    y = iris.target

    print(set(y))

    df = pd.DataFrame(x)
    df[4] = y

    sample = df.sample(150)

    sample = sample.reset_index(drop=True)

    dtrain = sample[0:70]

    dval = sample[70:120]

    dtest = sample[120:150]

    # print(sample)

    return dtrain, dval, dtest


def tune_xgb(dtrain,dval,dtest):


    dtrain = xgb.DMatrix(dtrain.ix[:,[1,2,3]], label=dtrain[4])
    dvalid = xgb.DMatrix(dval.ix[:,[1,2,3]], label=dval[4])
    dtest = xgb.DMatrix(dtest.ix[:,[1,2,3]], label=dtest[4])

    def objective(args):
        params = {
            'objective': 'binary:logistic',
            # 'num_class':3,
            'eval_metric': 'logloss',
            'nthread': 4,
            'eta': args['learning_rate'],
            'colsample_bytree': args['colsample_bytree'],
            'max_depth': args['max_depth'],
            'subsample': args['subsample'],
            'silent':1,
        }

        watchlist = [(dtrain, 'train'), (dvalid, 'valid')]

        xgb1 = xgb.train(params, dtrain, 50, watchlist)

        pred_y = xgb1.predict(dtest)
        pred_y[pred_y >= 0.5] = 1
        pred_y[pred_y < 0.5] = 0
        test_y = dtest.get_label()

        f1 = f1_score(test_y,pred_y,average='binary')

        return f1


  # Searching space
    space = {
        'n_estimators': hp.quniform("n_estimators", 100, 200, 20),
        'learning_rate': hp.uniform("learning_rate", 0.01, 0.15),
        'max_depth': 8,
        'subsample': hp.uniform("subsample", 0.5, 0.9),
        'colsample_bytree': hp.uniform("colsample_bytree", 0.5, 0.9),
    }
    best_sln = fmin(objective, space, algo=tpe.suggest, max_evals=150)
    print(best_sln)


if __name__ == '__main__':
    dtrain, dval, dtest = load_data()
    tune_xgb(dtrain, dval, dtest)


```



### 五、附录
#### MongoDB的apt-get install方法
https://docs.mongodb.com/master/tutorial/install-mongodb-on-ubuntu/?_ga=2.28486140.1141213127.1498704951-1713412575.1498704951
#### Github
https://github.com/hyperopt/hyperopt;
https://github.com/Hyperopt/hyperopt-sklearn