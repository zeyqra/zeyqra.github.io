---
title: 'Node.js - 13. 类型安全'
description: 'Learn Node.js'
pubDate: '2026-10-8'
---

## Node.js 类型安全

### Flow

### TypeScript
TypeScript 并不采用严格的名义类型检查（Nominal Typing），而是采用一种称为鸭子类型（Duck Typing）的模式。  
鸭子类型意味着：当你将某个类指定为变量的类型时，该变量所持有的值不一定非要是这个类的实例，也不一定非要是它的子类实例；只要该值具有与这个类相匹配的结构即可。  
这同样适用于 TypeScript 中的对象和类。如果一个对象具有与某个用户定义类型相同的属性和方法，那么它就符合该类型。  

## 工具与配置

### 配置 TypeScript 编译器
使用 tsc --init 完成初始化。
```json title="tsconfig.json"
{
  "compilerOptions": {
    "target": "ES2021",
    "module": "es2020",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```
- target 指定编译过程的目标格式。默认情况下，这里的值为 es5。
但是，这会产生不必要的额外开销。将目标版本设置为 ES2017，可以显著减少这种额外开销。

- module 告诉编译器应该使用哪种模块系统。

- strict 启用更加严格的类型检查模式。
例如，隐式使用 any 类型的语句会导致错误。此外，还会启用一些其他检查选项，其中包括严格空值检查（Strict Null Checks）。这意味着 null 和 undefined 不再默认包含在每一种类型中。

- esModuleInterop 启用 CommonJS 与 ECMAScript 模块之间的兼容性支持。

- skipLibCheck 跳过对包含类型声明的文件进行检查。

- forceConsistentCasingInFileNames 禁止在引用同一个文件时使用不同的大小写拼写方式。

### 集成到开发环境中
借助插件，不必运行应用程序，可以直接在源代码中看到错误。

### ESLint
ESLint 可以同时检查 JavaScript 和 TypeScript。
TypeScript 负责类型系统，ESLint 负责代码质量分析。

使用 npx eslint --init 初始化：
```json title=".eslintrc.json"
{
  "env": {
    "es2021": true,
    "node": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 12,
    "sourceType": "module"
  },
  "plugins": [
    "@typescript-eslint"
  ],
  "rules": {}
}
```
- env 指定源代码应遵循 ECMAScript 2021 标准，并且运行环境为 Node.js。

- extends 定义检查时需要使用哪些预定义规则集。

- parser 将 @typescript-eslint/parser 指定为解析器，并通过 parserOptions 对其进行进一步配置。

- plugins 还需要加载 @typescript-eslint 插件。

- rules 用于定义项目特有的规则。

使用以下命令运行 ESLint：
```bash
npx eslint index.ts
# 检查 src 目录下的所有 TypeScript 文件。
npx eslint src/**/*.ts
```
### ts-node

使用 ts-node 直接编译并运行 Node.js 应用程序。
```bash
npm install -D ts-node
ts-node index.ts
```
配合 nodemon 监听文件变更：
```bash
npm install -D nodemon
```
```tson
"scripts": {
  "dev": "nodemon --watch '**/*.ts' --exec 'ts-node' index.ts"
},
```
## 基本规则

### 数据类型
- boolean（布尔类型）
- number（数字类型）
- string（字符串类型）
- Array（数组类型）
```ts
let isActive: boolean = true;

let age: number = 29;
let price: number = 19.99;

let name: string = 'Sebastian';
let message: string = "Hello";
let greeting: string = `Hello, ${name}`;

const arr: number[];
const arr: Array<number>;
```
- tuple（元组类型）
元组允许你为数组中的特定位置指定类型。
```ts
let tuple: [number, boolean, string];
```
- enum（枚举类型）
enum 是一组枚举值，TypeScript 默认会在内部将它们映射为数字。
```ts
enum Status {
  open,
  done,
}

const task = {
  title: 'get up',
  status: Status.done,
};
```
- any（任意类型）
放弃类型检查
```ts
let value: any = 123;
value = 'Hello';
value = true;
```
- unknown（未知类型）
任何类型的值都可以赋给 unknown 类型的变量，但是 unknown 类型的值不能直接赋给任意其他变量。  这正是 unknown 与 any 的区别。  
unknown 要求先进行类型收窄（Type Narrowing），例如通过 typeof 判断实际类型，再使用该值。这使它比 any 更安全。  
```ts
let value: unknown = 'Hello';

let name: string;

// name = value; // Error

if (typeof value === 'string') {
  name = value; // OK
}

```
- void（无返回值类型）
通常将它用于没有显式返回值的函数。
```ts
function sayHello(): void {
  console.log('Hello');
}
```
- null、undefined（空值类型）
```ts
let a: null = null;
let b: undefined = undefined;
```
- never（永不存在的类型）
never 可以用于表示那些无法正常结束、没有可到达终点的函数。  
never 还常用于穷尽性检查（Exhaustiveness Checking），确保联合类型中的所有可能情况都已经处理。
```ts
function throwError(): never {
  throw new Error('Something went wrong');
}

function throwError(): never {
  throw new Error('Something went wrong');
}
```
- object（对象类型）
```ts
let value: object;

value = {};
value = [];
value = new Date();

// value = 'Hello'; // Error
```
- Union（联合类型）
当一个变量可能具有多种不同类型时，可以使用联合类型（Union Type）。这种类型经常与数组结合使用。
```ts
let age: number | string;

age = 42;      // OK
age = '42';    // OK
age = true;    // Error

if (age.isInteger()) {} // Error，age 可能是 number，也可能是 string，因此不能直接调用只属于某一种类型的成员。
if (typeof age === 'number') {
  Number.isInteger(age); // OK
}

const items: (number | string)[] = [];

items.push(1);        // OK
items.push('Hello'); // OK
items.push(true);    // Error
```

### 函数
在参数列表中，每个参数后面都要指定其类型。返回值的类型则写在参数列表之后，并用冒号分隔。
```ts
class User {
  name = '';

  setName(name: string): void {
    this.name = name;
  }
}

const userA = new User();
userA.setName('John');

const userB = new User();
userB.setName('Steve');

function compare(userA: User, userB: User): boolean {
  return userA.name === userB.name;
}

const cmp = (userA: User, userB: User): boolean => {
  return userA.name === userB.name;
};

console.log('compare: ', compare(userA, userB));
console.log('compare: ', cmp(userA, userB));
```
与 JavaScript 相比，TypeScript 对传入函数的参数数量限制更严格。解决的几种方式：  

```ts
// 定义默认值。
function defaultParameters(a: number, b = 4): number {
  return a + b;
}

console.log(defaultParameters(2));

// 可选参数。如果省略第二个参数，它就会像 JavaScript 中一样被赋值为 undefined。
function optionalParameters(a: number, b?: number): number {
  return b !== undefined ? a + b : a;
}

console.log(optionalParameters(2));

// 剩余参数（rest parameters）实现可变数量的参数。
function restParameters(a: number, ...more: number[]) {
  return more.reduce((prev, curr) => prev + curr, a);
}

console.log(restParameters(1, 2, 3));
```

### 模块
使用 ECMAScript 模块
```json title="tsconfig.json"
{
  "compilerOptions": {
    "target": "ES2021",
    "module": "ES2020"
  }
}
```

## 类
除了 TypeScript 内置的类型之外，你还可以通过类定义自己的类型。  
凡是允许使用 TypeScript 标准类型的地方，也都可以使用类类型。
```ts
class Movie {
  rating = 0;

  constructor(
    public id: number,
    public title: string,
    public year: number
  ) {}
}

function rate(movie: Movie, rating: number): void {
  movie.rating = rating;
}

const ironMan = new Movie(1, 'Iron Man', 2008);
rate(ironMan, 4);

console.log(ironMan);

// Output: Movie { id: 1, title: 'Iron Man', year: 2008, rating: 4 }
```
```ts
constructor(public id: number) {}

// 访问修饰符主要包括 public、private 和 protected。其中 public 是默认值。相当于：

public id: number;
constructor(id: number) {
  this.id = id;
}
```
###　方法
对于 TypeScript 中的方法，类型标注规则与普通函数相同。  
```ts
class Movie {
  rating = 0;

  constructor(
    public id: number,
    public title: string,
    public year: number
  ) {}

  // 方法默认也是public
  rate(rating: number): void {
    this.rating = rating;
  }
}

const ironMan = new Movie(1, 'Iron Man', 2008);

ironMan.rate(4);

console.log(ironMan);

// Output: Movie { id: 1, title: 'Iron Man', year: 2008, rating: 4 }
```
###　访问修饰符
TypeScript 提供了访问修饰符，可以限制属性和方法的可见范围。总共有三种不同的修饰符：
- public（公开）
  
  这是限制最少的访问修饰符。标记为 public 的属性或方法在对象中始终可见，也可以从对象外部访问。如果没有指定访问修饰符，则默认采用 public。
- protected（受保护）
  
  标记为 protected 的属性和方法可以在当前类以及派生类（子类）中使用。
- private（私有）
  
  private 是限制最严格的访问修饰符。你只能在当前类的内部使用这些属性和方法。

###　继承
在指定类型时，继承也会发挥作用。例如，如果一个函数允许接收 Movie 类型的参数，那么也可以传入由 Movie 派生的 HorrorMovie 类型。

##　接口（Interfaces）
如果你只需要定义一个类的结构，而不需要其中的逻辑，也不需要创建该结构的实例，那么可以使用接口（interface）  
TypeScript 接口是一种不包含方法具体实现、也不能被实例化的结构定义。不过，与类一样，接口也代表独立的类型，可以用于变量声明和函数签名。  
在所有允许使用普通类型的地方，都可以使用接口。  
```ts
class Movie {
  constructor(
    public id: number,
    public title: string,
    public year: number
  ) {}
}

interface WithTitle {
  title: string;
}

function show(movie: WithTitle) {
  console.log('Now showing: ', movie.title);
}

const infinityWar = new Movie(3, 'Avengers: Infinity War', 2018);

show(infinityWar);

// Output: Now showing: Avengers: Infinity War
```
```ts
interface Movie {
  id: number;
  title: string;
  year: number;
  rating: number;
  rate(rating: number): void;
}
// 定义 ActionMovie 类时，使用 implements 关键字指定该类实现了这个接口。
// 如果没有实现接口要求的所有属性和方法，TypeScript 就会抛出错误。
class ActionMovie implements Movie {
  public rating = 0;

  constructor(
    public id: number,
    public title: string,
    public year: number
  ) {}

  rate(rating: number) {
    this.rating = rating;
  }
}

function show(movie: Movie) {
  console.log('Now showing: ', movie.title);
}

const infinityWar = new ActionMovie(3, 'Avengers: Infinity War', 2018);

show(infinityWar);

// Output: Now showing: Avengers: Infinity War
```
##　类型别名（Type Aliases）
除了接口之外，TypeScript 还允许使用 type 关键字定义类型别名。  
类型别名的使用方式与接口类似，但结构上更加简单。  
接口支持声明合并，而类型别名不支持。两者都可以描述对象结构，也都可以用于类的 implements 和接口的 extends。
```ts
type Movie = {
  id: number;
  title: string;
};

class ActionMovie implements Movie {
  constructor(
    public id: number,
    public title: string
  ) {}
}

interface ActionMovie extends Movie {
  rating: number;
}
```
##　泛型（Generics）
泛型允许你在定义函数和类时使用一个占位类型，并在之后为它指定具体类型。  
泛型经常用于集合（Collections），也就是存放相同类型对象的集合。在这种情况下，集合的基本结构及其方法最初不依赖于某一种具体类型。但是，当你在应用程序中使用这个集合时，它必须持有具体类型的数据。  
T 只是一个类型参数名称，并不是 TypeScript 的特殊关键字。也可以使用其他名称。
```ts
class Movie {
  constructor(
    public id: number,
    public title: string,
    public year: number
  ) {}
}

class Collection<T> {
  private items: T[] = [];

  public add(item: T): void {
    this.items.push(item);
  }

  public getAll(): T[] {
    return this.items;
  }
}

const myMovies = new Collection<Movie>();

myMovies.add(new Movie(1, 'Iron Man', 2008));

console.log(myMovies.getAll());

// Output: [ Movie { id: 1, title: 'Iron Man', year: 2008 } ]
```

##　在 Node.js 应用中使用 TypeScript

安装 Node.js 的类型定义。
```bash
npm install -D @types/node
```
###　类型定义
DefinitelyTyped 项目（http://definitelytyped.org/）是这些类型定义的来源。通常，类型定义都位于 @types 命名空间下。  
确保类型定义的版本与你使用的库的版本相匹配。否则，库的 API 可能已经发生变化，TypeScript 就可能在不正确的位置发出警告。

###　创建自定义类型定义
假设你的库文件名为 module.js
```ts
module.exports = {
  add(a, b) {
    return a + b;
  },
};
```
通过 module.d.ts 定义相应的类型定义，
```ts
declare function add(a: number, b: number): number;

export { add };
```
有了这两个文件，就可以在应用程序中引入该模块，并获得编译器提供的类型支持。
```ts
import { add } from './module';

console.log(add(1, 2)); // Output: 3
```
###　Express 应用示例
```bash
npm init -y
npm install express
npm install -D @types/express ts-node
```
```ts
import express, { Request, Response } from 'express';

const app = express();

app.get('/', (req: Request, res: Response): void => {
  res.send('Hello Client');
});

app.listen(8080, (): void =>
  console.log('Server is listening to http://localhost:8080'),
);
```
```bash
npx ts-node index.ts
```