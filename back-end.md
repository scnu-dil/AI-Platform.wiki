# AI-Platform 后台部分
> 更新于 manager.py

# 添加功能模块


1.于manager.py文件中添加恰当的路由及视图函数

```
@app.route('/api/nlp')
def home:
  
```

2.将对应的前端模块代码中交互部分的地址修改为本地地址以方便进行调试
```
# 由于交互部分采用ajax异步方式，因此可参考已有代码进行开发；
# 若有更合适的方式，亦可另辟蹊径进行开发
const path = 'http://127.0.0.1:5000/api/nlp'
```
3.本地开发调试无误后进入服务器进行部署，此时只需将第2步骤的地址更改为服务器地址即可。

4.为了方便后来者的开发，请务必将虚拟坏境中（venv）新安装的模块包存入requirements.txt文件中
```
# 进入AI-Platform文件
pip freeze > requirements.txt
```