---
name: souther-cheatsheet
description: "souther の言語仕様と構文のチートシート。souther の *.sou のファイルを参照・編集する時は必ずこのチートシートを開いておくこと。"
sources:
  - id: spec
    resource: https://github.com/souther-lang/souther/blob/main/specification.adoc
    version: 0.5.1
---

## Souther 言語仕様チートシート

以下の Cheatsheet は [souther specification](https://github.com/souther-lang/souther/blob/main/specification.adoc) を元に、言語仕様を網羅的に解説しています。

もし Cheatsheet を読んでも仕様が理解できない場合は、上記のリンク先の仕様書を参照してください。
仕様書はとても長い文書なので、コンテキストを圧迫します。

## Cheatsheet

```souther
// ============================================================================
// 1. モジュール宣言・公開 (exposing)・インポート (import)
//    - ファイル拡張子は .sou（1ファイル = 1モジュール、UTF-8、識別子はNFC正規化）
//    - exposing を省略すると自モジュールの全宣言を公開。exposing () は非公開
//    - exposing に >-> 合成 behavior を書く場合、出力型 `: Out1 | Out2` が必須 (E1605)
//    - exposing に乗る署名や公開ヘルパー本体が使う型は公開が必要 (E1611, E1628)
// ============================================================================
module example.cheatsheet exposing (
    // data（decoder / encoder は型公開に自動付随。Amount.decoder のようには書かない）
    Sku, Amount, Rate, Stage, TagSet, StockMap,
    BaseOrder, DraftOrder, SubmittedOrder, ConfirmedOrder, Order,
    PaymentMethod, CashPayment,
    OrgMember, Category,
    OrderRejected,
    // 公開する値・ヘルパー（インポート元へ閉じた形で展開される）
    taxRate, sampleDraft, addFee,
    // behavior
    now, checkInventory,
    validateDraft, confirmOrder, inspectOrder,
    // >-> 合成を exposing に載せる場合は出力契約を明記
    processOrder : ConfirmedOrder | InsufficientStock | InvalidTimestamp | OrderRejected
)

// 標準ライブラリの明示インポート（ワイルドカード禁止。裸で使う名前だけ列挙する）
import List ( map, filter )

// ※他モジュールのインポート記法（単体ファイルではコメント例示のみ）
// import example.billing as Billing ( Invoice )
// 修飾参照（Billing.Invoice や List.length）は import なしでも常に使える

// ============================================================================
// 2. data（型定義）と invariant（不変条件）
//    - すべてイミュータブル。null なし（欠損は ? か Sum ケースで表す）
//    - Unicode 識別子可（$ はコンパイラ予約、`_` 開始の識別子は禁止: E2306）
//    - invariant 違反：内部構築は abort、Decoder 境界では Raoh Result 失敗
// ============================================================================

// --- 2.1 Unit data（フィールドなし。`{}` ボディは禁止: E1008） ---
data CashPayment   // コメントを付けたい場合のみ明示（通常は Sum/出力で自動導入）
data InsufficientStock
data InvalidTimestamp

// --- 2.2 Newtype（data X = Y。外部表現は Y の裸の値になる） ---
// 名前付き invariant と無名 invariant の混在例（宣言順に評価される）
data Sku = String
    invariant nonEmpty = String.length(value) >= 1
    invariant pattern  = String.matches("[A-Z]{2}-\\d{3}", value) // 全体一致。\\ でエスケープ
    invariant String.length(value) <= 16                          // 無名節

data Amount = Int
    invariant nonNeg = value >= 0

data Rate = Decimal
    invariant value >= 0m && value <= 1m   // Decimal リテラルは m 必須（浮動小数なし）

// コレクションの Newtype（境界では配列 / オブジェクトとして裸表現）
data TagSet = Set<String>
    invariant nonEmpty = Set.size(value) >= 1

// 境界を越える Map のキーは String / 時刻型 / 列挙 Sum / それらの Newtype のみ (E1314)
data StockMap = Map<Sku, Int>

// --- 2.3 Sum data（OR） ---
// 全ケースが Unit の Sum = 列挙（Enumeration）
// 宣言順で順序比較 (<, <=, >, >=) が可能、JSON では裸の文字列、Map キーにもなる
data Stage = Drafting | Reviewing | Closed

// ネスト Sum（外部表現・match 網羅性ともリーフへ畳み込まれる）
// ※フィールドを持つケースは必ず別 `data` で宣言する（インラインレコード不可）
data DirectPayment = BankTransfer | ConvenienceStore
data PaymentMethod = CardPayment | CashPayment | DirectPayment

// --- 2.4 Product data（AND）・スプレッド（...）・Optional（?）・時刻型 ---
data BaseOrder =
    { id: Sku
    , amount: Amount
    , note: String?           // Option<String> の糖衣。? は data フィールド専用
    , orderedOn: Date         // ローカル日付（ゾーンなし）
    , openAt: Time            // 秒精度の時刻（ミリ秒以下なし）
    , createdAt: DateTime     // 秒精度のローカル日時
    , recordedAt: Instant     // ナノ秒精度の UTC タイムスタンプ（暦分解なし）
    , stage: Stage
    , tags: TagSet
    }
    invariant amount >= 0     // Newtype とベース型リテラルの比較は型が自動補完される

// フィールド合成（継承ではない。フィールドと invariant をフラットに取り込む）
data DraftOrder =
    { ...BaseOrder            // 定義側の ... は同名フィールド上書き不可（衝突は E1004）
    , discountRate: Rate      // ※値構築側の `T { ...x, f = v }` は上書き可
    }

data SubmittedOrder =
    { ...BaseOrder
    , submittedAt: DateTime
    }

data ConfirmedOrder =
    { ...BaseOrder
    , submittedAt: DateTime
    , confirmedAt: DateTime
    }
    invariant chronological = submittedAt <= confirmedAt

// 全ケースが BaseOrder を spread している Sum → Sum のまま order.id 読み取りや ...order が可能
data Order = DraftOrder | SubmittedOrder | ConfirmedOrder

// ビジネス失敗もただの data（error / Result 型は存在しない）
// ※Sum ケースや出力ユニオンに入る型は `type` というフィールド名を持てない (E1010)
data OrderRejected =
    { reason: String
    }

// --- 2.5 自己参照データ（ベースケース `?` または空になり得る List が必須: E1013） ---
data OrgMember =
    { name: String
    , manager: OrgMember?
    }

data Category =
    { title: String
    , children: List<Category>
    }

// ============================================================================
// 3. トップレベル let（値・ヘルパー関数・再帰・partial）
//    - 値（引数なし）：参照箇所に置換される。`let x () = ...` は不可
//    - ヘルパー（behavior なし）：仕様外の補助関数。非再帰はインライン展開
//    - ヘルパーは behavior を呼べない (E1818)。invariant からは純粋・全域なヘルパーのみ呼べる
// ============================================================================

// --- 3.1 値定義（定数・代表フィクスチャ。利用元の constructs には含まれない） ---
let taxRate = 0.10m

let sampleDraft = DraftOrder {
    id           = Sku("AB-001"),
    amount       = Amount(1000),
    note         = None,                                // ? フィールドでのみ None を書ける
    orderedOn    = Date("2026-07-25"),
    openAt       = Time("09:00"),
    createdAt    = DateTime("2026-07-25T09:00"),
    recordedAt   = Instant("2026-07-25T00:00:00Z"),     // ソースでは Z 形式のみ
    stage        = Drafting,                            // Unit は名前だけで構築
    tags         = TagSet(Set.singleton("vip")),
    discountRate = Rate(0.10m)
}

// --- 3.2 非再帰ヘルパー（型推論・Newtype 算術・タプル・関数値・Option） ---
// 本体から引数型が定まる場合は注釈省略可
let isPositive (n) = n > 0

// 非再帰ならコンテナ要素型を未確定のまま保持し、呼出元で単相化できる
let countItems (xs) = List.length(xs)

// Newtype 算術：同一 Newtype の + / -、スカラーとの * は同型を維持（constructs 不要）
let addFee (a: Amount): Amount = a + 500

// タプル・Rational（`/` の厳密有理数）・Decimal 丸め・Int 切り捨て除算は計算内部でのみ使用可
let calcQuota (total: Amount, unit: Amount, rate: Rate): (Int, Decimal) = {
    // 同じ Newtype 同士の `/` は単位が打ち消され Rational を返す（0除算は abort）
    let ratio = if unit > 0 then total / unit else Rational.fromInt(0)
    let whole = Rational.toInt(DOWN, ratio)

    // Int の切り捨て除算とプリミティブアームの match（0除算をケースで受ける）
    let half =
        match Int.truncatingDivide(total.value, 2) with
            | Int as q       -> q
            | DivisionByZero -> 0

    // Decimal 除算は桁数と RoundingMode を明示（HALF_UP / HALF_EVEN / DOWN 等）
    let scaled =
        match Decimal.divide(Decimal.fromInt(half), 1m + rate.value, 2, HALF_UP) with
            | Decimal as d   -> d
            | DivisionByZero -> 0m

    (whole + half, scaled)
}

// 値パイプ |>（左辺が右辺の最後の引数に入る）・ゲッター `.field`・束縛パターン
let summarizeOrders (orders: List<Order>): (Int, List<String>) = {
    let emptyTags: List<String> = []                    // 空コレクションは型注釈か文脈で確定
    let total =
        orders
            |> map(.amount)                             // (o) -> o.amount の糖衣
            |> map(.value)
            |> List.sum
    let ids =
        orders
            |> filter(o -> o.stage /= Closed)           // 不等号は /= （否定は Bool.not）
            |> map(o -> {
                let Sku(raw) = o.id                     // Newtype のパターン展開
                raw
            })
    (total, emptyTags ++ ids)                           // ++ は List 同士または String 同士の連結
}

// 関数を返すヘルパー（エスケープするラムダはクロージャ化される）
let makeAdder (delta: Int): (Int) -> Int = (x) -> x + delta

// Option のパイプ処理とコンストラクタネスト展開
let formatNote (o: DraftOrder): String =
    o.note
        |> Option.map(String.trim)
        |> Option.withDefault("no-note")

// --- 3.3 全域再帰ヘルパー（戻り値型必須。サイズ変化解析で停止性を自動証明） ---
let orgDepth (m: OrgMember): Int =
    match m.manager with
        | Some boss -> 1 + orgDepth(boss)               // Some は名前束縛のみ（as / Some _ 不可）
        | None      -> 1

let categoryCount (c: Category): Int =
    1 + List.fold((acc, child) -> acc + categoryCount(child), 0, c.children)

// --- 3.4 partial ヘルパー（非構造的再帰のオプトアウト） ---
// invariant からは呼べず、関数値として他へ渡すこともできない (E2001)
partial let countdown (n: Int): Int =
    if n <= 0 then 0 else countdown(n - 1)

// ============================================================================
// 4. behavior（仕様宣言・外部注入・constructs・depends on・ensures・>-> 合成）
// ============================================================================

// --- 4.1 外部依存 behavior（let なし・depends on なし → Java 抽象基底クラスとして注入） ---
behavior now : () -> DateTime
behavior checkInventory : (sku: Sku) -> Int | InsufficientStock

// ※未実装 behavior（depends on あり・let なし）は実装待ち状態を表す。
//   実装済み behavior が依存すると E1627 になるため例示のみ：
// behavior pendingQuote : (d: DraftOrder) -> ConfirmedOrder
//     depends on now

// --- 4.2 実装あり behavior（guard / 構築試行 / 節ごと分岐 / ensures / constructs） ---
behavior validateDraft : (
    rawCode: String,
    draft: DraftOrder
) -> SubmittedOrder | OrderRejected
    depends on now
    constructs Sku, SubmittedOrder, OrderRejected   // let ありなら省略可。書くと本体と完全一致強制
    ensures keptAmount = SubmittedOrder -> value.amount == draft.amount

// 実装 let：型は behavior から継承。depends on の依存が宣言順で末尾引数に付く
let validateDraft (rawCode, draft, now) = {
    // 構築試行（... as x else）：不変条件違反を abort ではなく業務分岐にする
    // 名前付き節を個別分岐（Sku に無名節があるため `| _` が必須: E2016）
    guard Sku(rawCode) as validSku else
        | nonEmpty -> OrderRejected { reason = "empty sku" }
        | pattern  -> OrderRejected { reason = "bad sku format" }
        | _        -> OrderRejected { reason = "sku too long" }

    // 通常の guard（if ... then <後続> else <離脱値> の糖衣）
    guard draft.stage < Closed else OrderRejected { reason = "already closed" }

    // 値構築の spread：余剰フィールド discountRate は無視され、id は上書きされる
    SubmittedOrder { ...draft, id = validSku, submittedAt = now() }
}

// --- 4.3 2段目ステージ用 behavior（1引数・Unit ケースは constructs に書かない: E1026） ---
behavior confirmOrder : (order: SubmittedOrder) -> ConfirmedOrder | InsufficientStock | InvalidTimestamp
    depends on now, checkInventory
    constructs ConfirmedOrder

let confirmOrder (order, now, checkInventory) = {
    match checkInventory(order.id) with
        | InsufficientStock -> InsufficientStock
        | Int as qty -> {                               // match アーム内で let/guard を使うには { } 必須
            guard qty >= 1 else InsufficientStock
            let ts = now()
            // この guard により ConfirmedOrder の invariant (submittedAt <= confirmedAt) が静的放電される
            guard order.submittedAt <= ts else InvalidTimestamp
            ConfirmedOrder { ...order, confirmedAt = ts }
        }
}

// --- 4.4 match 各種・ガード内包表記・Date 演算・unreachable ---
behavior inspectOrder : (order: Order, method: PaymentMethod) -> List<String>

let inspectOrder (order, method) = {
    // レコードパターン分解＋as、or-pattern（Sum 型に束縛）
    let stateLabel =
        match order with
            | DraftOrder { discountRate } as d ->
                if discountRate > 0m then "draft-discounted" else "draft"
            | SubmittedOrder | ConfirmedOrder as o ->
                // 2段目の match でのみ unreachable を記述（1段目直下の到達可能ケースは E1326）
                match method with
                    | DirectPayment -> "direct"   // ネスト Sum の中間名でもマッチ可能
                    | CardPayment   -> "card"
                    | CashPayment   -> unreachable "submitted orders do not use cash"

    // ガード内包表記 `[要素 | 条件]` と `++` 連結
    let flags =
           [ "high-value" | order.amount >= 10000 ]
        ++ [ "future"     | Date.daysBetween(Date("2026-01-01"), order.orderedOn) > 0 ]
        ++ [ stateLabel ]

    let (total, _) = summarizeOrders([order])           // タプル分解の破棄は `_` 可
    let nextMonth = Date.addMonths(1, order.orderedOn)
    let dateCheck =                                     // `_dateCheck` のように `_` 開始は不可 (E2306)
        match Date.fromParts(Date.year(nextMonth), Date.month(nextMonth), 1) with
            | Date as d -> Date.daysBetween(order.orderedOn, d)
            | NotADate  -> 0

    let bump = makeAdder(1)
    if isPositive(bump(total)) && dateCheck >= 0 then flags else []
}

// --- 4.5 順次合成 >->（Railway 型ルーティング） ---
// - 1段目は多引数OK、2段目以降は1引数のみ
// - 受け取られないケース（OrderRejected）は本線から離脱して最終出力へ積まれる
// - depends on は自動推論（now ∪ checkInventory）、let や ensures は書けない
behavior processOrder = validateDraft >-> confirmOrder
// 内部合成で出力を明示検算したい場合は末尾に `-> Out1 | Out2` を書ける

// ============================================================================
// 5. fake と example（コンパイル時検証テスト・十分性測定の対象）
//    - 実行時クラスは生成されない。壊れた例はコンパイルエラー (E1905)
//    - 別ファイルに分離する場合は先頭に `examples for example.cheatsheet` と書く
//    - 可読性と保守性のため、 fixture, fake, examples 専用の let は `.example.sou` に分離する
// ============================================================================

// 関数依存のスタブテーブル（先頭一致。`_` はデフォルト行）
fake checkInventory
    | (Sku("AB-001")) -> 10
    | (Sku("ZZ-999")) -> InsufficientStock
    | _               -> 0

example validateDraft
    // with で定数依存を供給。期待値はケース名のみ（アーム一致）も可
    | "valid draft submits"
        : ("AB-001", sampleDraft)
        with now = DateTime("2026-07-25T10:00")
        -> SubmittedOrder
    // 期待値に構築式を書くと構造的完全一致を検証
    | "empty sku is rejected"
        : ("", DraftOrder { ...sampleDraft, amount = addFee(sampleDraft.amount) })
        with now = DateTime("2026-07-25T10:00")
        -> OrderRejected { reason = "empty sku" }

example processOrder
    // 合成 behavior の入力は1段目の引数。fake テーブル + with で全依存を供給
    | "happy path reaches confirmed"
        : ("AB-001", sampleDraft)
        with now = DateTime("2026-07-25T10:00")
        -> ConfirmedOrder
    | "out of stock stops at second stage"
        : ("ZZ-999", DraftOrder { ...sampleDraft, id = Sku("ZZ-999") })
        with now = DateTime("2026-07-25T10:00")
        -> InsufficientStock
    | "first stage departure bypasses second stage"
        : ("bad", sampleDraft)
        with now = DateTime("2026-07-25T10:00")
        -> OrderRejected
    // ※答え未記入の行は `-> <?>` と書ける（--generate が生成する形式。残ると E1934 警告）
```

## チートシートに書きにくい「禁止事項・境界ルール」クイックリファレンス

| カテゴリ | 禁止 / 制約ルール |
| --- | --- |
| **意図的に存在しない機能** | `null`、例外 (`throw`/`catch`)、ミュータブル状態、継承、構造的交差型 (`A & B`)、ユーザー定義ジェネリクス、型クラス、非同期/スレッド、任意 Java API 呼び出し、`/* ... */` ブロックコメント、複数行文字列リテラル |
| **境界に出せない型** (`data` フィールド / `behavior` 入出力) | タプル `(A, B)`、関数型 `(A) -> B`、`Rational`、二重 Optional、`Option` の behavior 入出力直置き、言語組み込み失敗ケース (`DivisionByZero` / `NotANumber` / `NotADate` / `NotATime` / `RoundingMode`)、入力位置の無名ユニオン (`A | B`) |
| **`?` と `Option` の罠** | `?` は `data` フィールドのみ（`List<T?>` は禁止で `List<Option<T>>`）。`Some(...)` は構築に使えず `?` フィールドに素の値を書く。`None` も `?` フィールド専用 |
| **spread (...)** | `data` 定義では同名フィールドの上書き不可（E1004）。値構築 `T { ...x, f = v }` は上書き可 |
| **`constructs`** | Unit data は書けない（E1026）。`let` ありは省略可だが書くと本体＋ヘルパーと完全一致強制（E1002/E1006）。Java 注入（`let` なし）はフィールド持ち生成に必須かつ対象型の公開必須（E1305） |
| **データ vs 値の衝突** | 同一モジュール内で `data` と `let`（または `behavior`）に同じ名前は付けられない（E1012）。`data` や `module` に標準ライブラリ修飾子名 (`List`, `Map` 等) や `souther.*` は使えない |
| **不変条件違反の行き先** | **Decoder 境界**: Raoh の `Result` 失敗（`Issues` 蓄積）。**ドメイン内部**: `ConstraintViolation` で abort（キャッチ不可、`?` やユニオンに現れない） |
| **Java 相互運用（非対称）** | Java → Souther は OK（レコード、`sealed interface`、`Type.$Codec.decoder()/jsonDecoder()/recordDecoder()/encoder()`、`pkg.$Behavior.Name.of()/bind(...)`）。Souther → 任意 Java は禁止（`let` なし `behavior` の抽象基底クラスを Java 側で `extends` して注入） |

## `example` を短く保つ書き方

examples の組み合わせ爆発は「テストの面倒さ」ではなく、「1つの behavior の責務が肥大化している（循環的複雑度が高すぎる）」という設計上のアラームです。以下の対策を検討してください。
- 組み合わせの乗算は `behavior` を単一責任の原則で分割して Composition(`>->`) で合成することで加算に変える。
- "Parse, don't validate" を徹底し、値の制約を `invariant` に押し込む
- ネストした `if` を独立ルールのリストや個別の `behavior` に分解する
- 組み合わせの多いマスタ引き当ては敢えてロジック分岐から外し `depends on` で注入する

### 代表 fixture ＋ `...` spread 差分を使う

各 `example` 行で全フィールドを書き直すと保守不能になる。正常系の代表値をトップレベル値（引数なし `let`）として定義し、各行は「何を変えたか」だけを書く。

```souther
// 代表 fixture（参照元 behavior の constructs には含まれない）
let baseDraft = DraftOrder {
    id = Sku("AB-001"), amount = Amount(1000), note = None, ...
}

example validateDraft
    | "ceiling on"  : ("AB-001", DraftOrder { ...baseDraft, amount = Amount(100000) })
        with now = DateTime("2026-07-25T10:00") -> SubmittedOrder
    | "ceiling off" : ("AB-001", DraftOrder { ...baseDraft, amount = Amount(100001) })
        with now = DateTime("2026-07-25T10:00") -> OrderRejected
```

* 期待値がケース種別だけで十分なら型名のみ（`-> SubmittedOrder`）、値まで固定したい行だけ構築式（`-> OrderRejected { reason = "..." }`）を使う。

## CLI ワークフロー

### 基本ループ

1. **モデルと最小の正常系を書く**: 型・`invariant`・`behavior` と代表 fixture を用意する。
2. **穴を一覧化する**: `souther-ex --generate` を実行し、未充足の義務（境界 ON/OFF/IN/OUT・分岐・判定・書き換え）に対する候補行（`-> <?>`）を確認する。
3. **fixture ＋ spread で短く埋める**: `--generate` の出力を丸貼りせず、必要な差分だけ `T { ...base, ... }` に書き直し、`<?>` を期待結果で確定させる（`<?>` が残ると E1934）。
4. **充足を検証する**: `souther-ex --compact --require-adequate` で差分と抜けを確認する。

### コマンド実行の注意点

```bash
# コマンド一覧の確認
souther --help
souther-ex --help

# stdlib の関数名・引数順・戻り型を確認する
souther api <Module>
souther api --search <term>

# examples for で分離した場合、自動探索されないためモデルと両方を渡す
souther-ex model.sou model.examples.sou

# 対象を絞って回す（指定した名前が存在しないとエラーになる）
souther-ex --module example.order --behavior validateDraft model.sou model.examples.sou

# 未充足義務の候補行を生成（期待値は <?> で出力される）
souther-ex --generate model.sou model.examples.sou
```

## よくある問題と解決策

### `undetermined` と `partial` を防ぐモデリング・テスト指針

- **境界座標を派生値で包まない（`rule_unread` / `E2011` 回避）**: 境界解析が直接読める座標はフィールド値および直接の `String.length(x)` / `List.length(x)` / `Set.size(x)` / `Map.size(x)` 等に限られる。`String.length(String.trim(value))`、`String.trim(x) == x`、`Date.daysBetween(DateTime.toDate(a), DateTime.toDate(b))`、プリミティブ `List<String>` 上の `List.all(...)`、同一レコード上の3変数連鎖不等式（`a <= b` かつ `b <= c`）、`List.fold` 戻り値のタプル分解後の分岐は解析不能（`rule_unread`）になる。直接の `String.length(value)`＋正規表現、要素 Newtype `List<Line>`、`DateTime.addDays(n, dt) <= now` を使う。
- **外部依存 `behavior`（`let` なし）の `not_measured` 解消**: 出力が Sum または入力に分割軸（列挙・`Bool`・`?`）を持つ外部依存 `behavior` は、それ自体に対する `example` 行（`fake` と矛盾しない契約行）を置かないと `not_measured` となりモジュール全体が `undetermined` のまま残る。
- **型の境界点（`ON` / `IN`）は「その型を入力に取る `behavior`」で踏む**: バリデーション `behavior` の出力として構築しただけでは `data` 自身の境界義務は消えない。フィールド間時系列 `a <= b` も入力位置で `a == b`（`ON`）と `a < b`（`IN`）の双方を与える。
- **兄弟エラー分岐と純粋サブ処理の分離**: 同一エラー型でフィールド値（理由文字列など）だけが異なる分岐は、期待値を型名のみ（`-> Err`）にすると `REWR arm_as_sibling` が残るため構築式まで書く。複雑な純粋変換は引数のみの `behavior`（`depends on` なし、他 `behavior` の `let` から直接呼出可）に切り出すと、呼び出し側へ fold/rewrite 義務が伝播しない。また大きな `match` の直前で非離脱の `if` 代入を行うと決定規則（`rules`）が直積爆発するため、異常系は先頭 `guard ... else ...` で早期離脱させる。

### エラーと対策

- ブロック内のローカルラムダに引数型注釈 `(x: String) -> ...` を書くと構文エラー（`E2302`）。型注釈が書けるのはトップレベル `let` のみ。
- 多引数 `fake` で `| (a, _, c) -> ...` や `| (_, _, _) -> ...` のようにタプル要素へ `_` を書くと構文エラー（`E2302`）。`fake` の `_` は行全体のデフォルト `| _ -> ...` 専用であり、個別行には具体値を書く必要がある。
- 無名ユニオン `List<T> | Err` に対して `| List<T> as xs ->` と型引数付きで `match` すると構文エラー（`E2303`）。また `List.fold` で早期離脱用の Sum を累積する際、初期値 `OkCase([])` を注釈なしで渡すと具体型に推論されて `match` が `E1202` になる。
- ベース型の `let` 定数や変数との比較（`試行回数 < 最大試行回数`）には自動補完が効かず `E1319` になる（`.value` が必要）。