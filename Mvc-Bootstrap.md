# Saya.Mvc.Bootstrap

这个包是对Bootstrap的MVC/Razor Pages封装.

针对Bootstrap版本为`5.x`


## Tag Helper

首先在`_ViewImports.cshtml`中添加以下内容：
``` razor
@addTagHelper *, Saya.Mvc.Bootstrap
```

### Alert

- 支持Tag:
  - `saya-alert`
  - `div`

``` razor
<saya-alert class="mb-3">
    <p class="mb-1">Hello , Meow</p>
</saya-alert>
```

使用`saya-alert` Tag时，默认风格为`Primary`.

<br>

``` razor
<div alert-style="Primary" class="mb-3">
    <p class="mb-1">Meow</p>
</div>
```

使用`div` Tag并指定`alert-style`属性时，效果相同。

<br>

#### Dismissible

``` razor
<div alert-style="Primary" class="mb-3" dismissible>
    <p class="mb-1">Meow</p>
</div>
```

使用`dismissible`属性为Alert添加可关闭按钮。

