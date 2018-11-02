## REST framework 框架

<!-- vim-markdown-toc GFM -->

* [1 rest_framework](#1-rest_framework)
    * [1.1 快速上手](#11-快速上手)
    * [1.2 教程](#12-教程)
* [2 安装 rest_framework](#2-安装-rest_framework)
    * [2.1 安装](#21-安装)
    * [2.2 配置](#22-配置)
* [3 通过 API 获取的 zabbix 数据](#3-通过-api-获取的-zabbix-数据)
* [4 视图展示](#4-视图展示)
    * [4.1 传统方法](#41-传统方法)
    * [4.2 设置 viewsets](#42-设置-viewsets)
* [5 设置 router 以及 urls](#5-设置-router-以及-urls)

<!-- vim-markdown-toc -->

## 1 rest_framework
### 1.1 快速上手

> * [创建项目](https://github.com/meetbill/pine/wiki/rest_quickstart_project.md)
> * [序列化](https://github.com/meetbill/pine/wiki/rest_quickstart_serializers.md)
> * [视图](https://github.com/meetbill/pine/wiki/rest_quickstart_views.md)
> * [路由](https://github.com/meetbill/pine/wiki/rest_quickstart_urls.md)
> * [Settings](https://github.com/meetbill/pine/wiki/rest_quickstart_settings.md)
> * [测试API](https://github.com/meetbill/pine/wiki/rest_quickstart_testing.md)

### 1.2 教程

> * [序列化](https://github.com/meetbill/pine/wiki/rest_tutorial_serialization.md)
> * [Requests & Responses](https://github.com/meetbill/pine/wiki/rest_tutorial_req-resp.md)
> * [类视图](https://github.com/meetbill/pine/wiki/rest_tutorial_classview.md)
> * [认证和权限](https://github.com/meetbill/pine/wiki/rest_tutorial_auth-perms.md)
> * [关系和超链接](https://github.com/meetbill/pine/wiki/rest_tutorial_hyperlink.md)
> * [视图集合和路由](https://github.com/meetbill/pine/wiki/rest_tutorial_routers.md)
> * [coreapi](https://github.com/meetbill/pine/wiki/rest_tutorial_coreapi.md)

## 2 安装 rest_framework
### 2.1 安装
```
pip install djangorestframework
```
### 2.2 配置
vim zabbix_manager_web/settings.py 添加 `'rest_framework',` 到 INSTALLED_APPS 列表中

## 3 通过 API 获取的 zabbix 数据

通过 API 获取 zabbix 数据的话，不需要创建 django model 以及 django rest 的序列化

## 4 视图展示
### 4.1 传统方法

传统方法视图（view）使用函数视图和类视图

但是路由需要使用 django 原有路由

### 4.2 设置 viewsets

通过视图组（viewsets）可以实现自定义路由

例子：api/views.py
```
from rest_framework.response import Response
from rest_framework.viewsets import ViewSet

import zabbix

class HostView(ViewSet):
    """
    主机列表
    """
    def list(self, request, *args, **kwargs):
        return Response(zabbix.host_list())
```

## 5 设置 router 以及 urls

例子：api/urls.py

```
from django.conf.urls import url, include
from rest_framework import routers

import views

router = routers.DefaultRouter()
router.register(r'hosts',views.HostView,'hosts')

urlpatterns = [
    url(r'^', include(router.urls)),
    url(r'^auth/', include('rest_framework.urls'))
        ]

```
例子：zabbix_manager_web/urls.py
```
from django.conf.urls import url,include
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^api/', include('api.urls')),
]

```

[Django Rest Framework(认证、权限、限制访问频率)](https://www.cnblogs.com/huchong/p/8450353.html#_label1)