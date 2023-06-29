# 步骤二十六

## 优化构建结果文件-压缩css文件

> 上面配置了打包时把css抽离为单独css文件的配置,打开打包后的文件查看,可以看到默认css是没有压缩的,需要手动配置一下压缩css的插件。

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/57784b87-ba32-405f-9d7c-dca83d8b2267)


> 可以借助[css-minimizer-webpack-plugin](https://www.npmjs.com/package/css-minimizer-webpack-plugin)来压缩css,

1. 安装依赖

```
npm i css-minimizer-webpack-plugin -D
```

2. 修改webpack.prod.js文件， 需要在优化项[optimization](https://webpack.js.org/configuration/optimization/)下的[minimizer](https://webpack.js.org/configuration/optimization/#optimizationminimizer)属性中配置

```js
// webpack.prod.js
// ...
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin')
module.exports = {
  // ...
  optimization: {
    minimizer: [
      new CssMinimizerPlugin(), // 压缩css
    ],
  },
}
```

> 再次执行打包就可以看到css已经被压缩了。

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/59a523fe-d058-424c-9966-ea9e5a8d70a7)

