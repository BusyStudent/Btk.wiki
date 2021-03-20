# 已知道的BUG  

|  详情   | 解决方式              |
|  ----  | ----                 |
| 使用渲染器的cliprect功能后渲染图形出错  | 暂无 |
| 在Windows上IME窗口调不出来 应该是SDL的锅| 暂无|  

## 代码例子  

渲染图形出错示例

```cpp
auto cliprect = render.get_cliprect();
render.set_cliprect(rect);

//渲染中

render.set_cliprect(cliprect);

//这边画rect铁定出错

```  

只好暂时在使用cliprect前后分别save和restore去保护上下文

### 去做

找到cliprect方法出错的具体原因  
在Windows上自己实现IME的逻辑  

```cpp
#ifndef NDEBUG
render.show_path_caches();
#endif
```
