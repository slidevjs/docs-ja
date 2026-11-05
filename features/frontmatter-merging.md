---
depends:
  - guide/syntax#importing-slides
  - features/importing-slides
tags: [構文]
description: |
  複数の Markdown ファイルからフロントマターを結合します。
---

# フロントマターの統合

エントリーポイントと外部の Markdown ページの両方からフロントマターを提供できます。重複するキーがある場合、**エントリーポイントのものが優先されます**。例えば:

::: code-group

```md [./slides.md]
---
src: ./cover.md
background: https://sli.dev/bar.png // [!code highlight]
class: text-center
---
```

```md [./cover.md]
---
layout: cover
background: https://sli.dev/foo.png // [!code highlight]
---

# Cover

カバーページ
```

:::

それらは最終的に次のページと同等になります:

```md
---
layout: cover
background: https://sli.dev/bar.png // [!code highlight]
class: text-center
---

# Cover

カバーページ
```

## 複数スライドをインポートする

外部のマークダウンファイルが複数のスライドを含む場合、`src` 以降のフロントマターは最初のページだけでなく、すべてのページに適用されます。これは [特定のページをインポートする](/features/importing-slides#importing-specific-slides) ときも同様です。


例えば次の例では、`class: text-center` が `./chapter.md` でインポートされたすべてのスライドに適用されます:

```md [./slides.md]
---
src: ./chapter.md
class: text-center
---
```

最初のスライドのみに適用されるようにしたい場合には、インポートするファイル自身にフロントマターを書いてください。例えば次の例では、`clicks: 4` を `./chapter.md` に入れたことで、最初のスライドのみクリックが 4 回必要になります:

```md [./chapter.md]
---
clicks: 4
---

# チャプター 始まり

---

# 次のスライド
```

`clicks: 4` を `src` の下に記載すると、インポートされたすべてのスライドのクリック数が変更されます。インポートされたスライドに `clicks` が指定されている場合には、上書きされます。
