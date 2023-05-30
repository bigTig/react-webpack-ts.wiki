# 步骤十七

## 优化构建速度-开启多线程loader

> `webpack`的`loader`默认在单线程执行,现代电脑一般都有多核`cpu`,可以借助多核`cpu`开启多线程`loader`解析,可以极大地提升`loader`解析的速度,[thread-loader](https://webpack.docschina.org/loaders/thread-loader/#root)就是用来开启多进程解析`loader`的,

1. 安装依赖

```
npm i thread-loader -D
```

2. 使用时,需将此 `loader` 放置在其他 `loader` 之前。放置在此 `loader` 之后的 `loader` 会在一个独立的 `worker` 池中运行。

```js
// webpack.base.js
module.exports = {
  // ...
  module: {
    rules: [
      {
        test: /.(ts|tsx)$/,
        use: ['thread-loader', 'babel-loader']
      }
    ]
  }
}
```

> 由于`thread-loader`不支持抽离css插件`MiniCssExtractPlugin.loader`(下面会讲),所以这里只配置了多进程解析js,开启多线程也是需要启动时间,大约600ms左右,所以适合规模比较大的项目。

