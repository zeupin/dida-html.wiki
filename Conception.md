# 概念

## 元素（Element）
一个普通的HTML元素。

## 活动元素（ActiveElement）

活动元素（ActiveElement）是对普通元素（Element）的一个延伸。一个活动元素（ActiveElement），不仅包括元素本身（me），还包括它的包装元素（wrapper），前元素（before），后元素（after）以及子元素集合（children[]）。

常规的Element，build出来的outerHTML是`本元素 { 子元素集合 }`。

```
本元素
    子元素1
    子元素2
```

活动元素ActiveElement，build出来的outerHTML是`包装元素 { 前元素 + 本元素 { 子元素集合 } + 后元素 }`。

```
包元素
    包元素
        前元素
        本元素
            子元素1
            子元素2
        后元素
```

活动元素强调的是两个**主要元素间的关系**，而不是让人陷入无聊且繁琐的DOM树的层次调用。举个例子：

一个`Form`中有两个`input type="text"`表单域。那么，我们只要用：

```php
$input1 = ActiveElement::make('input', 'type="text"')->setID('id1')->setName('name1');
$input2 = ActiveElement::make('input', 'type="text"')->setID('id2')->setName('name2');

$form = ActiveElement::make('form');

$form->addChild($input1);  // 建立关联关系
$form->addChild($input2);  // 建立关联关系

echo PHP_EOL;
echo $form->build();
// <form>
//   <input type="text" id="id1" name="name1">
//   <input type="text" id="id2" name="name2">
// </form>

////////////////////////////////////////////////////////////////////////////
//
// 下面就开始玩高级的了 ^_^ 
//
////////////////////////////////////////////////////////////////////////////

$input1->wrap("div")->setClass("class1 class2");  // 我们把input1加个wrapper
$input2->wrap("div")->setClass("class3 class4");  // 我们把input2加个wrapper

echo PHP_EOL;
echo $form->build();  // form什么都不改，直接build
// <form>
//   <div class="class1 class2"><input type="text" id="id1" name="name1"></div>
//   <div class="class3 class4"><input type="text" id="id2" name="name2"></div>
// </form>
// 看，是不是感觉很拽？
```

看到没有，前端再复杂的各种wrapper，用这种方式都能轻松应对！

逻辑上，form还是认input1和input2为自己的子节点。即，`$form->children = [$input1, $input2]`。之所以能生成这种效果，关键在input1和input2上。input1执行wrap后，input1此时已经是 `div{input}`了。

