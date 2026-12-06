---
title: '是什么在运行你的 JavaScript？引擎、运行时，以及它们为何如此之多'
description: '你的代码运行在宿主环境（Host）中的引擎（Engine）上，但两者都不定义这门语言。真正定义 JavaScript 的是语言规范。'
pubDate: '2026-12-6'
heroImage: '../../assets/what_runs_your_javascript_og.jpg'
---

你的代码运行在宿主环境中的一个引擎里，但引擎和宿主都不定义这门语言。定义语言的是规范。

![alt text](../../assets/figure-0-conformance-grid-tall@3x.png)

大多数编写 JavaScript 的人，都是在浏览器标签页中，或者通过 `node file.js` 来运行它。但 JavaScript 的运行场景远不止这两种。它可以运行在为微控制器设计的引擎中，这些设备的内存可能只有几 KB；也可以运行在用 Rust、Go 和 Java 编写、嵌入这些语言程序中的引擎里；甚至还有用 JavaScript 本身编写的引擎，以及能够将 JavaScript 编译成原生二进制文件、完全不需要引擎的编译器。[JavaScript 引擎动物园](https://zoo.js.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com)收录了其中一百多种实现。[1](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-1)

这篇文章将介绍理解这份列表所需的基本概念：什么是引擎，什么是运行时，以及为什么它们的数量如此之多。

## **什么是 JavaScript？**

JavaScript 是由一份文档定义的，而不是由某个程序或单一的参考实现定义的。

JavaScript 的正式名称是 **ECMAScript**（简称 ES），它由一份名为 **ECMA-262** 的*规范*定义。[TC39](https://github.com/tc39?ref=blog.stdlib.io\&utm_source=chatgpt.com)（[Ecma International](https://ecma-international.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的技术委员会 39）在 [GitHub](https://github.com/tc39/ecma262?ref=blog.stdlib.io\&utm_source=chatgpt.com) 上公开编写这份规范。如今，Ecma 每年都会发布一个带有年份标记的版本。目前的版本是 ECMAScript 2026，也就是第 17 版。[2](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-2)

与规范相配套的是官方测试套件 [**test262**](https://github.com/tc39/test262?ref=blog.stdlib.io\&utm_source=chatgpt.com)：它包含超过 50,000 个小型测试，用于测试语言本身及其国际化 API。[3](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-3) TC39 将这两者分别维护。规范说明语言是什么，而测试套件则用于检查某个实现是否符合规范。许多引擎都会实现这份规范，并使用该测试套件检验自身。

![alt text](../../assets/figure-1-host-and-engine-tall@3x.png)

**一份定义，多种实现：**它们之中没有哪一个是参考实现；每一个都遵循同一份文档。

事情一开始并不是这样的。最初只有一种实现：*Mocha*（后来更名为 *LiveScript*），由 Brendan Eich 于 1995 年在 Netscape 编写。1995 年 12 月，这门语言被重新命名为 JavaScript，并于次年 3 月随 Netscape Navigator 2.0 发布。与此同时，微软的人也在开发后来被称为 *JScript* 的东西——本质上就是 Internet Explorer 对 Netscape JavaScript 的回应。根据 Allen Wirfs-Brock 和 Brendan Eich 对这段历史的记述，在这门语言诞生后的第一年，Web 开发者就已经开始“遇到 Netscape 的 JavaScript 与微软逆向工程实现之间的互操作性问题”。[4](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-4) 两种浏览器、两种引擎，网页在不同浏览器中的表现也不一样。标准化工作于 1996 年在 Ecma International 启动，第一份以 ECMAScript 命名的标准则于 1997 年发布。[4](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-4) 下方的时间线从那时开始，一直延伸到 ESNext（对未来版本的一种非正式称呼）。[5](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-5)

![alt text](../../assets/figure-2-browser-tall@3x.png)

**先有实现，后有规范：**这门语言最初就是 Netscape 所发布的东西，后来 ECMA-262 才出现，用来确立一个统一的定义。ECMAScript 的版本简称 ES，最初采用数字编号，直到第六版；第六版同时也是第一个采用年份命名的版本，即 ES2015。资料来源：[Wirfs-Brock 和 Eich](https://doi.org/10.1145/3386327?ref=blog.stdlib.io\&utm_source=chatgpt.com)；[Ecma，ECMA-262](https://ecma-international.org/publications-and-standards/standards/ecma-262/?ref=blog.stdlib.io\&utm_source=chatgpt.com)；[tc39.es/ecma262](https://tc39.es/ecma262/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。

如果想了解更完整的历史，可以阅读 Wirfs-Brock 和 Eich 的论文原文；[4](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-4) 也可以阅读 [Deno](https://deno.com/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的《A brief history of JavaScript》，它介绍的内容远不止 ECMAScript 版本，还涉及浏览器、运行时和开发工具。[6](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-6)

对于某些语言来说，其主要实现实际上就等同于这门语言本身。Rust 有自己的规范团队，并且 Rust 项目在 2025 年采用了一份规范 FLS（最初称为 Ferrocene Language Specification）。不过，FLS 描述的是“由 Rust 编译器（rustc）实现的 Rust”；如果存在疑问，它“更倾向于记录 rustc 的行为，而不是声称规范本身是正确的”。[7](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-7)

JavaScript 并非如此。没有任何一个引擎*就是* JavaScript。我们中的大多数人一天之内都会使用不止一种引擎：笔记本电脑上的 Chrome 使用 [V8](https://v8.dev/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，手机上的 Safari 使用 [JavaScriptCore](https://webkit.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。任何按照 ECMA-262 所描述的方式运行 JavaScript 的程序（即符合规范的程序），都可以称为 JavaScript 引擎——无论它用什么语言编写、体积有多小，也无论它运行在哪里。

JavaScript 并不是唯一具有这种特点的语言。C 有自己的标准 ISO/IEC 9899，也有许多编译器，例如 [GCC](https://gcc.gnu.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com)（GNU Compiler Collection，GNU 编译器套件）和 [Clang](https://clang.llvm.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。SQL 也有标准 ISO/IEC 9075，以及许多各自以略有不同的方式实现该标准的数据库。[8](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-8) Rust 也不是唯一一门在实践中由单一实现定义的语言。Perl 5 就是一个典型例子：它的文档以其解释器（小写的 `perl`）为依据，而不是反过来。那句广为流传的说法是：“只有 perl 才能解析 Perl。”[9](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-9)

## `console.log`**&#x20;从何而来？**

ECMA-262 的范围比你想象的要窄。规范定义了数字、字符串、对象、函数、类型化数组以及语言中的其他内容。但它**并没有**定义读取文件、建立网络连接、向终端打印内容，或者通过文件名加载另一个文件的方式。[10](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-10) 它完全没有定义输入或输出。[11](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-11)

这也包括 `console.log` 和浏览器中的开发者工具控制台：它们都不属于这门语言。`fetch`、`setTimeout` 和 `require` 也不属于语言本身。

这些功能来自运行代码的程序。引擎总是存在于某个提供其他功能的环境之中，这个环境就是它的*宿主*（其中一些宿主也被称为**运行时**）。你将 JavaScript 文件交给宿主；宿主内部的引擎负责执行代码；而所有与外部世界交互的功能，例如页面、文件、网络和定时器，都由宿主提供。

![alt text](../../assets/figure-3-types-of-hosts-tall@3x.png)

**引擎负责实现语言：**所有与外部世界交互的功能都来自宿主。来源：MDN，《Language and runtime》。

浏览器是大多数人最先接触到的宿主。你打开一个网页，浏览器就会运行其中的 JavaScript。浏览器内部某处存在一个负责执行代码的部分，也就是引擎。在 Chrome 中，这个引擎就是 V8：Chrome 将代码交给 V8，同时提供页面、网络和定时器。Firefox 通过自己的引擎 [SpiderMonkey](https://spidermonkey.dev/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 做同样的事情；Safari 则使用 JavaScriptCore。如果你读过 [*Write It Like C*](https://blog.stdlib.io/write-it-like-c-what-v8s-optimizing-compilers-explain-about-the-zen-of-stdlib/?utm_source=chatgpt.com)，那篇文章聚焦于一个引擎——V8。而在这里，我们将把视角放宽。

![alt text](../../assets/figure-4-inside-the-engine-tall@3x.png)

**每种浏览器的结构都相同：**变化的只是方框内部的名称。来源：[MDN，《JavaScript implementations》](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/JavaScript_technologies_overview?ref=blog.stdlib.io\&utm_source=chatgpt.com#javascript_implementations)，阅读日期：2026 年 11 月 16 日。

浏览器只是众多宿主类型中的一种。像 [Node.js](https://nodejs.org/en?ref=blog.stdlib.io\&utm_source=chatgpt.com) 这样的运行时提供文件、网络和模块功能。像 [MicroQuickJS](https://github.com/bellard/mquickjs?ref=blog.stdlib.io\&utm_source=chatgpt.com) 附带的 Shell，则提供一个简易命令行环境。像 [Moddable SDK](https://www.moddable.com/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 这样的设备 SDK（软件开发工具包）提供硬件、网络和图形功能。而像 [scriptc](https://scriptc.dev/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 这样的编译器则是个例外：它生成的程序运行时内部不包含任何引擎。

![alt text](../../assets/figure-a-implementation-to-specification-tall@3x.png)

**编译器是个例外：**用 scriptc 自己的话说：“编译后的程序不嵌入 JavaScript 引擎……”

## **引擎与运行时**

这就是你会经常看到的两个词所代表的区别：

- **引擎（Engine）：**负责执行 JavaScript 的部分。把源代码交给它，它就会运行代码；但引擎本身没有文件、网络，也没有事件循环。V8、SpiderMonkey 和 JavaScriptCore 分别是 Chrome、Firefox 和 Safari 中使用的引擎。此外还有一些体积更小的引擎：[QuickJS](https://bellard.org/quickjs/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，Fabrice Bellard 将其描述为小巧且可嵌入的引擎；以及 [QuickJS-ng](https://quickjs-ng.github.io/quickjs/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，它对自己的描述也相同。[12](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-12)
- **运行时（Runtime）：**引擎加上程序与外部世界交互所需的功能（文件、网络、模块、定时器和事件循环），并将它们打包成一个可以用来运行程序的环境。Node.js、Deno 和 [Bun](https://bun.com/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 都是运行时。

**三个层次：**定义语言的规范、承载语言的宿主，以及执行语言的引擎。

| **层次**                | **含义**                                                           | **示例**                    |
| --------------------- | ---------------------------------------------------------------- | ------------------------- |
| **规范（Specification）** | 由 TC39 编写、Ecma International 每年发布的 ECMA-262；test262 用于检查引擎是否符合规范 | ECMAScript 2026           |
| **运行时（宿主）**           | 内嵌引擎，并提供文件、网络、模块和事件循环；在浏览器中则由网页环境承担宿主的角色                         | Node.js、Deno、Bun、浏览器      |
| **引擎（Engine）**        | 执行 JavaScript                                                    | V8、QuickJS、JavaScriptCore |

规范本身用来指代运行时的词是 *host*（宿主），而 [MDN](https://developer.mozilla.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的“JavaScript execution model”页面则使用 *host environment*（宿主环境）这个说法：它是为引擎提供“特定于环境的机制”，使引擎能够“与外部世界交互”的部分。[13](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-13) 浏览器同样是宿主，即使没人会把 Chrome 称为“运行时”。每个运行时都是宿主，但并非每个宿主都会被称为运行时。

因此，当有人说“JavaScript 做不到某件事”时，他们通常真正想表达的是：自己正在使用的宿主没有提供相应功能。

在引擎内部，通常会采用下面这种结构。当然，这只是一个一般性的示意，并不适用于所有引擎。**解析器（parser）**会将 JavaScript 源代码转换为抽象语法树（AST），也就是一棵表示程序结构的树。随后，引擎将 AST 编译为字节码，再由解释器执行字节码。只有那些被频繁执行的代码（即“热点代码”）才会继续向下处理：即时编译器（JIT）将它们的字节码转换为机器码。解析器、解释器和 JIT 编译器都属于引擎的一部分；而 AST、字节码和机器码，则是代码在这一过程中转换成的不同形式。

不同引擎的实现并不相同。有些引擎会跳过某些步骤：QuickJS 不生成 AST，而是直接生成字节码；[Elk](https://cesanta.com/elk?ref=blog.stdlib.io\&utm_source=chatgpt.com) 则直接解释源代码。[14](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-14) 还有一些工具会采用提前编译的方式，在程序运行时完全不需要引擎。

![alt text](../../assets/what_runs_your_javascript_og.png)

**图示阅读方式：**白色方框表示代码在不同阶段的形式，箭头旁边标注了负责执行转换的组件，以及解析器生成的语法树。不同引擎的实现有所不同：QuickJS 跳过语法树，Elk 直接解释源代码，还有一些工具采用提前编译的方式。

本文就介绍到这个深度；[*Write It Like C*](https://blog.stdlib.io/write-it-like-c-what-v8s-optimizing-compilers-explain-about-the-zen-of-stdlib/?utm_source=chatgpt.com) 则详细介绍了 V8 是如何实现这些过程的。

在引擎列表中，还会出现另外两类项目，了解它们的基本特征很有帮助：

- **解析器（Parser）：**将源代码转换为语法树，到此为止，不会执行任何代码。[Acorn](https://github.com/acornjs/acorn?ref=blog.stdlib.io\&utm_source=chatgpt.com) 和 [Babel 的 parser](https://babeljs.io/docs/babel-parser?ref=blog.stdlib.io\&utm_source=chatgpt.com) 都是解析器；代码改写、Lint 检查和打包工具都会使用它们。
- **绑定（Binding）：**一种胶水层，使另一种语言能够驱动现有的引擎。[v8go](https://rogchap.com/v8go?ref=blog.stdlib.io\&utm_source=chatgpt.com) 通过嵌入 V8，让 Go 程序能够运行 JavaScript。绑定并不是一个新的引擎，因此通过 v8go 运行的代码，实际上仍然是在 V8 上运行。

有些项目会用多个名称来描述自己。[GraalJS](https://www.graalvm.org/javascript/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 称自己为“JavaScript 引擎”，但紧接着又称自己为“符合 ECMAScript 规范的运行时”。[Porffor](https://porffor.dev/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的 README 则同时使用了“编译器”“引擎”和“运行时”这几个词来描述同一个项目。[15](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-15) 这两种说法都没有错。判断一个项目的关键，在于它实际提供了什么，而不是它如何称呼自己。

## **运行时：它们运行在哪里，又有什么用途？**

运行时是大多数开发者需要选择的部分，它们主要有两个方面的区别：运行在哪里，以及用于什么目的。

- **Node.js** 是大多数人所说的“浏览器之外的 JavaScript”运行时。它将自己描述为“一个开源、跨平台的 JavaScript 运行时环境”，[16](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-16) 并且基于 Google 的 V8 构建。[17](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-17)
- **Deno** 将自己描述为“一个默认采用安全配置的 JavaScript、TypeScript 和 WebAssembly 运行时”，同样基于 V8 构建。[18](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-18)
- **Bun** 首先将自己定位为“面向 JavaScript 和 TypeScript 应用的一体化工具包”。它的核心是一个运行时，旨在“作为 Node.js 的直接替代品”，底层由 JavaScriptCore 驱动。[19](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-19) 它与 Node.js 承担相同的工作，但使用了不同的引擎。
- **Moddable SDK** 是一套“用于创建微控制器应用程序的开发工具和运行时软件”，以 [XS](https://github.com/Moddable-OpenSource/moddable/tree/public/xs?ref=blog.stdlib.io\&utm_source=chatgpt.com) 引擎为基础，支持“网络通信、传感器、具有丰富视觉效果的触摸屏”等功能。[20](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-20)

由于运行时负责提供宿主 API，你遇到的大多数兼容性问题实际上都出在这一层：在 Node.js 中读取文件的代码，放到浏览器中就无法运行，而这与引擎无关。ECMA-262 将这些 API 留给宿主自行定义。[21](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-21)

## **JavaScript 引擎动物园**

把前面介绍的内容放在一起，你就会看到一个引擎动物园：其中有比大多数开发者听说过的更多的 JavaScript 引擎和运行时，而且其中许多目前仍在某些地方积极使用。人们称它为“动物园”，是因为从外部看，它确实很像一个动物园：几十种不同的“物种”，都能看出 JavaScript 的共同特征，却分别适应着各自的生存环境。

这个动物园之所以存在，有两个原因。第一个原因来自前面介绍的历史：既然没有任何一个引擎就是这门语言，那么任何人都可以构建自己的引擎，而规范和 test262 则告诉他们自己的实现与标准有多接近。第二个原因在于每个项目的\*用途\*，这也是多样性真正产生的地方。下面列出其中一些项目，并按照它们存在的原因进行分类。其余项目可以在 JavaScript 引擎动物园中找到。

它们主要有以下四个方面的区别：

- 对运行设备的资源要求有多高
- 实现了语言中的多少内容
- 使用什么语言编写，以及运行在什么程序内部
- 在什么时候进行编译

### **对运行设备的资源要求有多高**

浏览器引擎需要更多内存，也需要时间进行预热。而微控制器的内存可能只有几 KB，应用程序打开一个界面时也没有时间等待。

- **MicroQuickJS** 由 Fabrice Bellard 和 Charlie Gordon 开发，是一个“面向嵌入式系统的 JavaScript 引擎”，运行时所需的 RAM“最低可达 10 KB”。[22](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-22)
- [**Hermes**](https://github.com/meta/hermes?ref=blog.stdlib.io\&utm_source=chatgpt.com) 是一个“为快速启动和低内存占用而构建的 JavaScript 引擎”，专为 [React Native](https://reactnative.dev/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 创建。[23](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-23)

### **实现了语言中的多少内容**

浏览器引擎基本上实现了 ECMA-262 的全部内容，并且会随着新版本的发布不断跟进。在引擎动物园中更靠后的位置，引擎则可以自行选择实现哪些内容。

- **子集（A subset）。**Elk 实现了“一个小巧但可用的 ES6 子集”（即 ECMAScript 2015），并在它的功能列表中说明了具体含义：“字符串是二进制数据块，而不是 Unicode 字符串：`'Київ'.length === 8`。”[24](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-24) 符合规范的引擎返回的结果应该是 `4`。Elk 计算的是字节数。这并不是一个后来才被发现的 bug，而是项目主动声明的一项设计决定，涉及字符串本身究竟*是什么*。此外，Elk“甚至没有标准库”：核心语言以外的任何功能，都需要由嵌入它的程序从 C/C++ 固件中导入。
- **严格按照规范文档实现（The document, as written）。**[engine262](https://engine262.js.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 是“使用 JavaScript 实现 ECMA-262”的项目，并将“100% 符合规范”列为首要目标。[25](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-25) 它逐步遵循规范中的描述，因此在检查规范文档究竟规定了什么时非常有用。

子集的历史比上述项目都要久远。大约在 2001 年，Ecma 甚至批准了第三版标准的一个“精简配置文件”（Compact Profile），即 ECMA-327。它允许面向资源受限环境的实现省略 `with`、`eval` 和 `Function` 构造函数，同时仍然符合该配置文件的要求。该标准于 2015 年被撤销。Wirfs-Brock 和 Eich 对它的评论，恰好概括了这一方面的整体情况：“如果面向这类环境的实现需要排除某些功能，它们只需直接排除即可。”[26](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-26)

### **使用什么语言编写，以及运行在什么程序内部**

一个用 Rust、Go 或 Java 编写、并且需要运行用户脚本的应用程序，需要一个能够链接到自身进程中的引擎。因此，也就出现了使用这些语言编写的引擎。[Boa](https://boajs.dev/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 使用 Rust 编写，它自己的介绍是“可以相当容易地嵌入 Rust 项目”；[goja](https://github.com/dop251/goja?ref=blog.stdlib.io\&utm_source=chatgpt.com) 使用 Go 编写；而 GraalJS 则表示，“你可以轻松地将 JavaScript 嵌入 Java 应用程序中”。[27](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-27) 前面提到的 engine262 使用 JavaScript 编写：也就是说，一个 JavaScript 引擎运行在另一个 JavaScript 引擎内部。

这里有一个词需要注意：*可嵌入（embeddable）*，指的是被设计成能够放进另一个程序中运行，例如 Boa 或 goja；它与 *嵌入式（embedded）* 并不是一回事，后者指的是为嵌入式硬件设计，例如 MicroQuickJS。有些引擎同时具备这两种特征，这也是人们容易将它们混为一谈的原因。

### **在什么时候进行编译**

典型的引擎会读取并运行你的代码，而不同引擎的区别在于，它们会在\*什么时候\*进行主要的代码转换。

- **程序运行期间。**V8 首先解释执行字节码，然后将频繁运行的部分即时编译为机器码。*Write It Like C* 对此有更详细的介绍。
- **程序发布之前。**scriptc 是一个提前编译（ahead-of-time）的编译器：它将 JavaScript 转换为原生程序，因此程序运行时不会再有任何东西读取 JavaScript。用它自己的话说：“编译后的程序不嵌入 JavaScript 引擎，因此无法在运行时执行 JavaScript 源代码。”[28](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-28)
- **两者兼有。**Hermes 的“整体设计都围绕着提前编译 JavaScript 展开”：应用程序发布时携带的是“精简的字节码”，然后由引擎中的解释器执行这些字节码。[29](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-29)

### **这些维度并不相互对应**

人们很容易把上述四个维度理解成同一条尺度：一端是体积庞大、功能完整的引擎，另一端则是体积小、功能不完整的引擎。但事实并非如此。QuickJS-ng 体积小巧、可以嵌入其他程序，同时仍然覆盖了语言的大部分功能。[30](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-30) 而且，这些维度并不存在所谓的优劣之分：对于一台只有 10 KB RAM 的设备来说，采用语言子集才是正确的选择。

## **引擎如何描述自己**

如果任何人都可以构建一个引擎，那么我们该如何知道自己得到的究竟是什么？大多数时候，你需要阅读引擎自己公布的信息。有些引擎会发布一份列表，说明自己省略或修改了哪些内容。阅读这类列表时，应该把它看作一份有具体依据的实现说明，而不是一份排名。

- **Hermes** 是 React Native 的默认引擎，它维护了一份文档，列出了自己相对于规范所做的“有意差异”，并逐一说明了这些差异的原因。[31](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-31) 其中大多数涉及宽松模式（非严格模式）下的一些边缘情况，而且每一种情况都“极少出现”。其中有一项实际上并不属于偏离规范：`localeCompare` 会忽略你传入的 locale，而文档明确说明“ECMA-262 允许这样做”。这里的设计考虑是体积：它使用的排序表“约为 110 KB，而且不需要系统库”。
- **XS** 是 Moddable SDK 中使用的引擎，它也发布了自己的符合性文档。它通过自己的测试框架运行 test262，并说明跳过了哪些测试以及原因：国际化测试被跳过，是因为“XS 没有实现 ECMA-402，即国际化 API 规范”；而只适用于 Web 浏览器的功能测试被跳过，是因为“没有任何 XS 宿主是 Web 浏览器”。[32](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-32)
- **scriptc** 发布的不是评分，而是一份限制说明页面。它“根据 es2025 标准库检查程序”，并列出哪些内容无法编译。[28](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-28)

项目自己的描述能告诉你它的用途，而独立测试则能检验它的实际表现。[test262.fyi](https://test262.fyi/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 每天都会使用官方测试套件对许多引擎进行测试。[33](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-33) 如果想了解性能，则可以查看 [JavaScript 引擎基准测试](https://ahaoboy.github.io/js-engine-benchmark/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[34](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-34)

还有一点值得了解：符合规范与行为一致，并不是同一个承诺。规范允许某些结果存在差异，因此两个引擎即使都符合规范，也仍然可能给出不同的结果。[35](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fn-35)

这些内容并不意味着某个引擎才是真正的 JavaScript，而其他引擎都只是它的复制品。它们都是同一份规范的实现，只是分别为各自的使用场景而构建。然而，即使每个引擎都符合规范，把相同的数学运算交给它们，也不一定会得到相同的答案。在[下一篇文章](https://blog.stdlib.io/whose-maths-is-it/?utm_source=chatgpt.com)中，我们将进一步探讨这种“符合规范却仍然存在分歧”的悖论在数学运算中是如何体现的。

*Mara Averick 是 [Quansight](https://quansight.com/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的开发者布道师，也是 [stdlib](https://github.com/stdlib-js/stdlib?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的贡献者体验负责人。*

[stdlib](https://github.com/stdlib-js/stdlib?ref=blog.stdlib.io\&utm_source=chatgpt.com) 是一个开源软件项目，致力于提供一套全面、可靠且高性能的库，以加快项目开发进程，让你可以放心地依赖这些经过专业精心打造的高质量软件。

如果你喜欢这篇文章，欢迎在 [GitHub](https://github.com/stdlib-js/stdlib?ref=blog.stdlib.io\&utm_source=chatgpt.com) 上为项目点一颗星 🌟，也可以考虑[支持](https://opencollective.com/stdlib?ref=blog.stdlib.io\&utm_source=chatgpt.com)这个项目。你的贡献和持续支持有助于确保项目的长期发展，我们对此深表感谢！

## **致谢**

这项工作部分得到了美国国家科学基金会的资助，资助编号为 [2449410](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2449410\&HistoricalAwards=false\&ref=blog.stdlib.io\&utm_source=chatgpt.com)。

> 免责声明：本材料中表达的任何观点、研究结果、结论或建议均属于作者本人，并不一定反映美国国家科学基金会的观点。

## **脚注**

1\. [JavaScript 引擎动物园](https://zoo.js.org/?ref=blog.stdlib.io\&utm_source=chatgpt.com)来自 [`ivankra/javascript-zoo`](https://github.com/ivankra/javascript-zoo/tree/a17d4e0aabe52719fab1074f4b566d16d08a563c?ref=blog.stdlib.io\&utm_source=chatgpt.com) 项目的 `a17d4e0` 提交版本。在该提交中，`engines/` 文件夹包含 144 个条目（统计日期：2026 年 10 月 30 日），其中一些实际上是运行时或不同变体，而不是独立的引擎。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-1-1)

2\. Ecma International，《[*ECMA-262，第 17 版：ECMAScript 2026 语言规范*](https://ecma-international.org/wp-content/uploads/ECMA-262_17th_edition_june_2026.pdf?ref=blog.stdlib.io\&utm_source=chatgpt.com)》，2026 年 6 月（PDF）；也可以阅读 [HTML 版本](https://262.ecma-international.org/17.0/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。下一版的工作草案位于 [tc39.es/ecma262](https://tc39.es/ecma262/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-2-1)

3\. 根据 2026 年 11 月 6 日 `main` 分支上的 [`63d939f`](https://github.com/tc39/test262/tree/63d939fbac5ab274172d39f150eb61be45b1fe6b/test?ref=blog.stdlib.io\&utm_source=chatgpt.com) 提交统计：`test/` 目录下共有 53,790 个测试文件，不包括 `*_FIXTURE.js` 辅助文件。其中，`test/intl402` 下有 3,393 个文件，用于测试拥有独立规范的国际化 API；`test/staging` 下有 1,487 个文件，这些测试尚未移入主目录。排除这两个目录后，剩余 48,910 个文件。这些数字统计的是文件，而不是测试运行次数：除非测试另有标记，否则测试运行器会[执行两次](https://github.com/tc39/test262/blob/63d939fbac5ab274172d39f150eb61be45b1fe6b/INTERPRETING.md?ref=blog.stdlib.io\&utm_source=chatgpt.com#L130-L131)，分别采用严格模式和非严格模式。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-3-1)

4\. Allen Wirfs-Brock 和 Brendan Eich，《JavaScript：最初的 20 年》，发表于 *Proceedings of the ACM on Programming Languages* 第 4 卷（HOPL），文章编号 77，2020 年，[doi:10.1145/3386327](https://doi.org/10.1145/3386327?ref=blog.stdlib.io\&utm_source=chatgpt.com)。文中的引文，以及 1996 年和 1997 年的日期，来自论文第 77:3 页。1995—1996 年的事件记载于论文附录 E.1，即[作者修订版](https://zenodo.org/records/4960086?ref=blog.stdlib.io\&utm_source=chatgpt.com)第 136 页。[↩1](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-4-1) [↩2](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-4-2) [↩3](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-4-3)

5\. ESNext 是一种非正式称呼，并不是 Ecma 使用的正式名称。它表示阅读时的下一个版本：即 [tc39.es/ecma262](https://tc39.es/ecma262/?ref=blog.stdlib.io\&utm_source=chatgpt.com) 上的 ES2027 草案。该草案包含 TC39 列为“已经或即将纳入最新草案”的已完成提案（见 [`07002d4` 版本的 `finished-proposals.md`](https://github.com/tc39/proposals/blob/07002d4d999558b9c7326f98e5134e0222b13808/finished-proposals.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)，两者的阅读日期均为 2026 年 11 月 15 日）；对于某些提案，它也包括仍在进行中的内容。[ECMAScript Next 兼容性表](https://compat-table.github.io/compat-table/esnext/?ref=blog.stdlib.io\&utm_source=chatgpt.com)也采用了这一含义，即“尚未纳入当前 ECMAScript 标准，但已处于 TC39 流程某个成熟阶段的提案”（见 [`0ad4479` 版本的源代码](https://github.com/compat-table/compat-table/blob/0ad4479cc670fd98937044dc9273282d9ae94cfb/esnext/index.html?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期：2026 年 11 月 16 日）。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-5-1)

6\. Deno，《[JavaScript 简史](https://deno.com/blog/history-of-javascript?ref=blog.stdlib.io\&utm_source=chatgpt.com)》，2025 年 5 月 22 日；阅读日期：2026 年 11 月 15 日（[存档版本](https://archive.is/UW0F8?ref=blog.stdlib.io\&utm_source=chatgpt.com)）。其中部分日期与 Ecma 以及 Wirfs-Brock 和 Eich 的记载不同。本文时间线采用的是后两者的日期。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-6-1)

7\. Rust 项目的规范团队于 2025 年 3 月 26 日发布了[采用该规范的公告](https://blog.rust-lang.org/2025/03/26/adopting-the-fls/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，其中表示项目将“放弃展开全称，直接称其为 FLS”。文中的引文来自 FLS 的[§1.1 范围](https://rust-lang.github.io/fls/general.html?ref=blog.stdlib.io\&utm_source=chatgpt.com#scope)，该版本基于提交 `460668a`，描述的是 rustc 1.99.0 版本；FLS 将这一节标记为说明性内容。两者的阅读日期均为 2026 年 11 月 16 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-7-1)

8\. C 语言标准：根据 C 标准委员会 WG14 的资料，[ISO/IEC 9899](https://www.open-std.org/jtc1/sc22/wg14/?ref=blog.stdlib.io\&utm_source=chatgpt.com)。SQL 标准：ISO/IEC 9075 是一套由多个部分组成的标准，其中[第 2 部分 Foundation](https://www.iso.org/standard/76584.html?ref=blog.stdlib.io\&utm_source=chatgpt.com) 是核心语言。两者的阅读日期均为 2026 年 11 月 2 日。关于不同数据库之间的差异，PostgreSQL 18 自身的 [SQL 符合性附录](https://www.postgresql.org/docs/18/features.html?ref=blog.stdlib.io\&utm_source=chatgpt.com)表示，它“支持 SQL:2023 的大多数主要功能”，并且“目前没有任何版本的数据库管理系统声称完全符合 Core SQL:2023”。阅读日期：2026 年 11 月 16 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-8-1)

9\. Perl 自己的[政策文档](https://perldoc.perl.org/perlpolicy?ref=blog.stdlib.io\&utm_source=chatgpt.com)要求其文档“准确反映当前实现”。大小写的区别来自 [perlfaq1](https://perldoc.perl.org/perlfaq1?ref=blog.stdlib.io\&utm_source=chatgpt.com)：“Perl”是语言的名称，而 `perl` 是解释器。那句格言则来自用于将 Perl 源代码作为文档解析的模块 [PPI](https://metacpan.org/pod/PPI?ref=blog.stdlib.io\&utm_source=chatgpt.com) 的文档（1.291 版本，“Background”部分）。文档将“Nothing but perl can parse Perl”（只有 perl 才能解析 Perl）这一说法的提出归功于 Tom Christiansen，并指出更短的版本是“如今更常见的说法”，但没有为其注明提出者。以上资料的阅读日期均为 2026 年 11 月 16 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-9-1)

10\. `import` 是语言语法，但查找并加载它所指向的文件，是由宿主定义的操作：ECMA-262 第 17 版，[§16.2.1.10，HostLoadImportedModule](https://262.ecma-international.org/17.0/index.html?ref=blog.stdlib.io\&utm_source=chatgpt.com#sec-HostLoadImportedModule)（[PDF](https://ecma-international.org/wp-content/uploads/ECMA-262_17th_edition_june_2026.pdf?ref=blog.stdlib.io\&utm_source=chatgpt.com)，第 432 页）。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-10-1)

11\. MDN 贡献者，《[语言与运行时](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Language_overview?ref=blog.stdlib.io\&utm_source=chatgpt.com#language_and_runtime)》，收录于 MDN Web Docs 的《JavaScript 语言概述》，阅读日期为 2026 年 11 月 4 日，依据其 [`a4fcf79` 版本的源文件](https://github.com/mdn/content/blob/a4fcf79b60471db6f148fa4ba36f2cdeafbbeb70/files/en-us/web/javascript/guide/language_overview/index.md?ref=blog.stdlib.io\&utm_source=chatgpt.com#L810-L816)阅读（[存档版本](https://web.archive.org/web/20261018110516/https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Language_overview?utm_source=chatgpt.com#language_and_runtime)）。核心规范“专注于纯计算逻辑，不涉及任何输入/输出”；如果没有运行时层面的 API，尤其是 `console.log()`，程序的行为“将完全无法被观察到”。ECMA-262 在自己的概述部分（非规范性内容）中也表达了类似观点：“这里定义的 ECMAScript 并非旨在实现计算上的自给自足；事实上，这份规范没有规定如何输入外部数据，也没有规定如何输出计算结果。”（ECMA-262 第 17 版，[§4 概述](https://262.ecma-international.org/17.0/index.html?ref=blog.stdlib.io\&utm_source=chatgpt.com#sec-overview)；[PDF](https://ecma-international.org/wp-content/uploads/ECMA-262_17th_edition_june_2026.pdf?ref=blog.stdlib.io\&utm_source=chatgpt.com)，第 26 页。）[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-11-1)

12\. QuickJS：Fabrice Bellard 的[项目页面](https://bellard.org/quickjs/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期为 2026 年 11 月 16 日。QuickJS-ng：“一个小巧且可嵌入的 JavaScript 引擎”，见其 [`7a23d8e` 版本的 README](https://github.com/quickjs-ng/quickjs/blob/7a23d8e3fedb010070ef1a03873c55500c7aa1a9/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-12-1)

13\. MDN 贡献者，《[JavaScript 执行模型](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model?ref=blog.stdlib.io\&utm_source=chatgpt.com)》，MDN Web Docs，“The engine and the host”部分。阅读日期为 2026 年 11 月 16 日，依据 [`mdn/content` 的 `9de1491` 版本](https://github.com/mdn/content/blob/9de14917b151f7db567a65d44c2685cea754b12a/files/en-us/web/javascript/reference/execution_model/index.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)阅读。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-13-1)

14\. QuickJS：[`7d1c13c` 版本的 `doc/quickjs.texi`](https://github.com/bellard/quickjs/blob/7d1c13c5d8f8c6b32893786ed35cdcebd88194d2/doc/quickjs.texi?ref=blog.stdlib.io\&utm_source=chatgpt.com#L917-L919)。Elk：“没有字节码，直接解释执行 JS 代码”，见 [`71a86fa` 版本的 README](https://github.com/cesanta/elk/blob/71a86fa2fef146696be9ae66715bf3f91d0a5f2c/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-14-1)

15\. GraalJS：“一个基于 GraalVM、使用 Java 实现的 JavaScript 引擎”，以及“一个符合 ECMAScript 规范、用于执行 JavaScript 和 Node.js 应用程序的运行时”，见 [`7cb99ef` 版本的 README](https://github.com/oracle/graaljs/blob/7cb99ef3a7865c545b9e1dd2ef242f8a7b63f0cd/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。Porffor 中的 AOT 是 ahead-of-time（提前编译）的缩写。其 README 将它描述为“一个 JavaScript 提前编译器”，以及“一个 100% 采用 AOT 编译的 JS 引擎/运行时”，见 [`0c135ce` 版本的 README](https://github.com/CanadaHonk/porffor/blob/0c135ce2f36fdd3467d5a58daa92283810705a51/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-15-1)

16\. Node.js，[`502c117` 版本的 README](https://github.com/nodejs/node/blob/502c117e8ef08410d7ed6a4ac87d109be56b69f6/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期为 2026 年 10 月 29 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-16-1)

17\. MDN 贡献者，《[JavaScript 实现](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/JavaScript_technologies_overview?ref=blog.stdlib.io\&utm_source=chatgpt.com#javascript_implementations)》，收录于 MDN Web Docs 的《JavaScript 技术概述》。该文将 Node.js 列为 V8 在浏览器之外的应用之一；阅读日期为 2026 年 11 月 16 日，依据 [`2a563c9` 版本的源文件](https://github.com/mdn/content/blob/2a563c927890794b513523649ccfbbe48d336465/files/en-us/web/javascript/reference/javascript_technologies_overview/index.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)阅读。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-17-1)

18\. Deno，[`e7b39eb` 版本的 README](https://github.com/denoland/deno/blob/e7b39ebd55c85aaf6a29290c1f5a99e2e21e09dd/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-18-1)

19\. Bun，[`da867c6` 版本的 README](https://github.com/oven-sh/bun/blob/da867c60bf0bcbf9d6d36994f8ca0efa42075115/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-19-1)

20\. Moddable SDK 的 [`80076c4` 版本 README](https://github.com/Moddable-OpenSource/moddable/tree/80076c48f5ab87ce29de728071b7408599071a12?ref=blog.stdlib.io\&utm_source=chatgpt.com)，其中也将 XS 称为“位于 Moddable SDK 核心位置的 XS JavaScript 引擎”；关于它所支持的功能，则参见 [moddable.com](https://www.moddable.com/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期为 2026 年 10 月 29 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-20-1)

21\. 另外两项较新的 Ecma 标准定义了由宿主提供的 API。[ECMA-419](https://github.com/EcmaTC53/spec/tree/4c2303b4283995840f94dc8eb4849af03e3371a8?ref=blog.stdlib.io\&utm_source=chatgpt.com) 由 TC53 制定，是“ECMAScript® 嵌入式系统 API 规范”，用于定义嵌入式硬件的标准 API。Moddable 表示，其“向 ECMA-419 的迁移工作已接近完成”（[moddable.com](https://www.moddable.com/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期：2026 年 10 月 29 日）。[ECMA-429](https://github.com/WinterTC55/proposal-minimum-common-api/tree/008b840d4eb624c5ab466b069a79cbea67d57c90?ref=blog.stdlib.io\&utm_source=chatgpt.com) 由 TC55（“WinterTC”）制定，是面向服务器运行时的“最小通用 Web API”。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-21-1)

22\. MicroQuickJS，[`6d4d7eb` 版本的 README](https://github.com/bellard/mquickjs/blob/6d4d7eb6b99011d5aab6e88a9b99e8fd4d86c6e9/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-22-1)

23\. Hermes，`static_h` 分支上 [`c319a1a` 版本的 README](https://github.com/meta/hermes/blob/c319a1a0dd2d90b5032f34811cac755a24bca937/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)，提交日期为 2026 年 11 月 14 日，阅读日期为 2026 年 11 月 16 日。文中写道：“Hermes 是为 React Native 创建的，并且是 React Native 的默认引擎。”[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-23-1)

24\. Elk，[`71a86fa` 版本的 README](https://github.com/cesanta/elk/blob/71a86fa2fef146696be9ae66715bf3f91d0a5f2c/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。符合规范的引擎中，字符串的 `.length` 计算的是 UTF-16 代码单元数量；西里尔字母组成的“Київ”包含四个字母，每个字母占一个代码单元，因此结果是 `4`。而 Elk 返回的 `8`，实际上是该字符串的 UTF-8 字节数。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-24-1)

25\. engine262，[`d553e7b` 版本的 README](https://github.com/engine262/engine262/tree/d553e7b52501fbc47eae981c8d0fa7a5c26d0171?ref=blog.stdlib.io\&utm_source=chatgpt.com)。“100% 符合规范”是项目声明的目标，而不是实际测试得出的分数。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-25-1)

26\. Wirfs-Brock 和 Eich，《JavaScript：最初的 20 年》，第 77:58 页。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-26-1)

27\. Boa 的[介绍页面](https://boajs.dev/about?ref=blog.stdlib.io\&utm_source=chatgpt.com#about-boa)，阅读日期为 2026 年 10 月 25 日。GraalJS：[`7cb99ef` 版本的 README](https://github.com/oracle/graaljs/blob/7cb99ef3a7865c545b9e1dd2ef242f8a7b63f0cd/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-27-1)

28\. scriptc，[限制说明](https://scriptc.dev/docs/limitations?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期为 2026 年 11 月 15 日。[↩1](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-28-1) [↩2](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-28-2)

29\. Hermes，`static_h` 分支上 [`c319a1a` 版本的 README](https://github.com/meta/hermes/blob/c319a1a0dd2d90b5032f34811cac755a24bca937/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)，“Ways to run code”部分：“代码经过提前编译，字节码文件通过内存映射加载，然后由解释器执行。”应用程序也可以携带原生代码，而在开发期间仍然可以直接运行源代码。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-29-1)

30\. 这一结论依据的是 JavaScript 引擎动物园自己的功能测试，而不是 test262：参见其 QuickJS-ng 条目，[`a17d4e0` 版本的 `engines/quickjs-ng`](https://github.com/ivankra/javascript-zoo/tree/a17d4e0aabe52719fab1074f4b566d16d08a563c/engines/quickjs-ng?ref=blog.stdlib.io\&utm_source=chatgpt.com)，阅读日期为 2026 年 10 月 30 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-30-1)

31\. Hermes，《[与 JavaScript 规范的不兼容之处](https://github.com/meta/hermes/blob/85480fee883ff0478f4944b1168bbc82dfe986aa/doc/SpecIncompat.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)》，位于 `static_h` 分支的 `85480fe` 版本，阅读日期为 2026 年 11 月 16 日。文档中提到 Static Hermes，而 [README](https://github.com/meta/hermes/blob/c319a1a0dd2d90b5032f34811cac755a24bca937/README.md?ref=blog.stdlib.io\&utm_source=chatgpt.com) 将其称为“在 `static_h` 分支上开发的一个综合项目的代号”。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-31-1)

32\. Moddable，《[XS 符合性](https://github.com/Moddable-OpenSource/moddable/blob/80076c48f5ab87ce29de728071b7408599071a12/documentation/xs/XS%20Conformance.md?ref=blog.stdlib.io\&utm_source=chatgpt.com)》，位于 `80076c4` 版本，修订日期为 2026 年 1 月 31 日。被跳过的 Web 浏览器测试是 test262 中的 Annex B 测试。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-32-1)

33\. [test262.fyi](https://test262.fyi/?ref=blog.stdlib.io\&utm_source=chatgpt.com)，该网站将自己描述为“每天对多种引擎运行 test262 的测试运行器”，阅读日期为 2026 年 11 月 16 日。其测试结果每天都会变化。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-33-1)

34\. ahaoboy，[`5e1b678` 版本的 `js-engine-benchmark`](https://github.com/ahaoboy/js-engine-benchmark/tree/5e1b6781173c411ce09fefe784d4caa2d49fa1d3?ref=blog.stdlib.io\&utm_source=chatgpt.com)。其 README 表示，该项目是 Mozilla 的 [arewefastyet](https://github.com/mozilla/arewefastyet/tree/d2ddc6ce1ce4f8d90606864615543708d1cfa3fd/benchmarks/v8-v7?ref=blog.stdlib.io\&utm_source=chatgpt.com) 中 V8 基准测试套件（v7）的一个分支版本；后者对应 `d2ddc6c` 提交，这是该文件夹最后一次变更的版本。阅读日期为 2026 年 11 月 16 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-34-1)

35\. ECMA-262 第 17 版，[§4.2，宿主与实现](https://262.ecma-international.org/17.0/index.html?ref=blog.stdlib.io\&utm_source=chatgpt.com#implementation-approximated)（[PDF](https://ecma-international.org/wp-content/uploads/ECMA-262_17th_edition_june_2026.pdf?ref=blog.stdlib.io\&utm_source=chatgpt.com)）定义了一种称为 *implementation-approximated*（由实现决定）的功能，并指出：“符合规范的实现可以在本规范规定的约束范围内自由选择任何行为。”阅读日期为 2026 年 11 月 16 日。[↩](https://blog.stdlib.io/what-runs-your-javascript/?utm_source=chatgpt.com#gh-fnref-35-1)