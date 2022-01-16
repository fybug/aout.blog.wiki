<del>这里可以让你快速开始本插件的使用</del><br/>本插件使用方式有点复杂，分成 **手脚架插件** 和 **页面数据获取模块** 两部分

- **手脚架插件**
该部分注册在 webpack 的生命周期中，负责扫描 markdown 文件并生成数据文件。

- **页面数据获取模块**
该部分在页面中使用，负责获取编译后生成的数据文件，并通过接口使用这些数据。

## 导入

该插件作用于 [PDWebpack](https://gitee.com/PatternDirClean/PDWebpack) 以及基于其制作的所有手脚架中。

- 运行 `npm install -D globby marked` 追加安装 npm 依赖。

- 编译包中的结构：
**/aout.blogs**: 手脚架插件部分，使用时复制该目录到 PDWebpack 工作文件夹中
**/libJs**: 页面数据获取模块部分，使用时复制其子目录 **aout.blog** 到页面的 js 文件夹中

> 带 _bin 后缀为带了依赖包的，没有 _bin 后缀则需要自己导入依赖

- 在 PDWebpack 工作文件夹中的 `load/requireLib.js` 中导入 aout.blog 的插件部分为 `global.aout_blog`
同时导入依赖工具 `global.glob` 和 `global.marked`

```
global.aout_blog = require("[aout.blogs文件夹的路径]");
global.glob = require("globby");
global.marked = require("marked");
```


- 在 PDWebpack 工作文件夹中的 `cofig/webpack/plugins.js` 中追加插件 `new aout_blog({itemnum: [博客列表单页的内容条数] })`

- 在需要使用博客数据的页面中导入 aout.blog 的页面数据获取模块。

## 数据输入

根据 PDWebpack 的目录结构，扫描每个页面模块里面的 `/static/blogs/` 目录中的 `.md` 文件。

并解析头部数据和标签，随后使用 **marked** 解析内部内容为 `html` 格式

## 数据输出

解析后的文件不是作为 `html` 文件，而是在 `build 输出文件夹` 中的 `static/blogs/` 文件夹内以 `伪 json 的 js 文件` 输出。

输出带有 **索引文件**、**标签索引文件**、**标签数据文件**、**数据文件**

数据文件都带有序号，标签的数据文件包含标签名称

