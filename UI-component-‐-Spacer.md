# UI component - Spacer

## Overview

Spacer は、余白（margin / padding / gap）やレイアウトに関するスタイルを簡潔に扱うためのユーティリティコンポーネントです。
Tailwind CSS のクラスを間接的に生成することで、複雑なレイアウト調整をより宣言的・構造的に記述できるようにします。

特に以下のような場面で役に立ちます：

- margin や padding を オブジェクト形式で柔軟に指定したい

- gap を **semantic なサイズ名（`small` / `medium` / `large`）** で扱いたい

- `width, height, background, border` などを props ベースで記述したい

- コンポーネントの UI の統一性を高めたい

## Why Spacer?

Spacer を使うことで、通常 Tailwind で必要となる多数のクラス指定（例：`mt-4 pb-2 px-3 gap-4 flex` など）が、より読みやすい構造化された記述になります。

**Tailwind の生クラス使用例**
```ts
<div className="flex flex-col mt-4 px-3 py-2 gap-4 bg-gray-100 rounded">
  <Child1 />
  <Child2 />
</div>
```

**Spacer を使った例**
```ts
<Spacer
  display="flex flex-col"
  margin={{ top: "medium" }}
  padding={{ top: "xsmall", bottom: "xsmall", left: "small", right: "small" }}
  gap="medium"
  backGround="gray-100"
  rounded
>
  <Child1 />
  <Child2 />
</Spacer>
```

視認性・可読性が向上し、スタイルの責務をまとめて扱えるようになります。

## Features
### 1. Margin

margin は以下のどちらかで指定できます：

**単一サイズ指定**
```ts
<Spacer margin="medium">Content</Spacer>
```

**各方向を個別指定**
```ts
<Spacer margin={{ top: "small", bottom: "large" }}>
  Content
</Spacer>
```

### 2. Padding

padding も margin と同様に指定できます。

**単一サイズ**
```ts
<Spacer padding="medium">Content</Spacer>
```

**方向別**
```ts
<Spacer padding={{ left: "small", right: "small" }}>
  Content
</Spacer>
```

### 3. Gap（子要素間のスペース）

gap は **display が flex か grid のときのみ有効です。**
```ts
<Spacer display="flex flex-col" gap="small">
  <ItemA />
  <ItemB />
</Spacer>
```

`gap="small"` → `gap-4` のように Tailwind クラスが内部で生成されます。

### 4. Border

border は boolean もしくは詳細オブジェクトで指定可能です。

**単純に border を付ける**
```ts
<Spacer border>
  Content
</Spacer>
```

**色・太さを指定する**
```ts
<Spacer border={{ width: "2", color: "gray-300" }}>
  Content
</Spacer>
```

### 5. Width / Height / Background / Rounded

Tailwind のプロパティを props として指定できます。
```ts
<Spacer
  width="full"
  height="40"
  backGround="blue-50"
  rounded="lg"
>
  Box
</Spacer>
```

## Usage Examples
### Example 1: 基本的な余白調整
```ts
<Spacer padding="medium" margin={{ top: "small", bottom: "small" }}>
  コンテンツ
</Spacer>
```

### Example 2: 縦並びのレイアウト + gap
```ts
<Spacer display="flex flex-col" gap="medium">
  <ButtonA />
  <ButtonB />
</Spacer>
```

### Example 3: カード風デザイン
```ts
<Spacer
  padding="large"
  margin="medium"
  backGround="white"
  rounded="lg"
  border={{ color: "gray-200" }}
>
  <h2 className="text-lg font-bold">タイトル</h2>
  <p>説明文など。</p>
</Spacer>
```

### Example 4: コンテナ中央寄せ
```ts
<Spacer
  minH="screen"
  display="flex items-center justify-center"
  backGround="gray-50"
>
  <Spacer padding="large" rounded border>
    中央配置されたコンテンツ
  </Spacer>
</Spacer>
```

## How It Works

`Spacer` は内部で以下を行っています：

1. props の内容を Tailwind class にマッピング

2. `margin`・`padding` はオブジェクト形式にも対応

3. `gap` は semantic なサイズ名 → 数値変換（`GAP_MAP`）

4. `clsx` を使って `className` を構築

5. `<div className={classes}>` でラップして返却

これにより、**複雑な Tailwind クラスを自動生成し、開発者は semantic な props に集中できるようになります。**

## When To Use

Spacer は特に以下のような場面に適しています：

- レイアウトの余白を統一したい

- コンポーネント間の gap を意味的な名前で揃えたい

- Tailwind の複雑なクラスの羅列を避けたい

- 親コンテナの UI スタイルを簡単に表現したい

UI ルールの統一や保守性の向上に大きく寄与します。

## Summary

`Spacer` は、Tailwind CSS の便利さを保ちながら、
より構造化された、読みやすいレイアウト記述を可能にするユーティリティコンポーネントです。

- margin / padding / gap を semantic に指定

- border, rounded などの装飾も props ベース

- Tailwind クラスの自動生成で記述量を削減

- UI の統一性を保ちやすい

## Remarks

- `className`プロパティを残してあるので、propsで定義されていないstyleはここに書くことで記述可能です。

- サイズ名とその実値は以下の表の通り。

| サイズ名       | Padding [px] | Margin [px] | Gap [px] | 
| :------------: | :----------: | :---------: | :------: | 
| custom-xxsmall | 2            | 2           | --       | 
| xxxsmall       | --           | --          | 4        | 
| xxsmall        | 4            | 4           | 8        | 
| xsmall         | 8            | 8           | 12       | 
| custom-small   | 10           | 10          | --       | 
| small          | 12           | 12          | 16       | 
| custom-medium  | 14           | --          | --       | 
| medium         | 16           | 16          | 20       | 
| custom-large   | 18           | --          | --       | 
| large          | 20           | 20          | 24       | 
| xlarge         | 24           | 24          | 32       | 
| xxlarge        | 32           | 32          | 40       | 
| 3xlarge        | 40           | 40          | 48       | 
| 4xlarge        | 48           | 48          | 56       | 
| custom-5xlarge | 52           |             |          | 
| 5xlarge        | 56           |             |          | 
| 6xlarge        | 64           |             |          | 
| 7xlarge        | 72           |             |          | 
| 8xlarge        | 80           |             |          | 
| 9xlarge        | 88           |             |          | 
| 10xlarge       | 96           |             |          | 