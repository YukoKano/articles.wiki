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


---

cssで型エラーが出る

<img width="1137" alt="image" src="https://github.com/user-attachments/assets/f7338368-2918-483a-a2c1-e8887c998da4">


これで治る

<img width="761" alt="image" src="https://github.com/user-attachments/assets/4408c090-2bff-443d-8d4c-6fc0f4c97572">


```
// emotion.d.ts
import '@emotion/react';

declare module 'react' {
  interface Attributes {
    css?: import('@emotion/react').SerializedStyles;
  }
}
```