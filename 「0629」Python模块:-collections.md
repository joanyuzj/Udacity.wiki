Python作为一个“内置电池”的编程语言，标准库里面拥有非常多好用的模块。比如今天想给大家 介绍的 `collections` 就是一个非常好的例子。

# 基本介绍
我们都知道，Python拥有一些内置的数据类型，比如`str`, `int`, `list`, `tuple`, `dict`等， `collections`模块在这些内置数据类型的基础上，提供了几个额外的数据类型：

* `namedtuple()`: 生成可以使用名字来访问元素内容的tuple子类
* `deque`: 双端队列，可以快速的从另外一侧追加和推出对象
* `Counter`: 计数器，主要用来计数
* `OrderedDict`: 有序字典
* `defaultdict`: 带有默认值的字典

## defaultdict
我们都知道，在使用Python原生的数据结构dict的时候，如果用` d[key] `这样的方式访问， 当指定的key不存在时，是会抛出KeyError异常的。

但是，如果使用defaultdict，只要你传入一个默认的工厂方法，那么请求一个不存在的key时， 便会调用这个工厂方法使用其结果来作为这个key的默认值。

    # -*- coding: utf-8 -*-
    from collections import defaultdict

    members = [
        # Age, name
        ['male', 'John'],
        ['male', 'Jack'],
        ['female', 'Lily'],
        ['male', 'Pony'],
        ['female', 'Lucy'],
    ]

    result = defaultdict(list)
    for sex, name in members:
        result[sex].append(name)

    print result

    # Result:
    defaultdict(<type 'list'>, {'male': ['John', 'Jack', 'Pony'], 'female': ['Lily', 'Lucy']})

