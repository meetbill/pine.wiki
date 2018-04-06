## 环境安装

### 1 virtualenv
```
# 安装 virtualenv
pip install virtualenv

# 创建 virtualenv
virtualenv dev_env

# 激活 virtualenv
cd dev_env
source ./bin/activate

# 使用 pip 查看当前库,可以看到只有 3 个 
pip list

# 关闭 virtualenv 则使用 deactivate
```
## 2 django

```
## 安装
pip install django==1.11

## 创建项目
django-admin startproject pine
cd pine/

## 设置权限
vim pine/settings.py 设置 ALLOWED_HOSTS = ["*"]

## 创建应用
python manage.py startapp api
vim pine/settings.py 添加 'api', 到 INSTALLED_APPS 列表中

## static 目录和template 目录

```
### 2.1 时区和语言设置

setting.py

> * LANGUAGE_CODE = 'zh-Hans’
> * TIME_ZONE = 'Asia/Shanghai’

### 2.2 设置管理密码
```
// 初始化表
python manage.py makemigrations
python manage.py migrate
// 创建管理用户	
python manage.py createsuperuser
(admin qwer1234)
```