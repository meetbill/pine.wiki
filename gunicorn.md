## gunicorn

<!-- vim-markdown-toc GFM -->
* [1 处理静态文件](#1-处理静态文件)
	* [1.1 新增 STATIC_ROOT 项](#11-新增-static_root-项)
	* [1.2 聚集静态文件](#12-聚集静态文件)
	* [1.3 处理静态文件](#13-处理静态文件)
		* [1.3.1 方法1](#131-方法1)
		* [1.3.2 方法2](#132-方法2)

<!-- vim-markdown-toc -->
# 1 处理静态文件

在用 Gunicorn 跑 Django 的时候,比较郁闷的是静态文件的处理,即使在 settings 设置 DEBUG=True,静态文件也不会正常显示.生产环境下一般不会裸跑 Gunicorn,一般都会在前面放一个 Nginx 反代到 Gunicorn,而静态文件直接交给 Nginx处理.

怎么样设置 wsgi 才能正常处理静态文件呢.这里总结下处理这个问题的经验.

## 1.1 新增 STATIC_ROOT 项
首先 settings.py 中新增 STATIC_ROOT 项
```
STATIC_ROOT = os.path.join(BASE_DIR, 'collect_static')
```
## 1.2 聚集静态文件
执行`python manage.py collectstatic` 此命令会自动创建 `collect_static` 文件夹，并把静态文件全部复制文件夹中。

## 1.3 处理静态文件
### 1.3.1 方法1
此方法不推荐

强制使用 Django 的静态文件处理器,通过 `python manage.py runserver` 的时候,如果 DEBUG=True,Django 会自动加载自带的静态文件处理器,但是在 Gunicorn 下,这个设置会失效,我们可以强制使用 Django 自带的静态文件处理器.

```python
from django.views.static import serve
from django.conf import settings

if not settings.DEBUG:
    urlpatterns += [url(r'^static/(?P<path>.*)$', serve,{'document_root': settings.STATIC_ROOT})]
```

### 1.3.2 方法2

`Whitenoise`专门用来处理`wsgi app`静态文件的库,不用过多的设置,只要在 app 前加一个中间件就能正常处理静态文件了,并且还支持压缩缓存等强大的功能.

在 项目名/wsgi.py 下加上 Whitenoise 的中间件:

```python
import os

from django.core.wsgi import get_wsgi_application

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "pine.settings")

application = get_wsgi_application()

# add
from whitenoise.django import DjangoWhiteNoise
application = DjangoWhiteNoise(application)
```

然后愉快的运行 Gunicorn 吧,静态文件的问题就解决了.