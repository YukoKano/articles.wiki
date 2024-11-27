emotionを入れる場合、そのままだと下記を入れる必要があった

```
/** @jsxImportSource @emotion/react */
```

https://zenn.dev/kiriyama/articles/630b2547a6ac79

`next.config.js(ts)`内に下記を記載すると不要になる

```
module.exports = {
  compiler: {
    emotion: true,
  },
};
```

>Next.jsで next.config.js に compiler.emotion 設定を追加する方法は、Next.js 12.0.0 以降で利用可能です。このバージョンから、Rust製のNext.jsコンパイラ（SWC）でEmotionがネイティブにサポートされるようになりました。


