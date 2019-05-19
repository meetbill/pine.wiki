## 环境安装
<!-- vim-markdown-toc GFM -->

* [1 virtualenv](#1-virtualenv)
* [2 django](#2-django)
    * [2.1 时区和语言设置](#21-时区和语言设置)
    * [2.2 设置管理密码](#22-设置管理密码)
    * [2.3 Django 重设 Admin 密码](#23-django-重设-admin-密码)

<!-- vim-markdown-toc -->

## 1 virtualenv
```
# 安装 virtualenv
pip install virtualenv

# 创建 virtualenv
virtualenv dev_env

# 激活 virtualenv
cd dev_env
source ./bin/activate

# 使用 pip 查看当前库，可以看到只有 3 个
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

## static 目录和 template 目录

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
ps: 初始化表时
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying sessions.0001_initial... OK
```
### 2.3 Django 重设 Admin 密码

django 设置用户是 python manage.py createsuperuser, 但是如果忘记密码，那么应该进入 shell 环境 下修改
```
python manage.py shell

from django.contrib.auth.models import User

user = User.objects.get(username='admin')
user.set_password('new_password')
user.save()
```
