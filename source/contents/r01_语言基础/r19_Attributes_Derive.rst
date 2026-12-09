================================
Attributes and Derive
================================

Attribute（属性）和Derive（派生）——让编译器自动生成样板代码的魔法。

Attributes
================================

Attribute 是给编译器或工具的元数据，告诉它们怎么处理你的代码。属性是应用于 Rust 代码项的元数据，用 #[...]语法表示。


属性的两种形式

- 外部属性​ #[attr]— 应用于后面的项
- 内部属性​ #![attr]— 应用于包含它的整个容器（如 crate、模块）

**条件编译 Attribute**

.. code-block:: rust

  #[cfg(target_os = "linux")]
  fn linux_only() {
      println!("只在 Linux 上运行");
  }

  #[cfg(target_os = "windows")]
  fn windows_only() {
      println!("只在 Windows 上运行");
  }

  #[cfg(debug_assertions)]
  fn debug_only() {
      println!("只在 debug 模式运行");
  }

  #[cfg(not(debug_assertions))]
  fn release_only() {
      println!("只在 release 模式运行");
  }

  fn main() {
      // 根据平台调用不同的函数
      #[cfg(target_os = "linux")]
      linux_only();
      
      #[cfg(target_os = "windows")]
      windows_only();
  }


**Lint 控制 Attribute**

.. code-block:: rust

  // 允许死代码警告
  #[allow(dead_code)]
  fn unused_function() {
      println!("这个函数没被调用，但别警告我");
  }

  // 禁止某个 lint
  #[deny(clippy::all)]
  fn strict_function() {
      // 这里 Clippy 警告会变成错误
  }

  // 全局配置
  #![warn(missing_docs)]// 警告缺少文档

  /// 这个函数有文档
  pub fn documented_function() {}


**Attribute 的位置**

.. code-block:: rust

  // 外部属性（作用于下一个项）
  #[derive(Debug)]
  struct Person {
      // 内部属性（作用于当前项）
      #![allow(dead_code)]
      
      name: String,
      age: u32,
  }

  // 模块级别
  #![warn(missing_docs)]

  mod my_module {
      // 模块内容
  }

  // 函数级别
  fn my_function() {
      #![allow(unused_variables)]
      
      let x = 5;  //  unused 也不警告
  }

辅助属性（helper attribute）
---------------------------------------

#[non_exhaustive]
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``#[non_exhaustive]`` 是 Rust 中一个 **前向兼容（Forward Compatibility）** 的属性，它告诉编译器：

    这个类型或枚举未来可能会增加新的字段或新的变体（variant），因此外部 crate 不允许穷举匹配或直接构造。

它主要用于库（Library）开发，保证 API 在未来扩展时不会破坏已有用户代码。

``#[non_exhaustive]`` 它可以用于：

- struct
- enum
- enum variant

为什么需要 #[non_exhaustive]
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

假设你发布了一个库：

.. code-block:: rust

    pub enum Error {
        Io,
        Parse,
    }

用户这样写：

.. code-block:: rust

    match err {
        Error::Io => {}
        Error::Parse => {}
    }

几年以后，你想增加一种错误：

.. code-block:: rust

    pub enum Error {
        Io,
        Parse,
        Timeout,
    }

此时所有用户都会编译失败：

.. code-block:: text

    non-exhaustive patterns

因为他们把所有 variant 都匹配完了。这就是 API Break。

使用 #[non_exhaustive]

.. code-block:: rust

    #[non_exhaustive]
    pub enum Error {
        Io,
        Parse,
    }

那么用户只能：

.. code-block:: rust

    match err {
        Error::Io => {}
        Error::Parse => {}
        _ => {}
    }

以后即使增加：

.. code-block:: text

    Timeout,
    Network,
    Database,

用户代码仍然可以编译。这就是它最大的意义。

作用于 Struct
^^^^^^^^^^^^^^^^^^^^^^^^

例如：

.. code-block:: rust

    #[non_exhaustive]
    pub struct Config {
        pub host: String,
        pub port: u16,
    }

在当前 crate 内:

.. code-block:: rust

    let c = Config {
        host: "...".into(),
        port: 8080,
    };

没有问题。

但是其他 crate：

.. code-block:: rust

    let c = Config {
        host: "...".into(),
        port: 8080,
    };

会报错：

.. code-block:: text

    cannot create non-exhaustive struct

必须提供构造函数：


.. code-block:: rust

    impl Config {
        pub fn new() -> Self {
            Self {
                host: "localhost".into(),
                port: 80,
            }
        }
    }

用户：


.. code-block:: rust

    let mut c = Config::new();

这样以后你增加字段：


.. code-block:: rust

    pub struct Config {
        pub host: String,
        pub port: u16,
        pub timeout: Duration,
    }

不会破坏用户。

Pattern Matching
^^^^^^^^^^^^^^^^^^^^^^^^

例如：


.. code-block:: rust

    let Config { host, port } = cfg;

外部 crate 不允许。

必须：


.. code-block:: rust

    let Config {
        host,
        port,
        ..
    } = cfg;

因为未来可能新增字段。

作用于 Enum
^^^^^^^^^^^^^^^^^^^^^^^^

例如：

.. code-block:: rust

    #[non_exhaustive]
    pub enum Status {
        Ok,
        Error,
    }

用户：

.. code-block:: rust

    match s {
        Status::Ok => {}
        Status::Error => {}
    }

报错。

必须：

.. code-block:: rust

    match s {
        Status::Ok => {}
        Status::Error => {}
        _ => {}
    }

以后新增：


.. code-block:: rust

    Timeout,

用户无需修改。

作用于 Enum Variant
^^^^^^^^^^^^^^^^^^^^^^^^

它还能修饰某一个 Variant。

例如：

.. code-block:: rust

    pub enum Event {
        #[non_exhaustive]
        Message {
            id: u64,
        },
    }

以后：

.. code-block:: rust

    Message {
        id: u64,
        timestamp: u64,
    }

不会破坏 API。

用户必须：

.. code-block:: rust

    match event {
        Event::Message { id, .. } => {}
    }

不能：

.. code-block:: rust

    Event::Message { id }

crate 内外区别
^^^^^^^^^^^^^^^^^^^^^^^^

这是很多人容易误解的地方。

例如：


.. code-block:: rust

    #[non_exhaustive]
    pub struct Config {
        pub host: String,
    }

crate 内

完全没有限制：

.. code-block:: rust

    Config {
        host: "...".into(),
    }

允许。

crate 外

禁止：

.. code-block:: rust

    Config {
        host: "...".into(),
    }

只能：

.. code-block:: rust

    Config::new()

所以：

``#[non_exhaustive]`` 只影响外部 crate，不影响当前 crate。

实际项目中的用途
^^^^^^^^^^^^^^^^^^^^^^^^

例如 axum：

.. code-block:: rust

    pub struct ErrorResponse {
        ...
    }

很多公共类型都会写：

.. code-block:: rust

    #[non_exhaustive]
    pub struct ErrorResponse {
        ...
    }

以后可以增加：

.. code-block:: text

    status
    code
    trace_id
    detail

而不会破坏 API。

例如 reqwest
~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: rust

    #[non_exhaustive]
    pub enum ErrorKind {
        Builder,
        Request,
        Decode,
    }

以后增加：

.. code-block:: text

    Tls
    Timeout
    Redirect

不影响用户。

例如 tokio
~~~~~~~~~~~~~~~~~~~~~~~~

很多 Error 类型也使用：

.. code-block:: rust

    #[non_exhaustive]
    pub enum TryRecvError {
        Empty,
        Closed,
    }

以后可以增加：

.. code-block:: text

    Disconnected

什么时候应该使用
^^^^^^^^^^^^^^^^^^^^^^^

适合用于：

✅ 公共库（Library）

.. code-block:: rust

    pub struct Config
    pub enum Error
    pub enum Event
    pub enum Message

尤其是：

.. code-block:: rust

    Error
    Config
    Response
    Request
    Event
    Options
    Metadata

这些未来很容易增加字段。

不适合：

项目内部：

``crate::Config``

因为你可以统一修改。

也就是说：

业务项目一般很少使用，框架和 SDK 中则非常常见。

与 ``#[deny(missing_docs)]`` 的区别
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

很多人会一起看到：


.. code-block:: rust

    #[non_exhaustive]
    pub enum Error {}
    #![deny(missing_docs)]

它们作用完全不同：

.. list-table:: Rust 常用属性
   :widths: 25 50
   :header-rows: 1

   * - 属性
     - 作用
   * - ``#[non_exhaustive]``
     - 保证未来可扩展，避免 API 破坏
   * - ``#[deny(missing_docs)]``
     - 强制所有公开 API 必须有文档
   * - ``#[deprecated]``
     - 标记 API 已废弃
   * - ``#[must_use]``
     - 提示调用者不要忽略返回值
   * - ``#[repr(C)]``
     - 指定内存布局，与 C ABI 兼容

Macros
=============================

Derive Macros（派生宏）
--------------------------------

``derive`` 属性允许编译器自动为自定义类型实现 trait。这是 Rust 中最常用的元编程特性之一。
``derive`` 属于过程宏写过程宏要单独建一个 ``proc-macro`` 类型的 crate，工具链与声明宏完全不同

