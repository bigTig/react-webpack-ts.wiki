# 步骤四

## webpack打包环境配置

1. 修改webpack.prod.js代码

```js

// webpack.prod.js
const { merge } = require('webpack-merge')
const baseConfig = require('./webpack.base.js')
module.exports = merge(baseConfig, {
  mode: 'production', // 生产模式,会开启tree-shaking和压缩代码,以及其他优化
})
```

2. package.json添加build打包命令脚本

> 在package.json的scripts中添加build打包命令

```json

"scripts": {
    "dev": "webpack-dev-server -c build/webpack.dev.js",
    "build": "webpack -c build/webpack.prod.js"
},

```

> 执行npm run build,最终打包在dist文件中, 打包结果:

```
dist                    
├── static
|   ├── js
|     ├── main.js
├── index.html
```

3. 浏览器查看打包结果

> 打包后的dist文件可以在本地借助node服务器serve打开,全局安装serve

```
npm i serve -g
```

> 然后在项目根目录命令行执行serve -s dist,就可以启动打包后的项目了。

> 到现在一个基础的支持react和ts的webpack5就配置好了,但只有这些功能是远远不够的,还需要继续添加其他配置。




