# 步骤二十四

## 优化构建结果文件-webpack包分析工具

> [webpack-bundle-analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)是分析webpack打包后文件的插件,使用交互式可缩放树形图可视化 webpack 输出文件的大小。通过该插件可以对打包后的文件进行观察和分析,可以方便我们对不完美的地方针对性的优化,

1. 安装依赖

```
npm install webpack-bundle-analyzer -D
```

2. 修改webpack.analy.js

```js
// webpack.analy.js
const prodConfig = require('./webpack.prod.js')
const SpeedMeasurePlugin = require('speed-measure-webpack-plugin');
const smp = new SpeedMeasurePlugin();
const { merge } = require('webpack-merge')
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer') // 引入分析打包结果插件
module.exports = smp.wrap(merge(prodConfig, {
  plugins: [
    new BundleAnalyzerPlugin() // 配置分析打包结果插件
  ]
}))
```

> 配置好后,执行npm run build:analy命令,打包完成后浏览器会自动打开窗口,可以看到打包文件的分析结果页面,可以看到各个文件所占的资源大小。

![image](https://github.com/bigTig/react-webpack-ts/assets/80088198/fb708264-1e5e-4abb-b3c8-f0b6504595cc)

