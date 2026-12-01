# mokume

Creative coding for Swift + Metal.

[mokume](https://github.com/mokume-metal/mokume) は、Processing や p5.js の書き方で絵と動きをつくる、Swift と Metal のためのクリエイティブコーディング環境です。コードを保存すると、実行中の絵がその場で変わります。

[公式サイト](https://mokume.org) · [API リファレンス](https://mokume.org/documentation/mokume/) · [最新リリース](https://github.com/mokume-metal/mokume/releases/latest)

## はじめる

Apple Silicon の Mac と macOS 26 以降が必要です。

```bash
brew install mokume-metal/tap/mokume
mokume new my-sketch
cd my-sketch
mokume watch
```

## リポジトリ

### 道具

| リポジトリ | 内容 |
| --- | --- |
| [mokume](https://github.com/mokume-metal/mokume) | 本体。ライブラリと `mokume` コマンド |
| [homebrew-tap](https://github.com/mokume-metal/homebrew-tap) | `brew install mokume-metal/tap/mokume` で入れるための tap |
| [mokume-syphon](https://github.com/mokume-metal/mokume-syphon) | Syphon で他のアプリと絵を送り合う。最初の外部パッケージ |
| [mokumesh](https://github.com/mokume-metal/mokumesh) | mokume の作品をプロジェクタで平面や立体物へ映すマッピングのソフト (作りはじめ) |

### 作例と作品

| リポジトリ | 内容 |
| --- | --- |
| [showcase](https://github.com/mokume-metal/showcase) | API ごとの作例集。`mokume run <作例>` で動く |
| [works](https://github.com/mokume-metal/works) | mokume で作った作品 |

### 測る・比べる

| リポジトリ | 内容 |
| --- | --- |
| [probes](https://github.com/mokume-metal/probes) | mokume を外から測る物差し。約束の破れを見つけて mokume へ戻す |
| [mokume-vs-processing](https://github.com/mokume-metal/mokume-vs-processing) | Processing とほぼ同じスケッチを並べ、速さと書き味を比べる事例集 |

## 関わる

不具合の報告や欲しい機能は [mokume の Issue](https://github.com/mokume-metal/mokume/issues) へ。作品や物差しで踏んだことも、mokume 側の Issue にして戻しています。

ライセンスは [MIT](https://github.com/mokume-metal/mokume/blob/main/LICENSE) です。
