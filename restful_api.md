## restful_api
将 zabbix api restful 化

zabbix_manager_web 的数据分为3类

> * [X] 通过 API 获取的 zabbix 数据
> * [ ] 存储在 django 数据库中的数据
> * [ ] 存储在 zabbix 的 mysql 中的数据

<!-- vim-markdown-toc GFM -->
* [1 安装 rest_framework](#1-安装-rest_framework)
    * [1.1 安装](#11-安装)
    * [1.2 配置](#12-配置)
* [2 通过 API 获取的 zabbix 数据](#2-通过-api-获取的-zabbix-数据)
* [3 设置 viewset](#3-设置-viewset)
* [4 设置 router 以及 urls](#4-设置-router-以及-urls)

<!-- vim-markdown-toc -->

## 1 安装 rest_framework
### 1.1 安装
```
pip install djangorestframework
``` 
### 1.2 配置
vim zabbix_manager_web/settings.py 添加 `'rest_framework',` 到 INSTALLED_APPS 列表中

## 2 通过 API 获取的 zabbix 数据

通过 API 获取 zabbix 数据的话，不需要创建 django model 以及 django rest 的序列化

## 3 设置 viewset

例子:api/views.py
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

## 4 设置 router 以及 urls

例子:api/urls.py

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
例子:zabbix_manager_web/urls.py
```
from django.conf.urls import url,include
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^api/', include('api.urls')),
]

```
