容器组件，作用类似于 HTML 中的 div 元素。

# 常用属性
## Alignment
用于控制容器内元素的居中方式。
- Alignment.topLeft，左上对齐。
- Alignment.topLeft，靠上居中。
- Alignment.topRight，右上对齐。
- Alignment.center，上下左右居中。
- Alignment.bottomLeft，坐下对齐。
- Alignment.bottomCenter，靠下居中。
- Alignment.bottomRight，右下对齐。

## width
用于设置容器的宽度，值类型为 int 或 float。

## height
用于设置容器的高度，值类型为 int 或 float。

## padding
用于设置容器的内边距，语法 `padding: const EdgeInsets.fromLTRB(left, top, right, bottom)`，可根据需要依次设置左、上、右、下的内边距。

## margin
用于设置容器的内外边距，语法 `margin: const EdgeInsets.fromLTRB(left, top, right, bottom)`，可根据需要依次设置左、上、右、下的外边距。

## color
用于设置容器的背景色，语法 `color: Colors.lightBlueAccent` 或 `color: Color.fromARGB(a, r, g, b)`。

## decoration
用于设置容器的背景色（例如线性渐变）、border 等样式。语法如下：
```bash
decoration: BoxDecoration(
    gradient: LinearGradient(colors: [Colors.lightBlue, Colors.lightGreen, Colors.purple]),
    border: Border.all(color: Colors.red, width: 2)
)
```
这些是 Container Widget 中部分常用的属性及用法。