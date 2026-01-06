---
theme: default
colorSchema: light
background: white
title: プレゼンテーションタイトル
info: |
  プレゼンテーションの説明をここに記載
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# プレゼンテーションタイトル

サブタイトルや概要をここに

<div class="pt-12">
  <span class="px-2 py-1">
    発表者名 / イベント名
  </span>
</div>

<div class="abs-br m-6 flex gap-2 text-sm text-gray-500">
  <span>2024.01.01</span>
</div>

---
layout: intro
---

# 自己紹介

<div class="leading-8 opacity-80 mt-8">

- 名前: Your Name
- 所属: Your Company / Team
- 役割: Your Role
- GitHub: [@your-handle](https://github.com/your-handle)
- X: [@your-handle](https://x.com/your-handle)

</div>

---

# アジェンダ

<div class="mt-8">

1. **はじめに** - 背景と目的
2. **本題** - メインコンテンツ
3. **デモ** - 実際の動作確認
4. **まとめ** - 振り返りと今後

</div>

---
layout: section
---

# セクション 1
## はじめに

---

# 背景・課題

<div class="mt-8">

課題や背景を説明するスライドです。

- ポイント 1
- ポイント 2
- ポイント 3

</div>

<div class="mt-8 p-4 bg-gray-100 rounded">

> 重要なポイントや引用を強調表示できます

</div>

---
layout: section
---

# セクション 2
## 本題

---
layout: two-cols
layoutClass: gap-8
---

# 2カラムレイアウト

左側にテキストを配置できます。

- 項目 1
- 項目 2
- 項目 3

比較や説明に便利です。

::right::

<div class="mt-12">

```ts
// 右側にコードを配置
const example = {
  name: 'slidev',
  version: '1.0.0'
}
```

</div>

---

# コードブロック

コードを強調表示できます。行のハイライトも可能です。

```ts {2-3|5|all}
// TypeScriptの例
interface User {
  id: number
  name: string
  email: string
}

const user: User = {
  id: 1,
  name: 'John',
  email: 'john@example.com'
}
```

---

# 図やダイアグラム

Mermaidを使って図を作成できます。

```mermaid {scale: 0.8}
graph LR
    A[開始] --> B{条件分岐}
    B -->|Yes| C[処理A]
    B -->|No| D[処理B]
    C --> E[終了]
    D --> E
```

---
layout: section
---

# セクション 3
## まとめ

---

# まとめ

<div class="mt-8">

### 本日のポイント

1. **ポイント 1** - 説明
2. **ポイント 2** - 説明
3. **ポイント 3** - 説明

</div>

<div class="mt-8">

### 今後の展望

- 次のステップ
- 将来的な目標

</div>

---
layout: center
class: text-center
---

# ご清聴ありがとうございました

<div class="mt-8 text-gray-500">

質問があればお気軽にどうぞ

</div>

<div class="mt-12 flex justify-center gap-4 text-sm">
  <span>GitHub: @your-handle</span>
  <span>X: @your-handle</span>
</div>
