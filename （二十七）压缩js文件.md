# 步骤二十七

## 优化构建结果文件-压缩js文件

> 设置mode为production时,webpack会使用内置插件[terser-webpack-plugin](https://www.npmjs.com/package/terser-webpack-plugin)压缩js文件,该插件默认支持多线程压缩,
> 但是上面配置optimization.minimizer压缩css后,js压缩就失效了,需要手动再添加一下, webpack内部安装了该插件, 由于pnpm解决了幽灵依赖问题,如果用的pnpm的话,需要手动再安装一下依赖。

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/f0d3dccb-6d0f-4c68-bbe6-456064b7a36d)


1. 安装依赖

```
npm i terser-webpack-plugin -D
```

2. 修改webpack.prod.js文件

```js
// ...
const TerserPlugin = require('terser-webpack-plugin')
module.exports = {
  // ...
  optimization: {
    minimizer: [
      // ...
      new TerserPlugin({ // 压缩js
        parallel: true, // 开启多线程压缩
        terserOptions: {
          compress: {
            pure_funcs: ["console.log"] // 删除console.log
          }
        }
      }),
    ],
  },
}
```

> 配置完成后再打包,css和js就都可以被压缩了。

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/da12f0f2-8a0d-400a-8d08-70cf03c80a94)
