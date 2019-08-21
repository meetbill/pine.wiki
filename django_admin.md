## Django Admin 管理工具


<!-- vim-markdown-toc GFM -->

* [1 Django admin](#1-django-admin)
    * [1.1 激活管理工具](#11-激活管理工具)
    * [1.2 使用管理工具](#12-使用管理工具)
    * [1.3 注册模型类](#13-注册模型类)
    * [自定义数据模型显示哪些字段信息](#自定义数据模型显示哪些字段信息)
* [2 simpleui](#2-simpleui)
    * [2.1 介绍](#21-介绍)

<!-- vim-markdown-toc -->

Django 提供了基于 web 的管理工具。

Django 自动管理工具是 django.contrib 的一部分。你可以在项目的 settings.py 中的 INSTALLED_APPS 看到它：

pine/pine/settings.py 文件代码：
```
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
)
```
django.contrib 是一套庞大的功能集，它是 Django 基本代码的组成部分。

## 1 Django admin

### 1.1 激活管理工具

通常我们在生成项目时会在 urls.py 中自动设置好，我们只需去掉注释即可。

配置项如下所示：

pine/pine/urls.py 文件代码：
```
# urls.py
from django.conf.urls import url
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
]
```
当这一切都配置好后，Django 管理工具就可以运行了。

### 1.2 使用管理工具
启动开发服务器，然后在浏览器中访问 http://127.0.0.1:8000/admin/，得到如下界面：


你可以通过命令 python manage.py createsuperuser 来创建超级用户，如下所示：
```
# python manage.py createsuperuser
Username (leave blank to use 'root'): admin
Email address: admin@runoob.com
Password:
Password (again):
Superuser created successfully.
```
### 1.3 注册模型类

在应用下的 admin.py 中注册模型类：告诉 Django 框架，根据注册的模型类来生成对应表管理页面：
```
# app01/admin.py:
from app01.models import Department, Employee

# 注册 Model 类
admin.site.register(Department)
admin.site.register(Employee)
```
### 自定义数据模型显示哪些字段信息

自定义模型管理类，作用：告诉 django 在生成的管理页面上显示哪些内容。
```
# app01/admin.py:
class DepartmentAdmin(admin.ModelAdmin):
    # 指定后台网页要显示的字段
    list_display = ["id", "name", "create_date"]


class EmployeeAdmin(admin.ModelAdmin):
    # 指定后台网页要显示的字段
    list_display = ["id", "name", "age", "sex", "comment"]


# 注册 Model 类
admin.site.register(Department, DepartmentAdmin)
admin.site.register(Employee, EmployeeAdmin)
```

## 2 simpleui

### 2.1 介绍

[simpleui](https://github.com/newpanjing/simpleui) 是一款基于 vue+element-ui 的 django admin 主题

> JS 框架
```
前端三大 JS 框架 Vue、React、AngularJS
```
> UI 框架
```
EasyUI
BootStrap
LayUI（和 Vue 等冲突）
ElementUI
```

