
### __missing__方法
在dict的子类中实现 `__missing__(self, key)`方法，如果key不在dict中，则会调用`__missing__(self, key)`方法
```python
class CustomDict(dict):
    def __missing__(self, key):
        self[key] = value = []
        return value


m_d = CustomDict()
m_d['a'].append(1)
m_d['a'].append(1)
```

Python2.5 以后增加了`defaultdict`，可完成同上代码相似的功能。
要注意的是，这种形式的默认值(包括`defaultdict`)只有在通过`dict[key]`或者`dict.__getitem__(key)`访问的时候才有效
