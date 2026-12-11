---
title: 'Node.js - 16. 异步编程.'
description: 'Learn Node.js'
pubDate: '2026-12-5'
---
## **异步编程基本原理**

Node.js 的 JavaScript 执行采用单线程模型。同步操作会阻塞主线程，使后续代码无法执行；异步操作则可以在等待任务完成期间继续执行其他代码。

### **同步与异步**

```
import { readFileSync, readFile } from 'node:fs'

// 同步：阻塞执行
const content = readFileSync('input.txt', 'utf-8')

// 异步：通过回调获取结果
readFile('input.txt', 'utf-8', (err, content) => {
  if (err) throw err
  console.log(content)
})
```

- 同步方法直接返回结果，发生错误时抛出异常。
- 异步方法通常通过回调函数返回结果，错误通过第一个参数传递。
- 异步操作不会阻塞主线程，后续代码可以继续执行。

### **child_process 模块**

`child_process` 用于创建子进程，将任务交由独立进程执行。

**进程与线程：**

- 进程（Process）：操作系统中运行的程序实例，拥有独立的内存空间。
- 线程（Thread）：进程内部的执行单元，同一进程中的线程共享进程资源，但各自拥有独立的执行栈。

Node.js 可以通过两个模块实现多进程和多线程：

| 模块               | 用途     |
| ---------------- | ------ |
| `child_process`  | 创建子进程  |
| `worker_threads` | 创建工作线程 |

**ChildProcess 常用方法与事件：**

| API            | 作用                      |
| -------------- | ----------------------- |
| `spawn()`      | 创建子进程并执行命令              |
| `exec()`       | 在 Shell 中执行命令           |
| `execFile()`   | 直接执行指定文件                |
| `fork()`       | 创建专门用于运行 Node.js 模块的子进程 |
| `kill()`       | 向子进程发送信号                |
| `disconnect()` | 断开父子进程之间的 IPC 通信        |

常见事件：

- `exit`：进程退出。
- `close`：进程的标准输入输出等流关闭。
- `disconnect`：IPC 通信连接断开。

## **异步执行外部命令**

`child_process` 提供三种主要的命令执行方式：

| 方法           | 特点                 | 适用场景           |
| ------------ | ------------------ | -------------- |
| `exec()`     | 通过 Shell 执行命令，缓存输出 | 命令简单、输出量较小     |
| `execFile()` | 直接执行文件，不默认启动 Shell | 执行指定程序         |
| `spawn()`    | 创建子进程，通过流处理输出      | 输出量较大、需要持续获取结果 |

### **exec**

```
import { exec } from 'node:child_process'

exec('find /usr/local -iname "node"', (err, stdout, stderr) => {
  if (err) throw err
  console.log(stdout)
})
```

- 第一个参数：Shell 命令字符串。
- 回调参数：`err`、`stdout`、`stderr`。
- 输出会被缓存，默认最大缓冲区为 1 MB，超过限制会终止子进程。

常用配置：

| 选项          | 作用                      |
| ----------- | ----------------------- |
| `cwd`       | 工作目录                    |
| `env`       | 环境变量                    |
| `encoding`  | 输出编码                    |
| `timeout`   | 超时时间                    |
| `maxBuffer` | 最大输出缓冲区                 |
| `signal`    | 使用 AbortController 终止进程 |
| `shell`     | 指定 Shell                |

### **execFile**

```
import { execFile } from 'node:child_process'

execFile('./input.js', (err, stdout, stderr) => {
  if (err) throw err
  console.log(stdout)
})
```

直接执行指定文件，不默认经过 Shell。

可执行脚本可以通过 Shebang 指定解释器：

```
#!/usr/local/bin/node
console.log('Hello World')
```
### **spawn**

通过 `child_process.spawn()` 创建子进程执行命令，使用 Stream 流式处理输入和输出。

```
import { spawn } from 'node:child_process'

const child = spawn('find', ['.', '-iname', 'node'], {
  cwd: '/usr/local'
})

child.stdout.on('data', data => {
  console.log(data.toString())
})
```

**与 exec 的区别：**

|      | `exec` | `spawn`   |
| ---- | ------ | --------- |
| 命令参数 | 命令字符串  | 命令 + 参数数组 |
| 输出处理 | 缓冲区    | Stream    |
| 获取输出 | 命令完成后  | 数据产生时     |
| 适用场景 | 小量输出   | 大量、持续输出   |

### **使用 pipe 连接子进程**

可以将一个子进程的标准输出连接到另一个子进程的标准输入，实现类似 Shell 管道 `|` 的效果。

```
const find = spawn('find', ['.', '-iname', 'node'], {
  cwd: '/usr/local'
})

const grep = spawn('grep', ['bin'])

find.stdout.pipe(grep.stdin)

grep.stdout.on('data', data => {
  console.log(data.toString())
})
```

- `stdout`：标准输出流。
- `stdin`：标准输入流。
- `pipe()`：连接两个流，实现数据传递。
- `write()`：向可写流写入数据。
- `end()`：结束可写流。