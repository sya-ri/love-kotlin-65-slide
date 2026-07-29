---
marp: true
title: AIには任せない
paginate: true
---

# 🤖 AIには任せない

sya-ri

---

![bg right:33% w:280](https://github.com/sya-ri.png)

# 👋 Souya Ichikawa (sya-ri)

- フルスタックエンジニア
  - YUMEMI Part of Accenture Song
  - Kotlin, TypeScript, React, AWS, ...
- コミュニティ活動
  - Kotlin愛好会
  - try! Swift Tokyo

---

# 😟 AI に対して、こんなこと思いませんか？

- コードレビューが大変
- 活用する方法が分からない
- コードが不安定で怖い
- 品質の低いコードばかり書かれて困る
- プログラミングの楽しい部分を奪われてつらい

---

<!-- _class: lead -->

# 🕰️ これ、実は AI より前の時代にも<br>起きていたのかもしれません

---

# 🧑‍💻 良いモデルでも、プロジェクトでは新人

- 一般的な開発経験やコード理解は高い
- それでも、プロジェクトの経緯や前提は知らない
- チーム固有の判断基準や取り決めも持っていない

モデルの品質だけでは、**プロジェクト固有の品質は保証できない**

---

<div class="comparison">
<div class="comparison-column">

## 🤖 AI を動かす

- コードレビューが大変
- 活用する方法が分からない
- コードが不安定で怖い
- 低品質なコードに困る
- 楽しい部分を奪われる

</div>
<div class="comparison-column comparison-column-right">

## 👥 チームを動かす

- 全員のコードレビューが大変
- 力を活かす方法が分からない
- 成果物の品質が安定しない
- チームの品質基準が揃わない
- コードを書く時間が減る

</div>
</div>

<style scoped>
section {
  padding: 32px 48px;
}

.comparison {
  display: flex;
  align-items: stretch;
  gap: 44px;
  width: 100%;
  box-sizing: border-box;
}

.comparison-column {
  flex: 1 1 0;
  min-width: 0;
}

.comparison-column-right {
  padding-left: 44px;
  border-left: 2px solid #d5d9de;
}

h2 {
  margin: 0 0 24px;
  font-size: 34px;
  text-align: center;
}

ul {
  margin: 0;
  padding-left: 28px;
}

li {
  margin-bottom: 18px;
  font-size: 25px;
}
</style>

---

# 📏 一般論はツールに、固有ルールは人に任せていた

<div class="rule-split">
<div>

## 🌐 一般的なルール

有名な Lint・静的解析でチェック

- 書式
- よくあるバグ
- 言語のベストプラクティス

</div>
<div>

## 🏠 プロジェクト固有のルール

人間がレビューを通じて学習

- 設計方針
- チーム内の取り決め
- 「このプロジェクトではこうする」

</div>
</div>

<style scoped>
.rule-split {
  display: flex;
  gap: 48px;
  width: 100%;
}

.rule-split > div {
  flex: 1 1 0;
  min-width: 0;
}

.rule-split > div + div {
  padding-left: 48px;
  border-left: 2px solid #d5d9de;
}

h2 {
  font-size: 30px;
}

p {
  font-size: 22px;
}
</style>

---

# 🧠 人間は、レビューを次の実装に活かせる

- 指摘されたことを覚える
- 似た場面にも応用する
- 少しずつチームの感覚を身につける

---

# 🔄 AI は、レビューで得た学習を持ち越しにくい

- セッションが変わると、指摘が引き継がれない
- モデルが変わると、振る舞いも変わる
- 同じ間違いを繰り返すことがある

生成量が増えるほど、**人間のレビューがボトルネックになる**

---

# 📝 まず、プロジェクトのルールを言葉にする

- `AGENTS.md` / `CLAUDE.md`
- Skills / Rules
- コーディング規約・設計ドキュメント

プロジェクトの考え方を、**コンテキストとして共有する**

---

# 📄 ただし、文章は「判断材料」

- 読み落とすことがある
- 解釈がぶれることがある
- 守ったかどうかの確認はレビュー頼み

伝えることはできても、**守らせる保証にはならない**

---

<!-- _class: lead -->

# 🔍 このままだと、AI がコードを生成するほど<br>人間のレビュー負荷が高まっていく

生成は速くなる。確認は人間のまま。

---

<!-- _class: lead -->

# 🏗️ 人間に覚えてもらっていたルールを<br>プロジェクト自身に覚えさせる

ドキュメントに加えて、プロジェクト固有の Lint・テスト・CI へ

---

# ⚖️ 検出は detekt、判断はコンテキストへ

<div class="decision-split">
<div>

## ⚙️ detekt

- 違反かどうかを機械的に判定
- 実装のたびに同じ基準でチェック

</div>
<div>

## 💬 AGENTS.md / CLAUDE.md

- 設計の意図やトレードオフを共有
- 判断に必要な背景を AI に渡す

</div>
</div>

機械に任せられる確認を減らし、**設計判断のコンテキストを濃くする**

<style scoped>
.decision-split {
  display: flex;
  gap: 48px;
  width: 100%;
  margin: 34px 0;
}

.decision-split > div {
  flex: 1 1 0;
  min-width: 0;
}

.decision-split > div + div {
  padding-left: 48px;
  border-left: 2px solid #d5d9de;
}

h2 {
  font-size: 28px;
}

li,
p {
  font-size: 20px;
}
</style>

---

# 🧩 detekt のルールを、プロジェクト内に持つ

```text
libs/detekt-rules/
├── build.gradle.kts
├── src/main/kotlin/example/detekt/rules/
│   ├── ProjectRuleSetProvider.kt
│   ├── NoQueryExecutionInLoop.kt
│   ├── RequireKDoc.kt
│   └── MethodNamingRule.kt
├── src/main/resources/META-INF/services/
│   └── dev.detekt.api.RuleSetProvider
└── src/test/kotlin/example/detekt/rules/ ...
```

```kotlin
detektPlugins(project(":libs:detekt-rules"))
```

---

# 🔁 例 1：N+1 のきっかけを検出する

<div class="code-compare">
<div>

## ❌ Before

```kotlin
keys.map { key ->
    queries
        .selectByKey(key)
        .executeAsOne()
}
```

</div>
<div>

## ✅ After

```kotlin
queries
    .selectByKeys(keys)
    .executeAsList()
```

</div>
</div>

ループ内のクエリ実行を検出し、まとめて取得する

<style scoped>
.code-compare {
  display: flex;
  gap: 48px;
  width: 100%;
}

.code-compare > div {
  flex: 1 1 0;
  min-width: 0;
}

.code-compare > div + div {
  padding-left: 48px;
  border-left: 2px solid #d5d9de;
}

h2 {
  font-size: 28px;
}

pre {
  font-size: 17px;
}
</style>

---

# 📚 例 2：公開 API に KDoc を要求する

<div class="code-compare">
<div>

## ❌ Before

```kotlin
fun normalize(
    value: String,
): String
```

</div>
<div>

## ✅ After

```kotlin
/** 値を正規化する。 */
fun normalize(
    value: String,
): String
```

</div>
</div>

public / internal の意図を、コードの近くに残す

<style scoped>
.code-compare {
  display: flex;
  gap: 48px;
  width: 100%;
}

.code-compare > div {
  flex: 1 1 0;
  min-width: 0;
}

.code-compare > div + div {
  padding-left: 48px;
  border-left: 2px solid #d5d9de;
}

h2 {
  font-size: 28px;
}

pre {
  font-size: 18px;
}
</style>

---

# 🏷️ 例 3：戻り値とメソッド名を揃える

```kotlin
fun fetchExists(): Boolean
//                  ↓
fun exists(): Boolean
```

```kotlin
fun fetchValue(): String?
//                  ↓
fun fetchValueOrNull(): String?
```

命名から、戻り値の意味を予測できるようにする

<style scoped>
section {
  padding: 34px 42px;
}

h1 {
  font-size: 42px;
}

pre {
  font-size: 18px;
  margin: 18px 0;
}

p {
  font-size: 20px;
}
</style>

---

# 🌱 ルールも、プロジェクトのコードとして育てる

<div class="rule-assets">
<div>

## 📏 Rule

何を違反とするか

</div>
<div>

## 🧪 Test

違反する例 / しない例

</div>
<div>

## 📖 Docs

理由と Before / After

</div>
</div>

ルール変更もレビューし、CI で全員に適用する

<style scoped>
.rule-assets {
  display: flex;
  gap: 20px;
  width: 100%;
  margin: 40px 0 46px;
}

.rule-assets > div {
  flex: 1 1 0;
  padding: 26px 20px;
  border: 2px solid #d5d9de;
  border-radius: 12px;
  text-align: center;
}

h2 {
  font-size: 28px;
}

.rule-assets p {
  font-size: 19px;
}
</style>

---

# ♻️ detekt の指摘を、AI へのフィードバックにする

```text
AI が実装
    ↓
detekt が違反を検出
    ↓
理由と修正例を AI に返す
    ↓
AI が修正
```

```text
ループ内で query を実行せず、まとめて取得する。
  After: queries.selectByKeys(keys).executeAsList()
  Docs:  libs/detekt-rules/docs/NoQueryExecutionInLoop.md
```

人間がレビューする前に、機械的な指摘を解消する

<style scoped>
section {
  padding: 28px 42px 40px;
}

h1 {
  font-size: 40px;
  margin-bottom: 18px;
}

pre {
  font-size: 15px;
  line-height: 1.25;
  margin: 12px 0;
}

p {
  font-size: 19px;
  margin-top: 12px;
}
</style>

---

<!-- _class: lead -->

# 🛠️ 必要だったものを、実際に作った

---

<h2 class="repo-link">
    <a href="https://github.com/sya-ri/sqldelight-check" target="_blank" rel="noopener noreferrer">
      <img src="./assets/github-mark.svg" alt="GitHub">
      sya-ri/sqldelight-check
  </a>
</h2>

- SQLDelight の `.sq` / `.sqm` を対象にした Gradle Plugin
- SQLDelight のモデルと Dialect 情報を使ってルールを実行
- チェック・安全な自動修正・CI 向けレポートに対応

```shell
./gradlew sqldelightCheck
./gradlew sqldelightFix
```

<style scoped>
section {
  padding: 32px 42px;
}

h2 {
  font-size: 32px;
  margin-bottom: 12px;
}

.repo-link a {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}

.repo-link img {
  width: 32px;
  height: 32px;
}

li {
  font-size: 18px;
  margin: 8px 0;
}

pre {
  font-size: 17px;
  margin: 18px 0;
}
</style>

---

<h2 class="repo-link">
    <a href="https://github.com/sya-ri/sqldelight-oracle" target="_blank" rel="noopener noreferrer">
      <img src="./assets/github-mark.svg" alt="GitHub">
      sya-ri/sqldelight-oracle
  </a>
</h2>

- SQLDelight で Oracle Database 向けの SQL を扱う Dialect
- sqldelight-check が Oracle として解析するための Dialect 情報
- Oracle 固有の書き方をチェックするルールセット

<style scoped>
h2 {
  font-size: 32px;
  margin-bottom: 30px;
}

.repo-link a {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}

.repo-link img {
  width: 32px;
  height: 32px;
}

li {
  font-size: 21px;
  margin: 20px 0;
}
</style>

---

<h2 class="repo-link">
    <a href="https://github.com/sya-ri/fiktion" target="_blank" rel="noopener noreferrer">
      <img src="./assets/github-mark.svg" alt="GitHub">
      sya-ri/fiktion
  </a>
</h2>

- Kotlin の型から、オブジェクトグラフ全体を自動生成
- テストで重要な値だけを DSL で上書き
- Seed を指定すれば、同じテストデータを再現できる

```kotlin
val value = fake<Example> {
    Example::name generates "expected"
}
```

<style scoped>
section {
  padding: 32px 42px;
}

h2 {
  font-size: 32px;
  margin-bottom: 12px;
}

.repo-link a {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}

.repo-link img {
  width: 32px;
  height: 32px;
}

li {
  font-size: 18px;
  margin: 8px 0;
}

pre {
  font-size: 18px;
  margin: 18px 0;
}
</style>

---

<div class="fsl-links">
  <h2 class="repo-link">
    <a href="https://github.com/ymm-oss/fsl" target="_blank" rel="noopener noreferrer">
      <img src="./assets/github-mark.svg" alt="GitHub">
      ymm-oss/fsl
    </a>
  </h2>
  <a class="docs-link" href="https://ymm-oss.github.io/fsl/" target="_blank" rel="noopener noreferrer">
    公式ドキュメントを開く ↗
  </a>
</div>

**生成 AI が書き、検証し、修正するための形式仕様言語**

- ビジネス・要件・設計を、つながった仕様として記述
- `fslc` が矛盾や反例を検証し、機械可読な結果を返す
- AI は検証結果を読み、仕様を修正して再び検証する

人間が意図を確認し、**機械が「書かれた仕様」を検証する**

<style scoped>
.fsl-links {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 28px;
}

.repo-link {
  margin: 0;
  font-size: 32px;
}

.repo-link a {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}

.repo-link img {
  width: 32px;
  height: 32px;
}

.docs-link {
  color: #24476b;
  font-size: 18px;
}

li,
p {
  font-size: 20px;
}

li {
  margin: 14px 0;
}
</style>

---

# 🛡️ 自作するなら、まず開発支援から

<div class="maintenance-split">
<div>

## 🏭 アプリ本体に必要

- 動作やデータに直接影響する
- 長期的な互換性・障害対応が必要

</div>
<div>

## 🧰 開発時・テスト時だけ

- 問題があれば外しやすい
- 導入する範囲を限定できる

</div>
</div>

本番コードの中核は自作しすぎず、**実績のある選択肢を使う**

<style scoped>
.maintenance-split {
  display: flex;
  gap: 48px;
  width: 100%;
  margin: 42px 0;
}

.maintenance-split > div {
  flex: 1 1 0;
  min-width: 0;
}

.maintenance-split > div + div {
  padding-left: 48px;
  border-left: 2px solid #d5d9de;
}

h2 {
  font-size: 28px;
}

li,
p {
  font-size: 20px;
}
</style>

---

# 📦 すべてを OSS にしなくてもいい

OSS にすると、公開・リリース・互換性維持などの<br>
メンテナンスコストが増える

```text
project/
├── app/
├── detekt-rules/
└── testing-tools/
```

そこまでしたくなければ、**マルチプロジェクトの1モジュールで十分**

再利用価値が見え、**メンテナンスしてもいいと思えたら**外へ切り出す

<style scoped>
p {
  font-size: 21px;
}

pre {
  font-size: 18px;
  margin: 24px 0;
}
</style>

---

# 🪜 まず言葉にする。機械化は、その後。

<div class="review-flow">
<div>

## 1. 💬 GitHub でレビュー

積極的に指摘する  
「なぜ」を言葉にする

</div>
<div class="flow-arrow">→</div>
<div>

## 2. 📝 コンテキストに残す

`AGENTS.md` / Rules / Skills  
次の実装でも使える形にする

</div>
<div class="flow-arrow">→</div>
<div>

## 3. ⚙️ 機械化する

コンテキストが増えてきたら  
Lint / custom rule へ

</div>
</div>

言語化は、**チームと AI の共通理解**になり、**機械化の設計図**になる

<style scoped>
.review-flow {
  display: flex;
  align-items: center;
  width: 100%;
  margin: 54px 0 58px;
}

.review-flow > div:not(.flow-arrow) {
  flex: 1 1 0;
  min-width: 0;
}

.flow-arrow {
  flex: 0 0 54px;
  color: #7a8694;
  font-size: 38px;
  text-align: center;
}

h2 {
  font-size: 24px;
}

.review-flow p {
  font-size: 18px;
  line-height: 1.6;
}

section > p {
  font-size: 20px;
}
</style>

---

<!-- _class: lead -->

# 🎯 AIには任せない

何を正しいとするかは、人間が決める。  
そのルールは、プロジェクトに覚えさせる。

**だから、コードを書くためのコードを書く。**
