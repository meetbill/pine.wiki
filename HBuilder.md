## HBuilder

> * 【新建项目】新建-->web 项目
> * 【导入资源】右键项目-->导入-->常规-文件系统-->找到 bootstrap 目录并导入

## 配置 bootstrap

相对目录根据实际情况而定
```
<link rel="stylesheet" href="static/mylib/bootstrap/css/bootstrap.min.css">

 <!-- jQuery (necessary for Bootstrap's JavaScript plugins) -->
<script type="text/javascript" src="static/mylib/jquery/jquery.min.js"></script>
<script type="text/javascript" src="static/mylib/bootstrap/js/bootstrap.min.js"></script>
```

> * 使用 HBuilder 时，填写 html 文件的相对目录即可
> * django 项目中时，根据 `settings.py` 中 `STATIC_URL` 和 `STATICFILES_DIRS` 两项配置即可