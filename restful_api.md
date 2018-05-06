## 将 zabbix api restful 化

<!-- vim-markdown-toc GFM -->

* [1 rest_framework](#1-rest_framework)
    * [1.1 基本概念](#11-基本概念)
        * [Request 对象](#request-对象)
        * [Response 对象](#response-对象)
        * [Status Code 状态码](#status-code-状态码)
* [2 安装 rest_framework](#2-安装-rest_framework)
    * [2.1 安装](#21-安装)
    * [2.2 配置](#22-配置)
* [3 通过 API 获取的 zabbix 数据](#3-通过-api-获取的-zabbix-数据)
* [4 设置 viewset](#4-设置-viewset)
* [5 设置 router 以及 urls](#5-设置-router-以及-urls)

<!-- vim-markdown-toc -->

## 1 rest_framework
### 1.1 基本概念
#### Request 对象
REST framework 引入了一个扩展 HttpRequest 的请求对象，提供了更灵活的请求解析，Request 对象的核心功能是 request.data 属性，它类似于 request.POST，但是对于 Web APIs 更实用

> * request.POST  # 仅可处理表单数据，仅仅用于 post 请求。
> * request.data  # 处理任意数据， 可供 'POST', 'PUT' and 'PATCH' 请求使用。

#### Response 对象
REST framework 也引入了一个 response 对象，它是一种 TemplateResponse 类型，它渲染文本内容，并根据内容决定返回给客户端的数据类型

return Response(data)  # 通过客户端请求返回渲染的内容
#### Status Code 状态码
在你的视图中使用数字 http 状态码不利于阅读，它很容易让你不会注意到代码的错误，REST framework 为每个状态码提供了更加明确的标示，例如 HTTP_400_BAD_REQUEST 在 status 模块中，使用这个来代替数字是一个不错的方法
## 2 安装 rest_framework
### 2.1 安装
```
pip install djangorestframework
```
### 2.2 配置
vim zabbix_manager_web/settings.py 添加 `'rest_framework',` 到 INSTALLED_APPS 列表中

## 3 通过 API 获取的 zabbix 数据

通过 API 获取 zabbix 数据的话，不需要创建 django model 以及 django rest 的序列化

## 4 设置 viewset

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
