
Python 2.2 统一了类型和类， 所有的内建类型现在也都是类， 在这基础之上， 原来的所谓内建转换函数象`int()`, `type()`, `list()` 等等， 现在都成了工厂函数。 也就是说虽然他们看上去有点象函数， 实质上他们是类。当你调用它们时， 实际上是生成了该类型的一个实例， 就象工厂生产货物一样。 

下面这些大家熟悉的工厂函数在老的Python 版里被称为内建函数： 
`int(), long(), float(), complex() `
`str(), unicode(), basestring() `
`list(), tuple() `
`type() `

以前没有工厂函数的其他类型，现在也都有了工厂函数。除此之外，那些支持新风格的类的全新的数据类型，也添加了相应的工厂函数。下面列出了这些工厂函数： 
`dict() `
`bool() `
`set(), frozenset() `
`object() `
`classmethod() `
`staticmethod() `
`super() `
`property() `
`file()`

_defaultdict _
_dict subclass that calls a factory function to supply missing values。_

这是一个简短的解释

`defaultdict`属于内建函数`dict`的一个子类，调用工厂函数提供缺失的值。

defaultdict可以接受一个内建函数list作为参数。其实呢，`list()`本身是内建函数，但是再经过更新后，python里面所有东西都是对象，所以list改编成了类，引入list的时候产生一个类的实例。