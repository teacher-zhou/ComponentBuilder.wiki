## 简介
`ComponentBuilder` 一个 Blazor 组件框架，让你轻松地使用 `RenderTreeBuilder` 来创建组件库。

## 为什么要使用 RenderTreeBuilder 来创建组件？
`RenderTreeBuilder` 是 Blazor 组件的底层逻辑，可以编写复杂的逻辑代码来创建组件，比如动态 HTML 标记，动态 CSS 样式，动画效果。

## 为什么要使用 `ComponentBuilder`
`ComponentBuilder` 可以轻松地帮你完成一个组件的创建，只需要设置参数的特性，即可生效相应的 CSS 样式，包括事件和属性。
原生的 `RenderTreeBulder` 在创建组件时需要编写很多低效且重复的代码，因此，`ComponentBuilder` 将常用的方法进行了常规化封装，使其简单且强大，让你事半功倍。

> 它不是一个可用的组件库，它是可以让你轻松创建组件库的框架

### 示例和比较

以一个 `Button` 组件为例

* 使用 `Button.razor` 创建
```html
<button class="@(GetCssClass())" @attributes="@Attributes">
    @ChildContent
</button>

@code{
    [Parameter]public RenderFragment? ChildContent { get; set; }

    [Parameter]public string Color { get; set; }

    [Parameter]public bool Disabled { get; set; }

    [Parameter(CaptureUnmatchedValues=true)]public IDictionary<string, object> Attributes { get; set; }

    string GetCssClass()
    {
        var cssClassList = new List<string>();
        if(!string.IsNullOrEmpty(Color))
        {
            cssClassList.Add($"btn-{Color}");
        }

        if(Disabled)
        {
            cssClassList.Add("disabled");
        }

        return string.Join(" ", cssClassList);
    }
}
```
* 使用 `RenderTreeBuilder` 创建
```csharp
public class Button : ComponentBase
{
    [Parameter]public RenderFragment? ChildContent { get; set; }

    [Parameter]public string Color { get; set; }

    [Parameter]public bool Disabled { get; set; }

    [Parameter(CaptureUnmatchedValues=true)]public IDictionary<string, object> Attributes { get; set; }

    string GetCssClass()
    {
        var cssClassList = new List<string>();
        if(!string.IsNullOrEmpty(Color))
        {
            cssClassList.Add($"btn-{Color}");
        }

        if(Disabled)
        {
            cssClassList.Add("disabled");
        }

        return string.Join(" ", cssClassList);
    }

    protected override void BuildRenderTree(RenderTreeBuilder builder)
    {
        builder.OpenElement(0, "button");
        bullder.AddAttribute(1, "class", GetCssClass());
        builder.AddMultipleAttributes(2, Attributes);
        builder.AddContent(3, ChildContent);
        builder.CloseElement();
    }
}
```
* 使用 `ComponentBuilder` 创建

```csharp
[HtmlTag("button")]
public class Button : BlazorComponentBase, IHasChildContent
{
    [Parameter]public RenderFragment? ChildContent { get; set; }

    [Parameter][CssClass("btn-")]public string Color { get; set; }

    [Parameter][CssClass("disabled")]public bool Disabled { get; set; }
}
```
