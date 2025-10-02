## 响应式布局网页项目

本项目基于 **Flask** 后端框架与 **HTML5 + CSS3** 前端技术实现，采用 **响应式布局**（Flexbox + Grid），支持不同设备（PC、平板、移动端）的自适应显示。  

---

## 📌 项目结构
    house/
    │
    ├── api/ # 接口层，处理后端 API 请求
    ├── page/ # 页面逻辑，路由管理
    ├── static/ # 静态文件（CSS、JS、图片）
    ├── template/ # HTML 模板文件
    ├── utils/ # 工具类函数
    ├── venv/ # 虚拟环境
    │
    ├── app.py # 程序入口，注册蓝图与配置
    ├── config.py # 配置文件
    ├── models.py # 数据模型（如数据库ORM）

### 适用于已安装所有依赖的环境；生成当前 Python 环境下的所有包（包括项目未直接使用的依赖）。会固定版本号（如 flask==2.0.1），适合生产环境。
```
pip freeze > requirements.txt
```

## 使用 pipreqs（仅生成项目实际使用的依赖）
```
pip install pipreqs
```
## 当前目录的依赖文件， . 表示当前目录 --force 覆盖已有文件， . 表示项目的根目录
```
pipreqs . --encoding=utf8 --force
```
