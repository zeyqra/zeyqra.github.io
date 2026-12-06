---
title: '是什么在运行你的 JavaScript？引擎、运行时，以及它们为何如此之多'
description: '你的代码运行在宿主环境（Host）中的引擎（Engine）上，但两者都不定义这门语言。真正定义 JavaScript 的是语言规范。'
pubDate: '2026-12-6'
heroImage: '../../assets/what_runs_your_javascript_og.jpg'
---

# **What runs your JavaScript? Engines, runtimes, and why there are so many**

# **是什么在运行你的 JavaScript？引擎、运行时，以及它们为何如此之多**

你的代码运行在宿主环境（Host）中的引擎（Engine）上，但两者都不定义这门语言。**真正定义 JavaScript 的是语言规范。**

大多数 JavaScript 开发者通过浏览器标签页或 `node file.js` 运行代码。但 JavaScript 的运行场景远不止这两种。

有些引擎专为只有几 KB 内存的微控制器设计；有些使用 Rust、Go 和 Java 编写，可以嵌入这些语言开发的程序中；甚至还有用 JavaScript 本身编写的引擎，以及能够将 JavaScript 编译为原生二进制文件、运行时不需要引擎的编译器。

[JavaScript Engines Zoo](https://zoo.js.org/?utm_source=chatgpt.com) 收录了 100 多种相关项目。

本文将介绍理解这些项目所需的基本概念：什么是引擎，什么是运行时，以及为什么它们如此之多。

## **什么是 JavaScript？**

JavaScript 由一份规范定义，而不是由某个程序或单一的参考实现定义。

JavaScript 的正式名称是 **ECMAScript（简称 ES）**，其定义规范为 **ECMA-262**。

TC39（Ecma International 的技术委员会 39）在 GitHub 上公开制定这份规范。如今，Ecma 每年都会发布一个带有年份标识的版本。目前最新版本是 ECMAScript 2026，即第 17 版。

与规范配套的是官方测试套件 **test262**，其中包含超过 50,000 个针对语言及其国际化 API 的测试用例。

TC39 将规范和测试套件分开维护：

- 规范：定义这门语言是什么。
- test262：检验具体实现是否符合规范。

许多 JavaScript 引擎都会实现这份规范，并使用 test262 检验自身。

![alt text](../../assets/figure-0-conformance-grid-tall@3x.png)

**同一份定义，多种实现：** 没有任何一个引擎是 JavaScript 本身，它们都遵循同一份规范。

事情最初并非如此。

最开始只有一个实现：**Mocha**（后来更名为 LiveScript），由 Brendan Eich 于 1995 年在 Netscape 开发。

1995 年 12 月，这门语言更名为 JavaScript，并于次年 3 月随 Netscape Navigator 2.0 发布。

与此同时，微软也在开发后来被称为 **JScript** 的语言，本质上是 Internet Explorer 对 Netscape JavaScript 的对应实现。

根据 Allen Wirfs-Brock 和 Brendan Eich 对这段历史的记述，在语言诞生后的第一年，Web 开发者就已经遇到了 Netscape JavaScript 与微软逆向实现之间的兼容性问题。

两个浏览器、两套引擎，网页在不同浏览器中的表现也不相同。

1996 年，Ecma International 开始着手标准化工作；1997 年，第一份标准以 ECMAScript 的名称正式发布。

下方时间线展示了从那时至今的发展历程，直至 ESNext（对下一个版本的非正式称呼）。

![alt text](../../assets/figure-a-implementation-to-specification-tall@3x.png)

**先有实现，后有规范：** JavaScript 最初只是 Netscape 发布的具体实现，后来才通过 ECMA-262 统一定义。ECMAScript 版本最初使用数字编号，直到第六版开始采用年份命名，即 ES2015。

更完整的历史可以参考 Wirfs-Brock 和 Eich 的论文，以及 Deno 的文章《A brief history of JavaScript》。后者还介绍了浏览器、运行时和开发工具的发展。

有些语言的主要实现实际上就等同于这门语言本身。

例如 Rust。Rust 拥有规范制定团队，并于 2025 年正式采用 FLS（最初称为 Ferrocene Language Specification）作为语言规范。

但 FLS 描述的是由 Rust 编译器（rustc）实现的 Rust；当存在不确定之处时，它更倾向于记录 rustc 的实际行为，而不是宣称某种行为才是规范上的正确行为。

JavaScript 并非如此。

**没有任何一个引擎就是 JavaScript。**

我们大多数人每天都会使用不止一种引擎：笔记本电脑上的 Chrome 使用 V8，手机上的 Safari 使用 JavaScriptCore。

只要一个程序按照 ECMA-262 描述的方式运行 JavaScript，也就是符合这份规范，它就是一个 JavaScript 引擎。至于它使用什么语言编写、体积有多大、运行在哪里，都不重要。

JavaScript 并非唯一采用这种模式的语言：

- C 有 ISO/IEC 9899 标准，以及 GCC、Clang 等多种编译器。
- SQL 有 ISO/IEC 9075 标准，以及多种实现方式各有差异的数据库。
- Rust 并非唯一在实践中主要由某个实现定义行为的语言。
- Perl 5 就是典型例子：它的文档以解释器 perl 的实际行为为准，而不是反过来。Perl 社区有句经典说法：只有 perl 才能解析 Perl。

## `console.log`**&#x20;是从哪里来的？**

ECMA-262 的定义范围比你想象的要窄。

它定义了数字、字符串、对象、函数、类型化数组以及其他语言特性，但**并不定义读取文件、建立网络连接、向终端输出内容，或通过名称加载其他文件的方式**。

实际上，规范完全没有定义输入和输出。

这也包括 `console.log` 和浏览器开发者工具中的控制台：它们都不属于 JavaScript 语言本身。

`fetch`、`setTimeout` 和 `require` 也不属于语言规范。

这些功能来自运行代码的程序。

引擎总是运行在某个提供其他功能的程序之中，这个程序称为 **宿主（Host）**，其中一部分宿主也被称为**运行时（Runtime）**。

你将 JavaScript 文件交给宿主，宿主内部的引擎负责执行代码；而网页、文件、网络和定时器等与外部世界交互的功能，则由宿主提供。

![alt text](../../assets/figure-1-host-and-engine-tall@3x.png)

**引擎负责实现语言，所有与外部世界交互的能力都来自宿主。**

浏览器是大多数人最先接触到的宿主。

你打开一个网页，浏览器就会运行其中的 JavaScript。浏览器内部有一个负责执行代码的引擎：

- Chrome 使用 V8。
- Firefox 使用 SpiderMonkey。
- Safari 使用 JavaScriptCore。

以 Chrome 为例：Chrome 将代码交给 V8 执行，同时提供网页、网络和定时器等功能。
![alt text](../../assets/figure-2-browser-tall@3x.png)
浏览器只是众多宿主类型中的一种。

其他例子：

- **运行时（Runtime）**：例如 Node.js，提供文件、网络和模块等功能。
- **Shell**：例如 MicroQuickJS 附带的命令行环境，提供一个精简的命令行界面。
- **设备 SDK（软件开发工具包）**：例如 Moddable SDK，提供硬件、网络和图形功能。
- **编译器**：例如 scriptc，它比较特殊，生成的程序不包含 JavaScript 引擎。

![alt text](../../assets/figure-3-types-of-hosts-tall@3x.png)

**编译器是一个例外：** 按照 scriptc 的说法，编译后的程序不会嵌入 JavaScript 引擎。

## **引擎与运行时**

这就是两个经常出现的术语之间的区别：

\- **引擎（Engine）**：负责执行 JavaScript 的部分。给它源代码，它就能执行；但引擎本身不具备文件、网络或事件循环等功能。Chrome、Firefox 和 Safari 分别使用 V8、SpiderMonkey 和 JavaScriptCore。此外还有体积更小的引擎，例如 Fabrice Bellard 开发的 QuickJS，以及 QuickJS-ng，它们都以小巧、易嵌入为特点。

\- **运行时（Runtime）**：由引擎以及程序与外部世界交互所需的功能组成，例如文件、网络、模块、定时器和事件循环，并将它们打包成可供运行程序使用的环境。Node.js、Deno 和 Bun 都属于运行时。

**三个层次：定义语言、承载语言、执行语言。**

| 层次                           | 含义                                                             | 示例                        |
| ---------------------------- | -------------------------------------------------------------- | ------------------------- |
| **规范（Specification）**        | 由 TC39 制定、Ecma International 发布的 ECMA-262；test262 用于检验引擎是否符合规范 | ECMAScript 2026           |
| **运行时 / 宿主（Runtime / Host）** | 内嵌引擎，并提供文件、网络、模块和事件循环等功能；浏览器还会提供网页环境                           | Node.js、Deno、Bun、浏览器      |
| **引擎（Engine）**               | 负责执行 JavaScript                                                | V8、QuickJS、JavaScriptCore |

规范本身使用 **Host（宿主）** 一词来描述运行环境。

MDN 的《JavaScript execution model》则使用 **Host environment（宿主环境）**，指为引擎提供与外部世界交互所需的环境特定机制的部分。

浏览器同样是宿主，即使没人会把 Chrome 称为运行时。

**每个运行时都是宿主，但并非每个宿主都会被称为运行时。**

因此，当有人说“JavaScript 无法实现某项功能”时，他们通常真正想表达的是：**当前使用的宿主环境没有提供这项功能。**

引擎内部通常采用以下执行流程。这只是一个一般性模型，并非所有引擎都完全如此。

1. **解析器（Parser）** 将 JavaScript 源代码转换为抽象语法树（AST），即表示程序结构的树形结构。
2. 引擎将 AST 编译为字节码（Bytecode）。
3. 解释器（Interpreter）执行字节码。
4. 对于频繁执行的代码（称为热点代码，Hot Code），即时编译器（JIT Compiler）会进一步将字节码编译为机器码（Machine Code）。

解析器、解释器和 JIT 编译器属于引擎的组成部分；AST、字节码和机器码则是代码在执行过程中转换得到的不同形式。

不同引擎的实现方式有所不同。

有些引擎会跳过某些步骤：

- QuickJS 不生成 AST，而是直接生成字节码。
- Elk 直接解释源代码。

另一些工具则采用提前编译（AOT），在程序运行时不再需要引擎。

![alt text](../../assets/figure-4-inside-the-engine-tall@3x.png)

**如何理解这张流程图：** 白色方框代表代码在不同阶段的形式，箭头旁边标注的是负责转换或执行的组件。解析器会构建语法树。不同引擎的执行流程可能有所不同。

本文不会深入讨论引擎内部的具体实现。关于 V8 的详细执行过程，可以阅读另一篇文章《Write It Like C》。

引擎列表中还经常出现另外两类项目，了解它们的区别很有帮助：

- **解析器（Parser）**：将源代码转换为语法树，到此为止，不会执行代码。例如 Acorn 和 Babel Parser。代码重写、代码检查和打包工具都会使用解析器。
- **绑定（Binding）**：用于让另一种编程语言调用现有引擎的连接层。例如 v8go 通过嵌入 V8，让 Go 程序能够运行 JavaScript。绑定本身不是新的引擎，因此通过 v8go 运行的代码实际上仍然由 V8 执行。

有些项目会同时使用多个术语来描述自己。

例如，GraalJS 既称自己为 JavaScript 引擎，也称自己为符合 ECMAScript 规范的运行时。Porffor 的 README 则同时使用了编译器、引擎和运行时三个术语。

这两种情况都没有问题。

**判断一个项目的关键，是看它实际提供什么功能，而不是看它如何称呼自己。**

## **运行时：运行在哪里，以及用途是什么**

运行时是开发者最常选择的部分，它们主要有两个区别：运行环境和设计用途。

- **Node.js**：大多数人提到“浏览器之外的 JavaScript”时，指的就是 Node.js。它将自己定义为一个开源、跨平台的 JavaScript 运行时环境，底层使用 Google 的 V8 引擎。
- **Deno**：将自己定义为一个具有安全默认配置的 JavaScript、TypeScript 和 WebAssembly 运行时，同样基于 V8。
- **Bun**：将自己定位为面向 JavaScript 和 TypeScript 应用的一体化工具集。其核心是一个旨在直接替代 Node.js 的运行时，底层使用 JavaScriptCore。它与 Node.js 用途相同，但采用了不同的引擎。
- **Moddable SDK**：为微控制器开发应用提供工具和运行时软件，基于 XS 引擎构建，支持网络、传感器、图形化触摸屏等功能。

由于运行时负责提供宿主 API，因此我们遇到的大多数兼容性问题都发生在这一层。

例如，在 Node.js 中读取文件的代码无法直接在浏览器中运行，这与引擎无关。

因为 ECMA-262 将这些 API 的定义交给了宿主环境。

## **JavaScript 引擎动物园**

把以上内容放在一起，就能理解为什么会有一个 JavaScript 引擎动物园：存在的 JavaScript 引擎和运行时，远比大多数开发者所了解的多，而且其中许多目前仍在实际使用。

之所以称为动物园，是因为从外部看，它们就像不同的物种：都有 JavaScript 的共同特征，却分别适应不同的运行环境。

这个动物园存在的原因主要有两个：

第一，前面提到的历史原因：既然没有任何一个引擎等同于 JavaScript，那么任何人都可以开发自己的引擎，而规范和 test262 则提供了判断实现符合程度的依据。

第二，也是造成多样性的直接原因：**每个项目都有自己的设计用途。**

下面按照设计差异介绍一些例子。

它们主要存在四个方面的差异：

- 对硬件资源的要求。
- 实现了多少语言特性。
- 使用什么语言编写，以及运行在哪种程序内部。
- 采用什么时机进行编译。

### **对硬件资源的要求**

浏览器引擎通常需要更多内存，也需要一定的预热时间。而微控制器可能只有几 KB 内存，启动应用界面时也不能等待太久。

- **MicroQuickJS**：由 Fabrice Bellard 和 Charlie Gordon 开发，是面向嵌入式系统的 JavaScript 引擎，最低只需约 10 KB RAM。
- **Hermes**：Meta 开发的 JavaScript 引擎，专为快速启动和低内存占用设计，主要用于 React Native。

### **实现了多少语言特性**

浏览器引擎基本上实现了 ECMA-262 的全部内容，并持续支持新版本。

而在引擎动物园的其他位置，项目可以自行选择实现哪些语言特性。

\- **子集（Subset）**：Elk 只实现了 ES6（ECMAScript 2015）中一个较小但可用的子集。

&#x20; 它的功能列表中明确说明：

`Strings are binary data chunks, not Unicode strings: 'Київ'.length === 8`

&#x20; 也就是说，字符串被视为二进制数据块，而不是 Unicode 字符串。

符合规范的 JavaScript 引擎会返回 `4`，而 Elk 返回 `8`，因为它计算的是 UTF-8 编码后的字节数。

&#x20; 这并不是一个尚未发现的 Bug，而是项目明确声明的设计选择，涉及字符串本身的定义方式。

&#x20; Elk 甚至没有标准库。核心语言之外的功能，需要由嵌入它的程序从 C/C++ 固件中导入。

\- **严格按照规范实现**：engine262 是一个使用 JavaScript 编写的 ECMA-262 实现，其首要目标是达到 100% 的规范符合度。

&#x20; 它逐步按照规范执行，因此适合用来检查规范究竟规定了什么。

实现语言子集的做法早已有之。

大约在 2001 年，Ecma 甚至批准了第三版标准的一个精简配置文件（Compact Profile），即 ECMA-327。

它允许资源受限环境中的实现省略 `with`、`eval` 和 `Function` 构造函数，同时仍然符合该配置文件的要求。

这一标准于 2015 年被撤销。

Wirfs-Brock 和 Eich 对此有一个很好的总结：

如果面向资源受限环境的实现需要排除某些特性，那么它们完全可以直接这样做。

### **使用什么语言编写，以及运行在哪种程序内部**

如果一个使用 Rust、Go 或 Java 编写的应用程序需要执行用户脚本，那么它就需要一个能够链接到自身进程中的引擎。

因此，也出现了使用这些语言编写的 JavaScript 引擎。

- **Boa**：使用 Rust 编写，可以较为方便地嵌入 Rust 项目。
- **goja**：使用 Go 编写。
- **GraalJS**：可以轻松地将 JavaScript 嵌入 Java 应用程序。

前面提到的 engine262 则更加特殊：它本身使用 JavaScript 编写，也就是说，它是一个运行在另一个 JavaScript 引擎内部的 JavaScript 引擎。

这里需要注意两个词：

- **Embeddable（可嵌入）**：设计上能够被嵌入其他程序中，例如 Boa、goja。
- **Embedded（嵌入式）**：专为嵌入式硬件设计，例如 MicroQuickJS。

两者并不是同一个概念。有些引擎同时具备这两种特征，因此容易被混为一谈。

### **什么时候进行编译**

典型的引擎会读取代码并执行，而不同引擎的区别之一，在于它们选择何时完成繁重的代码转换工作。

- **程序运行期间编译**：V8 首先解释执行字节码，再将频繁执行的部分通过即时编译（JIT）转换为机器码。具体过程可以参考《Write It Like C》。
- **程序发布前编译**：scriptc 是一个提前编译器（AOT），会将 JavaScript 转换为原生程序，程序运行时不再读取 JavaScript。按照它自己的说法，编译后的程序不会嵌入 JavaScript 引擎，因此无法在运行时执行 JavaScript 源代码。
- **两者结合**：Hermes 的整体设计以提前编译 JavaScript 为核心。应用发布时会携带紧凑的字节码，运行时由引擎中的解释器执行。

### **这些差异维度并不对应同一条等级轴**

我们很容易将上述四个维度理解为一条从大型、完整引擎到小型、不完整引擎的等级轴。

但事实并非如此。

例如，QuickJS-ng 体积小巧、易于嵌入，却仍然支持语言的大部分特性。

而且，这些特征并不存在优劣之分：对于只有 10 KB RAM 的设备而言，实现语言子集反而是最合适的选择。

## **引擎如何描述自己**

既然任何人都可以开发 JavaScript 引擎，那么我们如何判断一个引擎究竟提供了什么？

主要依靠项目自身公布的信息。

有些项目会公开列出自己省略或修改了哪些语言特性。阅读这些信息时，应当将其视为带有明确设计依据的说明，而不是性能或质量排名。

\- **Hermes**：React Native 默认使用的引擎。它维护了一份文档，记录自己与 JavaScript 规范之间的有意差异，并解释每项差异背后的原因。

&#x20; 大多数差异都涉及非严格模式中的一些边缘情况，而且每一种都属于非常罕见的情况。

其中有一项实际上并不算违反规范：`localeCompare` 会忽略传入的区域设置参数。文档明确指出，ECMA-262 允许这种行为。

&#x20; 这样设计是为了减小体积：它使用的排序规则表约为 110 KB，而且不需要依赖系统库。

\- **XS**：Moddable SDK 使用的引擎，也公开了自己的规范符合性文档。

&#x20; 它通过自己的测试工具运行 test262，并说明跳过某些测试的原因：

- 跳过国际化测试，因为 XS 没有实现 ECMA-402，即国际化 API 规范。
- 跳过仅供 Web 浏览器使用的功能测试，因为 XS 的宿主环境并不是 Web 浏览器。

\- **scriptc**：它没有公布一个符合性评分，而是提供了一份限制说明页面。

&#x20; 它会根据 ES2025 标准库检查程序，并列出无法编译的内容。

项目自身的说明可以告诉你它的设计用途，而独立测试则可以检验实际表现。

例如，test262.fyi 每天都会使用官方测试套件对多种引擎进行测试。

至于性能，则可以参考 JavaScript Engine Benchmark。

还有一点值得注意：

**符合规范，不代表行为完全一致。**

规范允许某些行为存在差异，因此两个引擎即使都符合规范，也可能给出不同的结果。

这并不意味着某个引擎才是真正的 JavaScript，其他引擎只是它的复制品。

它们都是同一份规范的不同实现，各自服务于不同的运行环境。

然而，即使给它们相同的数学运算，它们也不一定会返回相同的结果，尽管每个引擎都符合规范。

在下一篇文章《Whose Maths Is It?》中，作者将进一步探讨这个看似矛盾的现象：为什么符合规范的引擎，仍然可能得出不同的数学结果。

**作者介绍**

Mara Averick 是 Quansight 的开发者倡导者，同时担任 stdlib 项目的贡献者体验负责人。

**关于 stdlib**

stdlib 是一个开源软件项目，致力于提供全面、可靠、高性能的库，以加速项目开发，并通过精心构建的高质量依赖库，让开发者更加安心。

如果你喜欢这篇文章，可以在 GitHub 上为项目点亮 Star，也可以考虑通过 Open Collective 赞助项目。你的贡献和持续支持对项目非常重要。

## **致谢**

本项目部分工作得到了美国国家科学基金会（NSF）的资助，资助编号为 2449410。

免责声明：本文中的观点、研究成果、结论或建议仅代表作者，不一定反映美国国家科学基金会的观点。

## **注释（Footnotes）**

1\. [JavaScript Engines Zoo](https://zoo.js.org/?utm_source=chatgpt.com) 来源于 `ivankra/javascript-zoo` 项目。文章统计时，其 `engines/` 目录包含 144 个条目，其中部分是运行时或引擎变体，并非独立引擎。

2\. Ecma International，《ECMA-262，第 17 版：ECMAScript 2026 语言规范》，2026 年 6 月发布。下一版的工作草案可在 [tc39.es/ecma262](https://tc39.es/ecma262/?utm_source=chatgpt.com) 查看。

3\. 截至 2026 年 11 月 6 日，test262 主分支包含 53,790 个测试文件（不包括辅助文件）。其中包含国际化 API 测试和尚未合并到主测试树中的测试。测试文件数量不等于实际执行次数；默认情况下，每个测试会分别在严格模式和非严格模式下执行。

4\. Allen Wirfs-Brock 和 Brendan Eich，《JavaScript：最初的 20 年》，发表于 2020 年。文章引用的历史资料及 1996、1997 年的时间节点均来自该论文。

5\. ESNext 并非 Ecma 官方术语，而是对下一个 ECMAScript 版本的非正式称呼。本文所指的是当时正在制定的 ES2027 草案，也包括部分尚在 TC39 流程中的提案。

6\. Deno，《A brief history of JavaScript》，2025 年 5 月 22 日发布。该文章介绍了 JavaScript 的发展历史，包括浏览器、运行时和开发工具。部分时间节点与其他历史资料存在差异，本文时间线采用 Ecma 及 Wirfs-Brock、Eich 的资料。

7\. Rust 项目于 2025 年 3 月 26 日宣布采用 FLS 规范。FLS 的适用范围章节说明，它主要描述 rustc 编译器的实际实现行为。

8\. C 语言标准为 ISO/IEC 9899，SQL 标准为 ISO/IEC 9075。不同数据库对 SQL 标准的支持程度存在差异。例如 PostgreSQL 18 表示，其支持 SQL:2023 的大部分主要特性，但目前没有数据库管理系统声称完全符合 SQL:2023 核心标准。

9\. Perl 官方政策要求文档准确反映当前实现。Perl 是语言名称，perl 是解释器名称。社区中流传着一句话：只有 perl 才能解析 Perl。

10\. `import` 属于 JavaScript 语法，但查找和加载其指定文件的操作由宿主环境定义。相关规定见 ECMA-262 第 17 版 §16.2.1.10。

11\. MDN 的《Language and runtime》指出，JavaScript 核心规范关注纯计算逻辑，不处理输入输出。如果没有运行时提供的 API，尤其是 `console.log()`，程序的执行结果将无法被外部观察。ECMA-262 的概述也明确指出，规范没有定义外部数据输入或计算结果输出机制。

12\. QuickJS 由 Fabrice Bellard 开发；QuickJS-ng 则将自己定义为一个小巧、易嵌入的 JavaScript 引擎。

13\. 参考 MDN《JavaScript execution model》中关于引擎与宿主的章节。

14\. QuickJS 的技术文档说明了其字节码生成方式。Elk 的 README 则明确表示，它不使用字节码，而是直接解释 JavaScript 源代码。

15\. GraalJS 将自己描述为基于 GraalVM、使用 Java 实现的 JavaScript 引擎，同时也是符合 ECMAScript 规范的运行时。Porffor 则将自己描述为提前编译的 JavaScript 编译器，同时也是提前编译型引擎/运行时。

16\. Node.js 官方 README 对其定义为开源、跨平台的 JavaScript 运行时环境。

17\. MDN 的 JavaScript 实现介绍将 Node.js 列为 V8 在浏览器之外的应用场景之一。

18\. Deno 官方 README 对其定义为支持 JavaScript、TypeScript 和 WebAssembly 的运行时。

19\. Bun 官方 README 将其定位为面向 JavaScript 和 TypeScript 应用的一体化工具集。

20\. Moddable SDK 官方 README 将 XS 称为其核心 JavaScript 引擎，并介绍了 SDK 支持的功能。

21\. Ecma 还有两项较新的标准定义了由宿主提供的 API：

- **ECMA-419**：由 TC53 制定，面向嵌入式系统，定义 ECMAScript 嵌入式系统 API。
- **ECMA-429**：由 TC55（WinterTC）制定，定义服务器运行时使用的最小通用 Web API。

22\. MicroQuickJS 的相关说明来自其官方 README。

23\. Hermes 的官方 README 说明，该引擎是为 React Native 开发的，并且是 React Native 默认使用的引擎。

24\. Elk 的 README 说明了其字符串实现方式。符合规范的引擎使用 UTF-16 代码单元计算字符串的 `.length`。示例中的四个西里尔字母各占一个代码单元，因此结果为 `4`；Elk 返回的 `8` 则是 UTF-8 编码后的字节数。

25\. engine262 的 README 将 100% 规范符合度列为项目目标。需要注意，这只是目标，而非已经取得的测试成绩。

26\. 引用自 Wirfs-Brock 和 Eich 的论文《JavaScript：最初的 20 年》。

27\. Boa 的项目介绍说明了其嵌入 Rust 项目的能力；GraalJS 的 README 则介绍了将 JavaScript 嵌入 Java 应用程序的方法。

28\. scriptc 的官方限制说明页面介绍了其编译能力和不支持的特性。

29\. Hermes 的 README 介绍了代码执行方式：代码提前编译，字节码文件通过内存映射加载，再由解释器执行。应用也可以携带原生代码，而开发期间仍然可以执行源代码。

30\. QuickJS-ng 对语言特性的支持程度，参考 JavaScript Engines Zoo 项目自身的功能测试，而非 test262。

31\. Hermes 官方文档《Incompatibilities With The JavaScript Spec》记录了其与 JavaScript 规范之间的差异。该文档针对 Static Hermes，这是 Hermes 项目在 `static_h` 分支上的一个整体项目代号。

32\. Moddable 官方文档《XS Conformance》介绍了 XS 的规范符合情况、跳过的测试及原因。其中跳过的浏览器相关测试属于 test262 的 Annex B 测试。

33\. test262.fyi 是一个每日运行 test262 测试套件、覆盖多种引擎的服务，其测试结果每天都会变化。

34\. JavaScript Engine Benchmark 是一个 JavaScript 引擎性能基准测试项目，源自 Mozilla 的 V8 Benchmark Suite。

35\. ECMA-262 第 17 版 §4.2「宿主与实现」定义了允许实现存在差异的机制，并指出：符合规范的实现可以在规范允许的范围内自行选择行为。