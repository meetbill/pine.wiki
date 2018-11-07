## 登陆
<!-- vim-markdown-toc GFM -->

* [密码实现](#密码实现)
* [login_required](#login_required)
    * [login_required 流程](#login_required-流程)

<!-- vim-markdown-toc -->

## 密码实现

由于常用口令的 MD5 值很容易被计算出来，所以，要确保存储的用户口令不是那些已经被计算出来的常用口令的 MD5，这一方法通过对原始口令加一个复杂字符串来实现，俗称“加盐”：
```
def calc_md5(password):
    return get_md5(password + 'the-Salt')
```
经过 Salt 处理的 MD5 口令，只要 Salt 不被黑客知道，即使用户输入简单口令，也很难通过 MD5 反推明文口令。

## login_required
    ```
    from django.contrib.auth.decorators import login_required
    url(r'^$', login_required(TemplateView.as_view(template_name='index.html'))),
    ```
    login_required(function=None, redirect_field_name=REDIRECT_FIELD_NAME, login_url=None):

    REDIRECT_FIELD_NAME 默认值为 next

    若用户没有登录的话， 其将无法访问被装饰的视图，而是重定向到登录页面，这个登录页面可以使用 login_url 参数指定，并且可以接受命名 url 的方式，如：@login_required(login_url='login')，当然前提是要有相应的命名的 url。如果没有给定这个参数，将使用 settings.LOGIN_URL 的值。

### login_required 流程

> * [p_lib/django/contrib/auth/decorators.py login_required] GET / :用户没有登录
> * [p_lib/django/contrib/auth/decorators.py] GET /accounts/login/?next=/ :跳转到登录页面
> * [cas/views.py login] 
