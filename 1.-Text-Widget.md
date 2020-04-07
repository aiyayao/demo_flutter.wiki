文本组件。

# 常用属性
## TextAlign
用于多行文本时的对齐方式。
```bash
TextAlign.left          // 靠左（默认）。
TextAlign.center    // 居中。
TextAlign.right       // 靠右。
TextAlign.start       // 将文本对齐容器的前边缘。对于从左到右的文本（TextDirection.ltr），这是左边缘。对于从右到左的文本（TextDirection.rtl），这是右边缘。
TextAlign.end        // 在容器的后沿上对齐文本。对于从左到右的文本（TextDirection.ltr），这是右边缘。对于从右到左的文本（TextDirection.rtl），这是左边缘。
TextAlign.justify    // 两端对齐。
```

## maxLines
多行文本中，用于控制可显示文本的行数。语法：`maxLines: xxx`，显示几行填写相应数字即可。

## TextOverflow
超出文本的显示方式。
```bash
TextOverflow.clip        // 截断显示。
TextOverflow.ellipsis  // 省略号显示。
TextOverflow.fade      // 渐变显示。
TextOverflow.visible   // 可见（默认）。
```

## TextStyle
用于控制文本样式。常用的包括：`fontSize`, `color`, `decoration`, `decorationColor`, `decorationStyle`。
1. `fontSize`，用于设置文本大小，数据类型：int/float。
2. `color`，用于设置文本颜色，语法：`Color.fromARGB(255, 255, 125, 125)`，其中，ARGB 值的范围均为：0～255。
3. `decoration`，用于设置文本修饰。   
   - `TextDecoration.lineThrough`，删除线。
   - `TextDecoration.none`，无任何修饰（默认）。
   - `TextDecoration.overline`，上划线。
   - `TextDecoration.underline`，下划线。
4. `decorationColor`，用于设置文本修饰颜色，用法同`color`。
5. `decorationStyle`，文本修饰类型。
   - `TextDecorationStyle.dashed`， 虚线。
   - `TextDecorationStyle.dotted`，点状线。
   -  `TextDecorationStyle.double`，双实线。
   - `TextDecorationStyle.solid`，实线（默认）。
   - `TextDecorationStyle.wavy`，波浪线。

这些是 Text Widget 中部分常用的属性及用法，可类比 CSS 中的样式写法来记忆。

