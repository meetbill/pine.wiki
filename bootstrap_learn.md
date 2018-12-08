# bootstrap 使用
## 1 ng-repeat 中的序号
```
[{$index+1}]
```
## 2 标签页
> * 使用 data-* 属性切换标签页
>   * data-toggle 告诉脚本当按钮被点击时该做什么，而 data-target 则告诉脚本点击时切换哪个部分。
>   * data-target 属性保存一个部分的 id。例如：data-target="#navbar-collapse”
例:
```
<div>
    <ul class="nav nav-tabs">
        <li class="active"><a data-target="#tab1" data-toggle="tab">tab1</a></li>
        <li><a data-target="#tab2" data-toggle="tab">tab2</a></li>
        <li><a data-target="#tab3" data-toggle="tab">tab3</a></li>
    </ul>
    <div class="tab-content">
        <div class="tab-pane active" id="tab1">11111</div>
        <div class="tab-pane" id="tab2">22222</div>
        <div class="tab-pane" id="tab3">33333</div>
    </div>
</div>
```
目前pine 中  li 标签中的 `<li><a data-target="#tab2" data-toggle="tab">tab2</a></li>` 加上 `href="#”`会有异常

即: 如 `<li><a href="#" data-target="#tab2" data-toggle="tab">tab2</a></li>`

程序中代码是在网页中打开此页面后，默认的标签页是第一个标签页（也就是 class="active"），在页面点击标签操作后，进行切换操作，这个时候对应的样式就会发生变化