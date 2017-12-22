## angularjs
<!-- vim-markdown-toc GFM -->
* [1 下载](#1-下载)
* [2 配置](#2-配置)
    * [2.1 template 输出网页](#21-template-输出网页)
        * [2.1.1 django url 配置](#211-django-url-配置)
        * [2.1.2 设置 template 目录](#212-设置-template-目录)
        * [2.1.3 编写 html 文件](#213-编写-html-文件)
        * [2.1.4 查看运行效果](#214-查看运行效果)

<!-- vim-markdown-toc -->
路由、模板交给 angular 处理

`注` 以下实践记录中
> * 新加的记录后面加着`##`
> * 修改的记录后面加着`#*`

## 1 下载
[angularjs 下载](https://code.angularjs.org/)

## 2 配置
### 2.1 template 输出网页
#### 2.1.1 django url 配置

例子：project/zabbix_manager_web/urls.py

```
from django.conf.urls import url,include
from django.contrib import admin

from django.views.generic import TemplateView ##

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^api/', include('api.urls')),
    url(r'^$', TemplateView.as_view(template_name='index.html')),##
]
```
#### 2.1.2 设置 template 目录

例子: project/zabbix_manager_web/settings.py

在 settings.py 设置默认搜索 project 目录下的 templates 目录，并在 project 目录下创建 templates 目录

```
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR+"/templates"], #*
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```
#### 2.1.3 编写 html 文件

例子: project/templates/index.html

```
<html>
<body>
meetbill
</body>
</html>
```

#### 2.1.4 查看运行效果

```
#python manage.py runserver 0.0.0.0:8888
```
