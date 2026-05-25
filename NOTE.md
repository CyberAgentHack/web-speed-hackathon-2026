#　Day1
## 1. バンドルでかすぎ問題
### パッケージのパージ
Webpack Bundle Analyzerでバンドルを分析。
- ffmpeg (41MB)
- imagemagick (18MB)
- mlc-ai (6MB)
- negaposi (わすれた)

とりあえずこれらはサーバーの機能にするか、他のライブラリで代替
特に、翻訳はgoogle翻訳を使うことにした。

### バンドル設定の変更
これでもまだサイズはあるので、バンドルの分割を試みる
分割するとエラーが出るので、分割はしないで、それ以外をやる
- ブラウザはGoogleChromeの最新バージョンだけ
- 他でfalseになっている設定

## 3. 2^18回のページ下部判定事案
爆笑
修正

## 4. デプロイと手元が合わない
デプロイと手元とでmain.jsのサイズは違うし、アセットのサイズも違う

## 5. 画像でかすぎ問題
512pxくらいにして保存。

## 6. バンドル設定 その2
loadash, jqueryを削除
また、react-domも分離して、main.jsを15.42KBに

## 7. スケルトン
ロード時に、ロード後の要素からロード対象だけを引っこ抜いた形でスケルトンを用意
FCP下がった...

## 8. SPA, linkのエラー
users/とかpostsとかの一段階深いところだろリンクが壊れたので修正、ついでにSPAで遷移するように

## 9. momentの廃止
momentが遅いらしいので廃止

# Day2
フローの改善

# 解説
- sourcemapを使うと、バンドルと元のコードで対応が取れるようになるらしい
- assets/bytes のせいでMagicを使っていた。Uint8Arrayでやっているから。
- 今はtailwindcssは@tailwindcss/postcss を使うので、htmlで直接入れる必要はない
- 初手をVite移行はアリ
- 不要な奴
  - regenerator-runtime
  - core-js
  - loadash
  - moment
- 現代においてAjaxはfetchで十分
- Temporalという新しい日付ライブラリがあるらしい
- Font Awesomeは引っ張っていく
- webm+videoタグで動画を表示すると良い
- https://regex101.com/
- DBにインデックスがない！
- 連続的な思いリクエストにはWebSocketを使うと良い
- window.getComputedStyleは重い。DMで使われているが、これは抑えるべき
- Crokは再レンダリングが行われていた
  - コンポーネントの再レンダリングがめっちゃ走る
- highlight.jsで必要な言語だけを動的にimportすると良い
- CSS custom highlight APIを使うと、サジェストが軽い
- Scheduler APIをいじるとCrokの優先度をいじれる
- fonttoolsを使うと、フォントのサブセットを作れる


- がんばってexpressをHonoにする人がいた
- eslint ReDoS があるらしい。これでReDoS検知ができそう