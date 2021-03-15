# 已知道的BUG  

|  详情   | 解决方式              |
|  ----  | ----                 |
| 在渲染图形后再划线画不出来  | 暂无 |
| 使用Line控件后会渲染出错  | 暂无 |
|        |       |  

## 代码例子  

渲染图形出错示例

```cpp
auto &btn = win.add<Button>("HelloWorld");
auto &btn2 = win.add<Button>("HelloWorld");
//这样第二个按钮的背景和边框渲染不出来
```  

Line控件同理

### 去做

在每个控件渲染结束后加入  

```cpp
#ifndef NDEBUG
render.show_path_caches();
#endif
```
