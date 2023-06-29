# 步骤二十八

## 优化构建结果文件-合理配置打包文件hash

> 项目维护的时候,一般只会修改一部分代码,可以合理配置文件缓存,来提升前端加载页面速度和减少服务器压力,而hash就是浏览器缓存策略很重要的一部分。webpack打包的hash分三种：

> - hash：跟整个项目的构建相关,只要项目里有文件更改,整个项目构建的hash值都会更改,并且全部文件都共用相同的hash值
> - chunkhash：不同的入口文件进行依赖文件解析、构建对应的chunk,生成对应的哈希值,文件本身修改或者依赖文件修改,chunkhash值会变化
> - contenthash：每个文件自己单独的 hash 值,文件的改动只会影响自身的 hash 值

> **hash是在输出文件时配置的,格式是 `filename: "[name].[chunkhash:8][ext]",[xx]` 格式是webpack提供的占位符, :8是生成hash的长度。**

<html>
<body>
<!--StartFragment-->

占位符 | 解释
-- | --
ext | 文件后缀名
name | 文件名
path | 文件相对路径
folder | 文件所在文件夹
hash | 每次构建生成的唯一 hash 值
chunkhash | 根据 chunk 生成 hash 值
contenthash | 根据文件内容生成hash 值

<!--EndFragment-->
</body>
</html>

> 因为js我们在生产环境里会把一些公共库和程序入口文件区分开,单独打包构建,采用chunkhash的方式生成哈希值,
> 那么只要我们不改动公共库的代码,就可以保证其哈希值不会受影响,可以继续使用浏览器缓存,所以js适合使用chunkhash。

> css和图片资源媒体资源一般都是单独存在的,可以采用contenthash,只有文件本身变化后会生成新hash值。

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/3b1825fb-0b27-436a-bda7-ee7558f0daf9)

1. 修改webpack.base.js,把js输出的文件名称格式加上chunkhash,把css和图片媒体资源输出格式加上contenthash

```js
// webpack.base.js
// ...
module.exports = {
  // 打包文件出口
  output: {
    filename: 'static/js/[name].[chunkhash:8].js', // // 加上[chunkhash:8]
    // ...
  },
  module: {
    rules: [
      {
        test:/.(png|jpg|jpeg|gif|svg)$/, // 匹配图片文件
        // ...
        generator:{ 
          filename:'static/images/[name].[contenthash:8][ext]' // 加上[contenthash:8]
        },
      },
      {
        test:/.(woff2?|eot|ttf|otf)$/, // 匹配字体文件
        // ...
        generator:{ 
          filename:'static/fonts/[name].[contenthash:8][ext]', // 加上[contenthash:8]
        },
      },
      {
        test:/.(mp4|webm|ogg|mp3|wav|flac|aac)$/, // 匹配媒体文件
        // ...
        generator:{ 
          filename:'static/media/[name].[contenthash:8][ext]', // 加上[contenthash:8]
        },
      },
    ]
  },
  // ...
}
```

2. 再修改webpack.prod.js,修改抽离css文件名称格式

```js
// webpack.prod.js
// ...
const MiniCssExtractPlugin = require('mini-css-extract-plugin')
module.exports = merge(baseConfig, {
  mode: 'production',
  plugins: [
    // 抽离css插件
    new MiniCssExtractPlugin({
      filename: 'static/css/[name].[contenthash:8].css' // 加上[contenthash:8]
    }),
    // ...
  ],
  // ...
})
```

> 再次打包就可以看到文件后面的hash了

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/f14e21e0-855f-4e63-9fe9-c941080328f6)

