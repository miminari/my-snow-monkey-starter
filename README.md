# My Snow Monkey Starter Kit

Snow Monkeyのカスタマイズをするプラグイン生成のスターターキットです。

※ Snow Monkey 本体、Snow Monkey Dietは含まれていません。

[glightbox](https://biati-digital.github.io/glightbox/) をgallery blockのlightboxとして利用しています。

## Install

Node.js（24 以上。`.node-version` を参照）と npm
https://docs.npmjs.com/downloading-and-installing-node-js-and-npm

Docker
https://www.docker.com/get-started

wp-env
https://www.npmjs.com/package/@wordpress/env

composer
https://getcomposer.org/doc/00-intro.md

1. Snow Monkey を`./wp-content/themes/snow-monkey` に、Snow Monkey Dietを`./wp-content/plugins/snow-monkey-diet` に置いてください。
2. `wp-env start` でテーマがSnow MonkeyでSnow Monkey Block, Snow Monkey Editor, Snow Monkey Formが有効化されたローカル環境が`http://localhost:5432` で立ち上がります

### CSS, JSのbuildを利用する

`npm install`

### phpcsを利用する

`composer install`

### wp-envでローカル環境を構築する

`wp-env start`

または

`npm start`

で`http://localhost:5432`にSnow Monkeyをテーマとして有効化し Snow Monkey Diet, Snow Monkey Blocks, Snow Monkey Editor, Snow Monkey Formsがインストールされた環境が立ち上がります。

※ 2020/09/20現在、themeはインストールされていてもアクティベートされません。

[wp-envについてはこちら](https://github.com/WordPress/gutenberg/tree/master/packages/env#readme)

## Use

### 1. Custom Color Setup

カスタムカラーを`color-config.json`に指定し、以下のコマンドを実行。

`npm run init:colors`

### 2. Icons（任意）

SVG アイコンを [nubui](https://github.com/photosynthesic/nubui) で CSS マスクのクラスに変換できます。

1. `src/svg/icons/` に SVG ファイルを置く（ファイル名がクラス名になります。例：`star.svg` → `.mask-icon-star`）
2. 次のコマンドを実行すると、`src/scss/_icon-masks.css` とプレビューページ（`docs/icon-preview.html`）が生成されます

`npm run icon`

（プレビューが不要なときは `npm run icon:masks`）

3. 初回だけ、`src/scss/style.scss` に次の1行を追加して読み込みます

```scss
@import "icon-masks";
```

4. HTML では次のように使います。色は `color`（`currentColor`）、大きさは幅と高さで指定します

```html
<span class="mask-icon-star" style="display:inline-block;width:1.5em;height:1.5em;"></span>
```

### 3. Build

`npm run build`

### 4. watch

`npm run watch`

### 5. release

`npm run release`

### 6. dist

`npm run dist`

./dist/ 以下にZIP
