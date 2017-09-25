# iOS应用外观主题调研

## 第三方框架对比

|       | NUI        | UISS         | Chamelon     |
| :-:   | :---------:| :---------:  | :----------: |
定义方式 | 主题文件     | 主题文件      | 代码          |
定义语法 | CSS         | JSON         | \            |
实时更新 | 支持        | 支持          | 不支持        |
实现    | 分类+属性设置 | UIAppearance | UIAppearance |
CocoaPods| 支持       | 不支持        | 支持          |
||

### NUI

GitHub: https://github.com/tombenner/nui

一个主题可以使用一个.nss文件定义，格式类似CSS：

```CSS
@secondaryBackgroundColorTop: #FCFCFC;
@secondaryBackgroundColorBottom: #F9F9F9;
@primaryBorderColor: #A2A2A2;
@primaryBorderWidth: 1;

BarButton {
    background-color: @primaryBackgroundColor;
    background-color-highlighted: #CCCCCC;
    border-color: @primaryBorderColor;
    border-width: @primaryBorderWidth;
    corner-radius: 7;
    font-name: @secondaryFontNameBold;
    font-color: @primaryFontColor;
    font-color-disabled: @secondaryFontColor;
    font-size: 13;
    text-shadow-color: clear;
}
Button {
    background-color-top: #FFFFFF;
    background-color-bottom: @primaryBackgroundColorBottom;
    height: 37;
    corner-radius: 7;
    exclude-views: UIAlertButton;
    exclude-subviews: UITableViewCell,UITextField;
}
```

#### nss文件的特点包括：

> NUI的语法解析器支持定义变量，支持区分多媒体（@media (device:iphone)）
>
> 对UI控件可以单独定义
>
> 支持定义的属性 也都是UIView或BarItem支持的属性
>
> 选择器的名称是一个标志符，nuiClass是动态绑定到控件类上的属性，让某一空间使用某一选择器的样式可以写做：

```Objective-C
    myButton.nuiClass = @"LargeButton"
```

#### 工作原理概述

* NUI对标准控件进行了统一的扩展，在分类中基于运行时替换了didMoveToWindow方法，在其中进行渲染；
* 每个控件对应一个渲染器，按照之前解析出的属性值，直接设置视图的属性；
* 对于特定控件还替换了其它方法；
* 至于支持实时更新，是因为NUIFileMonitor类包含一个dispatch_source_t定时器，一直在监视格式文件是否被编辑，编辑事件触发后，重新加载文件数据，重新设置属性，并使用[CATransaction flush]提交修改；

### UISS

GitHub: https://github.com/robertwijas/UISS

UISS同样是使用文件定义一套完整的应用主题，定义格式为JSON，例如：

```JSON
{
    "Variables": {
        "tint":"#022944"
    },
    "UITabBar": {
        "tintColor": "$tint",
        "selectedImageTintColor": "red",
        "UITabBarItem": {
            "titleTextAttributes:normal": {
                "textColor": "lightGray"
            },
            "titleTextAttributes:selected": {
                "textColor": "white"
            }
        }
    },
    "UINavigationBar": {
        "tintColor": "$tint"        
    },
    "UISSDemoFirstViewController": {
        "UIButton": {
            "backgroundImage:normal": ["button-background-normal", [0,10,0,10]],
            "backgroundImage:highlighted": ["button-background-highlighted", [0,10,0,10]],
            "titleColor:normal": ["white", 0.8],
            "titleColor:highlighted": "white",
            "titleEdgeInsets": [1,0,0,0],
            "UILabel": {
                "font": ["Copperplate-Bold", 18]
            }
        }
    }
}
```

由上面的主题JSON文件可以看出，外观定义的层级与应用的层级是一致的，例如键`UINavigationBar`对应的值，定义了应用中所有的`UINavigationBar`及其子类的样式，除非被重载；键`UISSDemoFirstViewController`被称为`组`，其值中定义的`UIButton`的样式，显然只在该`组`下有效；
同样的，UISS也支持变量，全部定义在`Variables`键下，并通过`<$+变量名>`的方式在文件中引用；

#### 工作流

* 加载主题文件
* 解析主题文件
* 应用主题属性值

#### 解析

UISS的实现总的来说包括两个方面，一方面是对文件进行解析，能正确转化成可以进一步处理的格式；另一个方面是实现方法的正确调用；
解析操作总来说分为三种类型：

* 全局变量
* 类型，转换为`Class`
* 属性，转化为`NSInvocation`的参数

#### UISS的特点

> 项目的全部外观都定义在UISS文件中
>> 基于此，UISS不再需要写任何外观定义的代码
>>
>> 外观文件本身的定义，与代码具有耦合性
>
> UISS外观文件使用JSON格式，是简单易读的
>> 并且对`CGSize`，`CGRect`等结构进行了优化，可以使用数组来定义
>>
>> UISS支持对UIControl的不同状态的表达，不同状态使用`:`作为后缀区分
>
> 最终的渲染，是通过UIAppearance实现的
>> UISS使用`NSInvocation`进行OC方法的调用，避免了运行时劫持；
>
> UISS解析主题文件后，可以生成对应的代码，所以，可以仅仅用来生成代码，而不必须要把它引入到项目中；
>
> UISS支持主题文件配置在服务器端

### Chameleon

GitHub: https://github.com/ViccAlexander/Chameleon

Chameleon，顾名思义，最擅长的不是进行主题的渲染，而是色彩的处理，具体的特性有：

* 24种扁平化配色，每种有明暗两款
* 根据背景色，调节对比度最高的字体颜色
* 全局应用主题
* 对任意颜色进行明暗处理
* 从图片中生成颜色
* 支持Hex，渐变色，storyboard 取色板插件，Xcode 快速帮助文档...

#### 主题设置原理

> Chameleon也是通过UIAppearance进行控件的样式设置，实现方式就是，对每一种控件定义颜色设置；因此没什么复杂的逻辑和运行时处理；所以，通过Chameleon进行主题设置，只要一行代码就够了。

```Objective-C
+ (void)setGlobalThemeUsingPrimaryColor:(UIColor *)primaryColor
                    withSecondaryColor:(UIColor *)secondaryColor
                        usingFontName:(NSString *)fontName
                        andContentStyle:(UIContentStyle)contentStyle;
```

> 灵活性不够，最多也就只支持三个参数的传递；对于一个设计上并不统一的App，往往满足不了需求，但这显然不是框架的问题；而且可以通过重载解决；

Chameleon给出了一个很好的示例：实现统一的应用主题配色最主要的，是要有一套统一的配色方案，这样，即便是对每一个控件进行定义，也并不复杂，代码量也很少，处理额外特殊情况的代码量更少；