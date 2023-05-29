# 步骤二

## webpack公共配置

### 修改webpack.base.js

1. 配置入口文件

```js
// webpack.base.js
const path = require('path')

module.exports = {
  entry: path.join(__dirname, '../src/index.tsx'), // 入口文件
}
```

2. 配置出口文件

```js
// webpack.base.js
const path = require('path')

module.exports = {
  // ...
  // 打包文件出口
  output: {
    filename: 'static/js/[name].js', // 每个输出js的名称
    path: path.join(__dirname, '../dist'), // 打包结果输出路径
    clean: true, // webpack4需要配置clean-webpack-plugin来删除dist文件,webpack5内置了
    publicPath: '/' // 打包后文件的公共前缀路径
  },
}
```

3. 配置loader解析ts和jsx
> 由于webpack默认只能识别js文件,不能识别jsx语法,需要配置loader的预设预设 [@babel/preset-typescript](https://www.babeljs.cn/docs/babel-preset-typescript) 来先ts语法转换为 js 语法,再借助预设 [@babel/preset-react](https://www.babeljs.cn/docs/babel-preset-react) 来识别jsx语法。

3.1. 安装babel核心模块和babel预设

```shell
npm i babel-loader @babel/core @babel/preset-react @babel/preset-typescript -D
```

3.2. 在webpack.base.js添加module.rules配置

```js
// webpack.base.js
module.exports = {
  // ...
  module: {
    rules: [
      {
        test: /.(ts|tsx)$/, // 匹配.ts, tsx文件
        use: {
          loader: 'babel-loader',
          options: {
            // 预设执行顺序由右往左,所以先处理ts,再处理jsx
            presets: [
              '@babel/preset-react',
              '@babel/preset-typescript'
            ]
          }
        }
      }
    ]
  }
}
```

4. 配置extensions

> extensions是webpack的resolve解析配置下的选项，在引入模块时不带文件后缀时，会来该配置数组里面依次添加后缀查找文件，因为ts不支持引入以 .ts, .tsx为后缀的文件，所以要在extensions中配置，而第三方库里面很多引入js文件没有带后缀，所以也要配置下js

4.1. 修改webpack.base.js
> **注意把高频出现的文件后缀放在前面**

```js
// webpack.base.js
module.exports = {
  // ...
  resolve: {
    extensions: ['.js', '.tsx', '.ts'],
  }
}
```
> 注意⚠️：这里只配置js, tsx和ts，其他文件引入都要求带后缀，可以提升构建速度。

5. 添加html-webpack-plugin插件

> webpack需要把最终构建好的静态资源都引入到一个html文件中,这样才能在浏览器中运行,[html-webpack-plugin](https://www.npmjs.com/package/html-webpack-plugin)就是来做这件事情的, 安装依赖：

```shell
npm i html-webpack-plugin -D
```

> 因为该插件在开发和构建打包模式都会用到,所以还是放在公共配置webpack.base.js里面

```js
// webpack.base.js
const path = require('path')
const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
  // ...
  plugins: [
    new HtmlWebpackPlugin({
      template: path.resolve(__dirname, '../public/index.html'), // 模板取定义root节点的模板
      inject: true, // 自动注入静态资源
    })
  ]
}
```

> 到这里一个最基础的react基本公共配置就已经配置好了,需要在此基础上分别配置开发环境和打包环境了。








