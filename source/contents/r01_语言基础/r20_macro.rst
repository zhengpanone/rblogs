宏
=============

宏是在编译期展开、生成代码的元编程工具。它能做到函数做不到的事：接受可变数量参数、在编译期检查格式、根据参数生成不同代码、实现 DSL。

Rust 宏分两大类：声明宏（macro_rules!）和过程宏。

.. contents:: 目录
   :depth: 4
   :local:

宏与函数的区别
---------------------

.. list-table:: 函数（fn） vs 宏（macro）
   :header-rows: 1
   :widths: 20 40 40
   :align: left

   * - 维度
     - 函数（fn）
     - 宏（macro）
   * - 处理对象
     - 值（Value）
     - 语法树（Token Stream / AST）
   * - 执行时机
     - 运行时
     - 编译时展开
   * - 参数类型
     - 编译期固定签名
     - 可变参数、任意语法片段
   * - 返回值
     - 一个值
     - 一段代码
   * - 重载
     - ❌ 不支持
     - ✅ 支持（不同模式匹配不同展开）
   * - 泛型 vs 宏
     - 泛型在类型层面抽象
     - 宏在语法层面抽象

声明宏
----------------

``macro_rules!`` 是 Rust 的声明式宏（Declarative Macro），通过模式匹配 + 模板替换的方式在编译期生成代码。

本质：你写一套"匹配规则"，编译器在编译时按规则把你的代码"展开"成另一段代码。

macro_rules! 基本语法
>>>>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

  macro_rules! say_hello {
      () => {
          println!("Hello!");
      };
  }

  fn main() {
      say_hello!();
  }

- ``macro_rules! 名称 { 模式 => 展开; }``；
- 每个分支左侧是匹配模式，右侧是生成代码；
- 调用时 名称!(...)。

匹配表达式片段：metavariables
::::::::::::::::::::::::::::::::::

.. code-block:: rust

  macro_rules! print_expr {
      ($e:expr) => {
          println!("{} = {:?}", stringify!($e), $e);
      };
  }

  fn main() {
      print_expr!(2 + 3 * 4);
  }

常用片段类型： ``expr`` （表达式）、 ``ident`` （标识符）、 ``ty`` （类型） 、 ``stmt`` 、 ``block`` 、 ``pat`` 、 ``literal`` 、 ``path`` 、 ``tt`` （token tree，最通用）。 ``stringify!`` 把代码片段转成字符串。

片段分类符（Fragment Specifiers）
:::::::::::::::::::::::::::::::::::::::::::

这是声明宏最重要的概念—— ``$x:什么`` 决定了能匹配什么语法：

.. list-table:: Rust 宏分类符（Matcher）
   :header-rows: 1
   :widths: 15 35 50
   :align: left

   * - 分类符
     - 匹配什么
     - 例子
   * - ``:ident``
     - 标识符
     - ``foo``, ``MyStruct``, ``x``
   * - ``:expr``
     - 表达式
     - ``1 + 2``, ``foo()``, ``if x { 1 } else { 0 }``
   * - ``:ty``
     - 类型
     - ``i32``, ``Vec<String>``, ``&str``
   * - ``:pat``
     - 模式
     - ``Some(x)``, ``1 | 2``, ``_``
   * - ``:stmt``
     - 语句
     - ``let x = 1;``, ``println!("hi");``
   * - ``:block``
     - 代码块
     - ``{ let x = 1; x + 1 }``
   * - ``:item``
     - 项（函数/结构体/模块等）
     - ``fn foo() {}``, ``struct Bar;``
   * - ``:literal``
     - 字面量
     - ``42``, ``"hello"``, ``true``
   * - ``:lifetime``
     - 生命周期
     - ``'a``, ``'static``
   * - ``:meta``
     - 属性元数据
     - ``derive(Debug)``, ``cfg(test)``
   * - ``:path``
     - 路径
     - ``std::collections::HashMap``
   * - ``:vis``
     - 可见性修饰符
     - ``pub``, ``pub(crate)``

重复：可变参数
::::::::::::::::::::::

这是声明宏最强大的特性——处理不定数量的参数。

用 ``$( ... )`` 加重复符号 ``*`` （零或多次）、 ``+`` （一或多次）、 ``?`` （零或一次）：

基本重复
^^^^^^^^^^^^^^^^

.. code-block:: rust

  macro_rules! vec_of {
      ($($x:expr),* $(,)? ) => {
          {
              let mut v = Vec::new();
              $( v.push($x); )*
              v
          }
      };
  }

  fn main() {
      let v1 = vec_of!(1, 2, 3, 4);
      let v2 = vec_of!(1, 2, 3, 4,);
      let v3 = my_vec![1, 2, 3];
      let v4 = my_vec![1, 2, 3,]; // 允许尾逗号
      println!("{v1:?} {v2:?}")
      // 展开为：
      // let mut v1 = Vec::new();
      // v1.push(1); v1.push(2); v1.push(3); v1.push(4);
      // v1
  }

- ``$( $x:expr ),*`` 匹配零或多个、以逗号分隔的表达式；
- 展开侧 ``$( v.push($x); )*`` 对每个捕获重复；
- ``$(,)?`` 允许可选尾逗号；
- 双花括号 ``{{ ... }}`` ：外层是 ``macro`` 展开的块、内层保证块表达式返回值。

带分隔符的重复
^^^^^^^^^^^^^^^^^^^^

.. code-block:: rust

  macro_rules! sum {
      // 匹配一个或多个表达式，用逗号分隔
      ($($x:expr),+) => {{
          let mut total = 0;
          $( total += $x; )+
          total
      }};
  }

  fn main() {
      println!("{}", sum!(1, 2, 3));     // 6
      println!("{}", sum!(10, 20, 30, 40)); // 100
  }

重复中的"双 $"技巧
^^^^^^^^^^^^^^^^^^^^^^^

.. code-block:: rust

  macro_rules! duplicate {
      ($($x:expr),*) => {
          // 外层 $() 匹配所有参数
          // 内层 $$() 在每次重复中再次展开
          $( println!("{}", $x); )*
      };
  }

多分支与递归
^^^^^^^^^^^^^^^^^^^^

.. code-block:: rust

  // 递归展开实现"重复执行 n 次"
  macro_rules! repeat_n {
      (0, $body:block) => {};
      ($n:expr, $body:block) => {{
          $body
          repeat_n!($n - 1, $body);
      }};
  }

  fn main() {
      repeat_n!(3, { println!("嗨"); });
  }

多分支按顺序匹配，类似 match，但匹配的是语法结构。

递归宏
""""""""""""""""""""""""""

.. code-block:: rust

  macro_rules! count {
      () => { 0 };
      ($head:expr $(, $tail:expr)*) => { 1 + count!($($tail),*) };
  }

  fn main() {
      let n = count!(1, 2, 3, 4, 5);  // → 5
  }

生成结构体
""""""""""""""""""""""""""

.. code-block:: rust

  macro_rules! define_struct {
      ($name:ident { $($field:ident: $ty:ty),* }) => {
          struct $name {
              $( $field: $ty ),*
          }
          
          impl $name {
              fn new($($field: $ty),*) -> Self {
                  Self { $($field),* }
              }
          }
      };
  }

  define_struct!(User { name: String, age: u32 });

  fn main() {
      let u = User::new("Alice".to_string(), 30);
      println!("{} is {}", u.name, u.age);
  }

实现一个 assert 风格宏
""""""""""""""""""""""""""

.. code-block:: rust

  macro_rules! assert_nonempty {
      ($s:expr) => {
          if $s.is_empty() {
              panic!("{} 不应为空", stringify!($s));
          }
      };
  }

宏的卫生性（Hygiene）
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

Rust 声明宏是部分卫生的：宏内部声明的局部变量不会与调用处变量意外冲突。

.. code-block:: rust

  macro_rules! using_x {
      () => {{
          let x = 10; // 宏内 x
          x
      }};
  }

  fn main() {
      let x = using_x!(); // 宏内 x 与这里不冲突
      println!("{x}");
  }

导出与导入
>>>>>>>>>>>>>>>>>>>>>>

库中定义并导出：

.. code-block:: rust

  #[macro_export] // 标记后 crate 根可用
  macro_rules! my_vec { /* ... */ }

使用： ``use my_crate::my_vec;``

小型测试 DSL
>>>>>>>>>>>>>>>>>>>>>>

.. code-block:: rust

  macro_rules! test_case {
      ($name:ident, $input:expr, $expected:expr) => {
          #[test]
          fn $name() {
              let result = $input;
              assert_eq!(result, $expected);
          }
      };
  }

  fn double(x: i32) -> i32 { x * 2 }

  #[cfg(test)]
  mod tests {
      use super::*;
      test_case!(doubles_two, double(2), 4);
      test_case!(doubles_zero, double(0), 0);
  }

调试宏展开
>>>>>>>>>>>>>>>>>>>>

.. code-block:: shell

  # 查看宏展开后的代码
  cargo expand

  # 或者
  rustc -Z unpretty=expanded main.rs


.. code-block:: rust

  // 在代码中打印展开结果（需要 nightly）
  #![feature(trace_macros)]
  trace_macros!(true);
  my_macro!(1, 2, 3);
  trace_macros!(false);

总结
>>>>>>>>>>>>>>>>>

1. 宏在编译期展开、生成代码，可接受可变参数、匹配语法；
#. ``macro_rules!`` 用"模式 => 展开"多分支；
#. 片段捕获 ``$x:expr/ident/ty/tt`` 等， ``stringify!`` 转字符串；
#. 重复 ``$(...)$(分隔符)* / + / ?``，可递归展开；
#. 宏具卫生性，局部变量不污染调用处；
#. ``#[macro_export]`` 导出，按路径使用。

练习
>>>>>>>>>>>>>>>>>>>>

1. 实现 ``my_vec!`` 并支持尾逗号；
#. 写 ``hashmap! { "a" => 1, "b" => 2 }`` 生成 HashMap；
#. 写一个 ``enum_from!`` 或简单 DSL：用宏生成多个带值枚举变体；
#. 用宏实现一个计时宏 ``time_it!({ ... })`` 打印耗时；
#. （选做）实现 ``min!`` / ``max!`` 可变参数宏，正确处理零参数情况。


过程宏
-----------------

``proc macro`` 过程宏

.. todo:: 

  https://mp.weixin.qq.com/s/tor02ig190tjtEOqwIojKQ


声明宏 vs 过程宏
-----------------------

.. list-table:: macro_rules!（声明宏） vs 过程宏（proc macro）
   :header-rows: 1
   :widths: 25 35 40
   :align: left

   * - 维度
     - ``macro_rules!``（声明宏） 
     - 过程宏（proc macro）
   * - 写法
     - 模式匹配 + 模板
     - 完整 Rust 代码操作 TokenStream
   * - 复杂度
     - 中
     - 高
   * - 能力
     - 语法层面的替换
     - 任意代码生成/转换
   * - 调试
     - ``cargo expand``
     - 更复杂
   * - 典型用途
     - ``vec!``, ``println!``, 简单 DSL
     - ``#[derive]``, 自定义属性

