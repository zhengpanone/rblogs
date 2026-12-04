================
迭代器
================

.. contents:: 目录
   :depth: 3
   :local:

|image1|

三种迭代器类型
====================

Iter
>>>>>>>>>>>>>>>>>>>

Iter:不可变迭代器， :bdg-primary:`借用元素` ， 方法：``iter()`` 返回 ``Iter`` 类型 

.. code-block:: rust

   std::slice::Iter<'a, T>

每次迭代返回 ``&'a T``，不能通过迭代器修改元素。


特点：

- 不转移所有权。
- 不允许修改元素。
- 原集合可以继续使用。
- Item 类型为 &T。

IterMut
>>>>>>>>>>>>>>>>>>>

IterMut:可变迭代器， :bdg-success:`可变借用` ， 方法：``iter_mut()`` 返回 ``IterMut`` 类型 

.. code-block:: rust

   std::slice::IterMut<'a, T>

每次迭代返回 ``&'a mut T``，可以修改原集合中的元素。

特点：

- 不转移所有权。
- 可以修改元素。
- Item 类型为 &mut T。

IntoIter
>>>>>>>>>>>>>>>>>>>

IntoIter:所有权迭代器， :bdg-danger:`获取所有权`  ， 方法：``into_iter()`` 返回 ``IntoIter`` 类型 

.. code-block:: rust

   std::vec::IntoIter<T>

每次迭代返回 ``T``，迭代器拥有集合中的元素。

特点：

- 获取集合元素的所有权。
- Item 类型为 T。
- 原集合不能继续使用。
  

三种迭代器的实际类型
>>>>>>>>>>>>>>>>>>>>>>>>>

我们通过代码观察它们的类型：

.. code-block:: rust

   use std::any::type_name_of_val;

   fn main() {
      let mut numbers = vec![1, 2, 3];

      // 不可变迭代器
      let iter = numbers.iter();
      println!("{}", type_name_of_val(&iter));

      // 可变迭代器
      let iter_mut = numbers.iter_mut();
      println!("{}", type_name_of_val(&iter_mut));

      // 所有权迭代器
      let iter = numbers.into_iter();
      println!("{}", type_name_of_val(&iter));
   }

输出类型：

.. code-block:: text

   std::slice::Iter<i32>
   std::slice::IterMut<i32>
   alloc::vec::into_iter::IntoIter<i32>

适配器迭代器
=========================

map：转换元素
>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![1, 2, 3, 4, 5];

      let result: Vec<i32> = numbers
         .iter()
         .map(|x| x * 2)
         .collect();

      println!("{:?}", result);
   }
   // [2, 4, 6, 8, 10]

filter：过滤元素
>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![1, 2, 3, 4, 5, 6];

      let result: Vec<&i32> = numbers
         .iter()
         .filter(|x| **x % 2 == 0)
         .collect();

      println!("{:?}", result);
   }
   // [2, 4, 6]

``filter`` 只保留满足条件的元素。

这里的 ``**x`` 是因为 ``filter`` 的闭包参数会多一层引用。

filter_map：过滤并转换
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let values = vec!["10", "20", "abc", "30"];

      let numbers: Vec<i32> = values
         .iter()
         .filter_map(|x| x.parse::<i32>().ok())
         .collect();

      println!("{:?}", numbers);
   }
   // [10, 20, 30]

flat_map：展开嵌套集合
>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![vec![1, 2], vec![3, 4], vec![5, 6]];

      let result: Vec<i32> = numbers
         .iter()
         .flat_map(|x| x.iter())
         .copied()
         .collect();

      println!("{:?}", result);
   }
   // [1, 2, 3, 4, 5, 6]

enumerate：获取索引
>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let names = vec!["张三", "李四", "王五"];

      for (index, name) in names.iter().enumerate() {
         println!("{}: {}", index, name);
      }
   }

   // 0: 张三
   // 1: 李四
   // 2: 王五


zip：组合两个迭代器
>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let names = vec!["张三", "李四", "王五"];
      let ages = vec![20, 25, 30];

      let result: Vec<_> = names
         .iter()
         .zip(ages.iter())
         .collect();

      println!("{:?}", result);
   }
   // [("张三", 20), ("李四", 25), ("王五", 30)]

注意： ``zip`` 以较短的迭代器为准。

chain：连接迭代器
>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let a = vec![1, 2, 3];
      let b = vec![4, 5, 6];

      let result: Vec<_> = a
         .into_iter()
         .chain(b)
         .collect();

      println!("{:?}", result);
   }
   // [1, 2, 3, 4, 5, 6]

take 与 skip
>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![1, 2, 3, 4, 5, 6];

      let first_three: Vec<_> = numbers
         .iter()
         .take(3)
         .collect();

      let skip_three: Vec<_> = numbers
         .iter()
         .skip(3)
         .collect();

      println!("{:?}", first_three);
      println!("{:?}", skip_three);
   }

   // [1, 2, 3]
   // [4, 5, 6]

peekable：查看下一个元素
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![10, 20, 30];

      let mut iter = numbers.iter().peekable();

      println!("当前元素: {:?}", iter.next());
      println!("下一个元素: {:?}", iter.peek());
      println!("下一个元素: {:?}", iter.next());
   }

``peek()`` 可以查看下一个元素，但不消费它。

消费迭代器
=========================

collect：收集数据
>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   let numbers = vec![1, 2, 3];

   let result: Vec<i32> = numbers
      .iter()
      .map(|x| x * 2)
      .collect();

collect() 可以将迭代器转换为不同集合。

例如：

.. code-block:: rust

   let set: std::collections::HashSet<i32> =
      vec![1, 2, 3, 2].into_iter().collect();


sum：求和
>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   let numbers = vec![1, 2, 3, 4, 5];
   let total: i32 = numbers.iter().sum();
   println!("{}", total);


结果：15。

fold：累积计算
>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![1, 2, 3, 4, 5];

      let total = numbers
         .iter()
         .fold(0, |acc, x| acc + x);

      println!("{}", total);
   }

count
>>>>>>>>>>>>>>>>>>>>>

for_each
>>>>>>>>>>>>>>>>>>>>>

常用适配器总表
=======================

.. list-table:: Rust 常用迭代器适配器
   :header-rows: 1
   :widths: 20 50 30

   * - 方法
     - 作用
     - 返回类型
   * - ``map``
     - 对元素进行一对一转换
     - ``Map``
   * - ``filter``
     - 根据谓词保留元素
     - ``Filter``
   * - ``filter_map``
     - 过滤并同时完成转换
     - ``FilterMap``
   * - ``flat_map``
     - 将每个元素展开为迭代器并摊平
     - ``FlatMap``
   * - ``flatten``
     - 直接展开嵌套的迭代器结构
     - ``Flatten``
   * - ``enumerate``
     - 为元素附加从 0 开始的索引
     - ``Enumerate``
   * - ``zip``
     - 将两个迭代器按位置成对组合
     - ``Zip``
   * - ``chain``
     - 按顺序连接两个迭代器
     - ``Chain``
   * - ``take``
     - 只取前 N 个元素
     - ``Take``
   * - ``skip``
     - 跳过前 N 个元素
     - ``Skip``
   * - ``peekable``
     - 允许预先查看下一个元素而不消耗它
     - ``Peekable``
   * - ``inspect``
     - 在迭代过程中观察元素（常用于调试）
     - ``Inspect``

- **惰性机制**：``map``、``filter``、``take`` 等适配器在创建时仅构造
  新的迭代器结构体，不会立即遍历底层数据。
- **驱动方式**：必须配合消费者（如 ``collect()``、``fold()``、
  ``for`` 循环）才能真正执行计算。
- **零成本抽象**：Release 模式下，多层适配器通常会被内联、融合为
  单一循环，性能接近手写 ``for`` 循环。

自定义迭代器
========================

实现一个从 1 到 N 的整数迭代器
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   struct Counter {
      current: u32,
      max: u32,
   }

   impl Counter {
      fn new(max: u32) -> Self {
         Self {
               current: 0,
               max,
         }
      }
   }

   impl Iterator for Counter {
      type Item = u32;

      fn next(&mut self) -> Option<Self::Item> {
         if self.current < self.max {
               self.current += 1;
               Some(self.current)
         } else {
               None
         }
      }
   }

   fn main() {
      let counter = Counter::new(5);

      for number in counter {
         println!("{}", number);
      }
   }

输出

.. code-block:: text

   1
   2
   3
   4
   5

关键在于：

.. code-block:: rust

   impl Iterator for Counter {
      type Item = u32;

      fn next(&mut self) -> Option<Self::Item> {
         // 自定义迭代逻辑
      }
   }

只要实现 Iterator Trait，就可以使用 Rust 提供的大量迭代器方法。


Iterator 底层原理与源码分析
===================================

这是从会使用迭代器到真正理解迭代器的关键。

惰性求值
>>>>>>>>>>>>>>>>>>>>>>

观察下面的代码：

.. code-block:: rust

   fn main() {
      let numbers = vec![1, 2, 3];

      let iter = numbers.iter().map(|x| {
         println!("正在处理: {}", x);
         x * 2
      });

      println!("迭代器已经创建");

      drop(iter);
   }

输出：

.. code-block:: text

   迭代器已经创建

为什么没有打印元素？

因为：

.. code-block:: rust

   numbers.iter().map(...)


仅仅创建了一个新的迭代器对象。

并没有调用 ``next()``。

只有消费迭代器，闭包才会执行。

例如：

.. code-block:: rust

   let result: Vec<_> = numbers
      .iter()
      .map(|x| x * 2)
      .collect();


``collect()`` 会驱动迭代器执行。

官方文档明确指出，迭代器和适配器都是惰性的，只有消费时才会实际处理元素。

map 的底层原理
>>>>>>>>>>>>>>>>>>>>>>

我们简化实现一个自己的 Map 迭代器：

.. code-block:: rust

   struct MyMap<I, F> {
      iter: I,
      f: F,
   }

   impl<I, F, B> Iterator for MyMap<I, F>
   where
      I: Iterator,
      F: FnMut(I::Item) -> B,
   {
      type Item = B;

      fn next(&mut self) -> Option<Self::Item> {
         self.iter.next().map(&mut self.f)
      }
   }

   fn main() {
      let numbers = vec![1, 2, 3];

      let iter = numbers.into_iter();

      let mut my_map = MyMap {
         iter,
         f: |x| x * 10,
      };

      println!("{:?}", my_map.next());
      println!("{:?}", my_map.next());
      println!("{:?}", my_map.next());
      println!("{:?}", my_map.next());
   }


输出：

.. code-block:: rust

   Some(10)
   Some(20)
   Some(30)
   None


这个例子说明了：

- Map 迭代器内部持有原始迭代器。
- Map 迭代器内部持有一个闭包。
- 每次调用 next，先从原迭代器获取元素。
- 然后调用闭包转换元素。
- 最后返回转换后的元素。
  
这就是标准库 ``Map`` 适配器的核心设计思想。

fold：累积器原理
>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

   fn main() {
      let numbers = vec![1, 2, 3, 4, 5];

      let total = numbers
         .iter()
         .fold(0, |acc, x| acc + x);

      println!("{}", total);
   }

执行过程：
|image2|

最终结果：

.. code-block:: text

   15

fold 的核心逻辑：

.. code-block:: rust

   fn fold<B, F>(self, init: B, mut f: F) -> B
   where
      Self: Sized,
      F: FnMut(B, Self::Item) -> B;

collect 的底层原理
>>>>>>>>>>>>>>>>>>>>>>>>>

collect() 并不是简单地把元素放进 Vec。

它依赖另一个非常重要的 Trait：

.. code-block:: rust

   FromIterator<T>


核心定义可以理解为：

.. code-block:: rust

   pub trait FromIterator<A> {
      fn from_iter<T: IntoIterator<Item = A>>(
         iter: T
      ) -> Self;
   }

因此：

.. code-block:: rust

   let result: Vec<i32> = numbers
      .into_iter()
      .map(|x| x * 2)
      .collect();


可以理解为：

.. code-block:: rust

   let result: Vec<i32> =
      Vec::from_iter(
         numbers.into_iter().map(|x| x * 2)
      );


这也解释了为什么 ``collect()`` 可以收集成不同的集合类型。

例如：

.. code-block:: rust

   use std::collections::HashSet;

   fn main() {
      let numbers = vec![1, 2, 2, 3, 3, 3];

      let result: HashSet<i32> = numbers
         .into_iter()
         .collect();

      println!("{:?}", result);
   }


输出中的集合只保留唯一元素。

零成本抽象
>>>>>>>>>>>>>>>>>>>>>>>>>

Rust 迭代器一个重要的设计目标是零成本抽象。

例如：

.. code-block:: rust

   let total: i32 = (1..=100)
      .map(|x| x * 2)
      .filter(|x| x % 4 == 0)
      .sum();


它表达了一个复杂的数据处理流程：

1. 遍历 1 到 100。
#. 每个数字乘以 2。
#. 过滤能被 4 整除的数字。
#. 求和。
   
编译器在优化构建时，可以将这类组合优化成高效的机器代码，而不需要为每个适配器都创建堆分配对象。

注意：零成本抽象不意味着所有迭代器操作都一定比手写循环更快，实际性能还要结合编译器优化、数据结构和基准测试。
















.. |image1| image:: ./image/r12_iter/Iter_pipeline.png
.. |image2| image:: ./image/r12_iter/Iter_fold.png


