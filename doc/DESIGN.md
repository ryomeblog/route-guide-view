# ルート街路ビュー再生アプリ 設計書

> 出発地から目的地までのルートを、車載動画のように「街路レベル画像」で連続再生するWebアプリの設計書。
> **MapillaryJS を主体**とし、Mapillary がカバーしていない区間のみ **Google Maps Embed API** にフォールバックする。
> 完全無料・**PWA**として GitHub Pages（静的ホスティング）で運用し、再生は**共有URL**で再現・共有できる。

- ステータス: 全体設計（画面デザインは別途）
- 対象範囲: 技術スタック / アーキテクチャ / データ設計 / 処理フロー / コンポーネント設計 / 外部API設計 / 共有URL設計 / PWA設計 / デプロイ設計
- 非対象: 画面のビジュアルデザイン、詳細UIレイアウト

### 「動画化」の定義（重要）

本アプリは**動画ファイル（MP4等）を生成しない**。街路画像を**その場でブラウザ上に連続再生する（＝動画のように見せる）**方式を採る。

- 保存・配布できる動画データは作らない。
- 共有は「動画ファイル」ではなく**共有URL（再生レシピ）**で行う。URLに出発地・目的地・オプションを載せれば、開いた人のブラウザが正規に画像を取得して同じ再生を再現する。
- この方式は、巨大な動画ファイルを避けられ、ディープリンク（再生位置指定）が可能で、街路画像の再配布に関する各サービス規約のリスクも回避できる、という3点で動画書き出しより優れる。

---

## 1. 目的とコンセプト

運転前に「これから通る道」を視覚的に把握するためのアプリ。地図上の経路だけでなく、その経路に沿った実際の街並みをコマ送り〜連続再生で確認できる。

設計上の絶対条件:

1. **無料で運用できること** — 有料の Street View Static / Dynamic API は使わない。
2. **静的ホスティングで動くこと** — バックエンドサーバを持たず、すべてブラウザ内（クライアント）で完結し、外部の無料APIを直接呼ぶ。
3. **街路画像はMapillary主体** — 滑らかな前進ナビが可能な MapillaryJS を既定とし、撮影シーケンスが無い区間だけ Google Embed で補う。
4. **共有URLで再現できること** — 再生は出発地・目的地・オプションから決定的に再構築できるため、URLにそれらを載せて共有する（動画書き出しは行わない）。
5. **PWAとしてインストールできること** — ホーム画面に追加でき、アプリシェルはオフラインでも起動する（ただし街路画像・経路探索は通信必須）。

---

## 2. 要件

### 2.1 機能要件

| ID   | 要件                                                                     |
| ---- | ------------------------------------------------------------------------ |
| F-1  | 地図クリックまたは地名検索で、出発地・目的地の2点を指定できる            |
| F-2  | 2点間の自動車ルートを探索し、地図上に表示する                            |
| F-3  | ルートに沿って街路画像を連続再生（コマ送り）できる                       |
| F-4  | 再生 / 一時停止 / 速度変更 / シーク（任意地点へジャンプ）ができる        |
| F-5  | 各地点で進行方向を向いた視界を表示する                                   |
| F-6  | Mapillary がカバーする区間は MapillaryJS で滑らかに再生する              |
| F-7  | Mapillary 非カバー区間は自動的に Google Embed に切り替える               |
| F-8  | 再生中の現在地を地図上のマーカーで同期表示する                           |
| F-9  | ルート線をソース別（Mapillary区間 / フォールバック区間）に色分け表示する |
| F-10 | 現在のルート（および任意で再生位置）を共有URLとして生成・コピーできる    |
| F-11 | 共有URLを開くと、同じルート・オプションで再生を再現する                  |
| F-12 | PWAとしてインストールでき、スタンドアロン起動できる                      |

### 2.2 非機能要件

| ID  | 要件                                                                  |
| --- | --------------------------------------------------------------------- |
| N-1 | 月額0円で運用可能（無料枠・無料サービスのみ）                         |
| N-2 | GitHub Pages 上の静的サイトとして配信できる                           |
| N-3 | APIキーはクライアントに露出する前提で、リファラ制限等で保護する       |
| N-4 | Mapillary 画像表示時は出典（クレジット）を必ず表示する                |
| N-5 | 主要モダンブラウザ（Chrome / Safari / Firefox / Edge）で動作する      |
| N-6 | 共有URLは短く保つ（地点座標＋オプションのみ。経路は開いた側で再取得） |
| N-7 | PWAのアプリシェルはオフライン起動できる（動的データは通信必須と明示） |

---

## 3. 技術スタック

| 区分           | 採用技術                                               | 無料条件 / 備考                                   |
| -------------- | ------------------------------------------------------ | ------------------------------------------------- |
| ランタイム     | React + TypeScript                                     | —                                                 |
| ビルド         | Vite                                                   | `base` をリポジトリ名に設定して GitHub Pages 対応 |
| 公開           | GitHub Pages + GitHub Actions                          | 静的ホスティング。無料                            |
| 地図描画       | MapLibre GL JS（`react-map-gl`）                       | OSS。無料                                         |
| 地図タイル     | OpenFreeMap                                            | キー不要・無料                                    |
| 経路探索       | OpenRouteService（推奨）または OSRM 公開デモ           | ORSは無料キー。OSRMはキー不要だがSLA無し          |
| 地点検索       | Photon（komoot）／地図クリックで代替可                 | キー不要・無料                                    |
| 幾何計算       | turf.js（`along` / `length` / `bearing` / `distance`） | OSS。無料                                         |
| 街路画像（主） | MapillaryJS + Mapillary Graph API + ベクタタイル       | 無料・要アクセストークン・出典表示必須            |
| 街路画像（副） | Google Maps Embed API（streetview モード）             | **無料・無制限**。Embed専用キーをリファラ制限     |
| 状態管理       | Zustand（軽量ストア）または React Context + useReducer | OSS。無料                                         |
| PWA            | vite-plugin-pwa（Workbox）                             | manifest + Service Worker を自動生成。無料        |
| 共有URL        | 自前の軽量シリアライザ（URL hash）                     | ライブラリ不要。geometryは載せず再取得            |

> Google については「Embed API は無料・無制限」「Static / Dynamic Street View は有料」という切り分けが前提。本アプリは Embed のみを使用する。

---

## 4. システムアーキテクチャ

### 4.1 全体構成

```
┌──────────────────────────── ブラウザ（GitHub Pages 配信のSPA）────────────────────────────┐
│                                                                                          │
│  入力層        ① 2地点指定（地図クリック / Photon検索）                                    │
│     │                                                                                    │
│  取得層        ② 経路探索（ORS / OSRM）→ RoutePlan（GeoJSON LineString）                  │
│     │          ③ カバレッジ取得（Mapillaryベクタタイル / Graph API, bbox分割）            │
│     │                                                                                    │
│  処理層        ④ 点列サンプリング（turf）→ RouteFrame[]                                    │
│     │          ⑤ フレーム⇄画像マッチング → FrameBinding[]                                  │
│     │          ⑥ ソース別セグメント化 → PlaybackSegment[]                                 │
│     │                                                                                    │
│  状態層        ⑦ 再生状態（currentFrame / speed / status / activeSource）                 │
│     │                                                                                    │
│  表示層        ⑧a 地図表示（MapLibre：現在地マーカー＋ソース別ルート線）                   │
│                ⑧b 街路ビューア                                                           │
│                     ├─ MapillaryJS（既定・滑らか）                                       │
│                     └─ Google Embed iframe（フォールバック）                              │
└──────────────────────────────────────────────────────────────────────────────────────────┘
        │                 │                  │                   │
        ▼                 ▼                  ▼                   ▼
   Photon API        ORS / OSRM        Mapillary API        Google Embed API
  （ジオコード）      （経路探索）     （画像・タイル）        （iframe）
```

### 4.2 ソース選択方針（本設計の中心）

- **既定は Mapillary**。サンプリングした各地点について、近傍（既定 25m 以内）に Mapillary 画像が存在すれば Mapillary 区間とする。
- **存在しない地点だけ Google Embed**。連続する非カバー地点をまとめてフォールバック区間とする。
- 再生時はセグメント境界でビューアを切り替える。両ビューアは常時マウントしておき、`activeSource` で表示を切り替える（MapillaryJS は初期化が重いため使い回す）。

---

## 5. データ設計

### 5.1 ドメインモデル（型定義）

```ts
// 経度・緯度（GeoJSON順: [lng, lat]）
type LngLat = [number, number]

// 街路画像のソース種別
type SourceKind = "mapillary" | "google_embed"

// 経路探索の結果
interface RoutePlan {
  origin: LngLat
  destination: LngLat
  geometry: GeoJSON.LineString // 経路のポリライン
  distanceMeters: number
  durationSeconds: number
}

// ルートを等間隔サンプリングした1コマ
interface RouteFrame {
  index: number
  position: LngLat
  distanceAlong: number // 始点からの距離(m)
  heading: number // 次フレームへの方位(度, 0=北, 時計回り)
}

// 各フレームに割り当てるソースと、Mapillary時の画像参照
interface FrameBinding {
  frameIndex: number
  source: SourceKind
  mapillaryImageId?: string // source === "mapillary" のとき
  mapillarySequenceId?: string
  captureBearing?: number // 画像の撮影方位(compass_angle)
  matchDistanceMeters?: number // フレームと画像の距離
}

// 同一ソースが連続する再生区間
interface PlaybackSegment {
  source: SourceKind
  startFrame: number // inclusive
  endFrame: number // inclusive
}

// 1ルート分の再生用データ（処理層の最終成果物）
interface RouteSession {
  plan: RoutePlan
  frames: RouteFrame[]
  bindings: FrameBinding[]
  segments: PlaybackSegment[]
  coverageRatio: number // Mapillaryカバー率(0–1)
}

// 再生状態（状態層）
interface PlaybackState {
  status: "idle" | "building" | "playing" | "paused" | "ended" | "error"
  currentFrame: number
  speed: number // 再生速度倍率
  activeSource: SourceKind
  error?: string
}

// 調整パラメータ
interface CoverageConfig {
  sampleStepMeters: number // サンプリング間隔（例: 25）
  matchRadiusMeters: number // 画像マッチ半径（例: 25, API上限50）
  bboxTileDegrees: number // タイル分割サイズ（例: 0.009, 制約 <0.01）
  preferForwardImages: boolean // 進行方向に近い撮影画像を優先するか
}

// 共有URLにシリアライズする最小パラメータ（geometryは載せない）
interface ShareableRouteParams {
  o: LngLat // 出発地
  d: LngLat // 目的地
  step?: number // sampleStepMeters
  src?: "auto" | "mapillary" | "embed" // ソース方針（既定 auto）
  t?: number // 開始フレーム（ディープリンク）
}
```

### 5.2 Mapillary データとの対応

Graph API / ベクタタイルから取得するフィールドと、本アプリ内モデルの対応:

| Mapillary フィールド | 用途                                     | マッピング先                                      |
| -------------------- | ---------------------------------------- | ------------------------------------------------- |
| `id`                 | 画像ID（MapillaryJS の `moveTo` に使用） | `FrameBinding.mapillaryImageId`                   |
| `geometry`           | 画像の座標（最近傍マッチ用）             | フレームとの距離計算                              |
| `sequence_id`        | 撮影シーケンス（連続再生の単位）         | `FrameBinding.mapillarySequenceId`                |
| `compass_angle`      | 撮影時の方位                             | `FrameBinding.captureBearing`（進行方向フィルタ） |
| `is_pano`            | 360度画像か                              | 表示モード判定                                    |
| `captured_at`        | 撮影日時                                 | クレジット表示・新しい画像優先                    |
| `quality_score`      | 推定画質(0–1)                            | 同一地点で複数候補がある場合の選択                |

### 5.3 状態の持ち方

- **永続化しない**（GitHub Pages・静的、localStorage 非依存でも成立）。1セッション = メモリ上のみ。
- ストアは2系統に分離する。
  - `sessionStore`: `RouteSession`（重い・再生成は明示操作時のみ）
  - `playbackStore`: `PlaybackState`（高頻度更新。`currentFrame` のtickで毎フレーム変化）
- 高頻度更新と重いデータを混ぜないことで、再描画範囲を限定する。
- **URLが唯一の永続境界**: 共有・再現に必要な情報は `ShareableRouteParams` としてURL hashに持つ。アプリ内状態の真実の源（source of truth）は「URL → 再構築」で、内部ストアはその派生物。

---

## 6. 主要処理フロー

### 6.1 ルートセッション構築パイプライン

```
resolveEndpoints → fetchRoute → sampleFrames → fetchCoverage → bindFrames → buildSegments → RouteSession
```

1. **resolveEndpoints**: 地図クリックの座標、またはPhotonの検索結果から origin / destination を確定。
2. **fetchRoute**: ORS / OSRM を呼び、GeoJSON LineString と距離・時間を取得。
3. **sampleFrames**: turf で `sampleStepMeters` 間隔に分割。各点で次点への `bearing` を計算し `RouteFrame[]` を生成。
4. **fetchCoverage**: ルートの外接領域を `bboxTileDegrees`（<0.01°）のタイルに分割し、各タイルで Mapillary 画像点を取得。ローカルに空間インデックス（簡易グリッド or 近傍リスト）を構築。
   - bbox制約（0.01度四方未満）を回避するためのタイル分割が必須。
   - リクエスト数は概ね「ルート長 ÷ 1km」程度に収まる（フレームごとに1リクエストしない）。
5. **bindFrames**: 各 `RouteFrame` に対し、`matchRadiusMeters` 以内で最も近い画像を探索。
   - `preferForwardImages = true` のとき、`compass_angle` が進行方向 `heading` と概ね一致する画像を優先（逆走画像を避ける）。
   - 見つかれば `source = "mapillary"`、無ければ `source = "google_embed"`。
6. **buildSegments**: 連続する同一ソースのフレームをまとめ `PlaybackSegment[]` 化。短すぎる孤立セグメント（例: 1〜2フレームだけ別ソース）は前後に吸収して、ビューア切替の頻発を防ぐ（平滑化）。

### 6.2 再生ループ

- 単一の再生クロック（`setInterval` または `requestAnimationFrame`）が `currentFrame` を `speed` に応じて進める。
- 各tickで現在フレームの `FrameBinding` を参照し、`activeSource` を決定。
  - **mapillary**: MapillaryJS ビューアに対し `viewer.moveTo(imageId)` を発行。トランジションはMapillaryJSが補間する。進行方向に合わせて視点方位（POV bearing）を `heading` 寄りに設定。
  - **google_embed**: Embed iframe の `src` を `location` と `heading` で差し替え。ちらつき低減のためダブルバッファリング（2枚のiframeをクロスフェード）。
- セグメント境界の手前で、次セグメントのビューアを事前準備（Embedなら次地点を裏読み）。
- 地図側は `currentFrame.position` にマーカーを移動、必要に応じてパンする。

### 6.3 エラー・欠落時のハンドリング

| ケース                              | 挙動                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| 経路探索失敗                        | `status = "error"`。再試行を促す（UIは別途）           |
| Mapillary画像取得が一部失敗         | 失敗タイルの区間は google_embed 扱いにフォールバック   |
| Mapillary画像が moveTo に失敗       | そのフレームをスキップ、または google_embed に一時切替 |
| カバレッジ0%（全区間Mapillary無し） | 全区間 google_embed として再生（網羅性で破綻しない）   |

---

## 7. コンポーネント設計

### 7.1 コンポーネントツリー

```
App
├─ RoutePlanner          // 2地点指定（検索/地図クリックの受け口）
├─ MapView               // MapLibre。ルート線・マーカー・(任意)カバレッジ表示
├─ StreetViewPlayer      // activeSource に応じて表示を切替
│   ├─ MapillaryViewer   // MapillaryJS（常時マウント）
│   └─ GoogleEmbedViewer // iframe（ダブルバッファ）
├─ PlaybackControls      // 再生/一時停止/速度/シーク
├─ ShareButton           // 現在のルート/位置を共有URL化してコピー
└─ InstallPrompt         // PWAインストール誘導（beforeinstallprompt）
```

### 7.2 カスタムフック

| フック                          | 責務                                                              |
| ------------------------------- | ----------------------------------------------------------------- |
| `useRoute(origin, dest)`        | 経路探索を実行し `RoutePlan` を返す                               |
| `useRouteSession(plan, config)` | サンプリング〜セグメント化までを実行し `RouteSession` を構築      |
| `usePlayback(session)`          | 再生クロック・`PlaybackState` 管理・各ビューアへの指示            |
| `useGeocode(query)`             | Photon で地点検索                                                 |
| `useUrlState()`                 | URL hash ⇄ `ShareableRouteParams` の双方向同期。起動時の復元      |
| `useShareUrl()`                 | 現在状態から共有URLを生成し、Web Share API / クリップボードで共有 |
| `usePwaInstall()`               | `beforeinstallprompt` 捕捉・インストール状態管理                  |

### 7.3 関心の分離

- **api/**: 外部サービス呼び出し（純粋なfetch関数群、UI非依存）
- **lib/**: 幾何計算・カバレッジ判定・セグメント化（純粋関数、テスト容易）
- **hooks/**: Reactライフサイクルとの接続
- **components/**: 表示。ロジックはフック/libに委譲

---

## 8. 外部API設計

### 8.1 Mapillary

| 項目             | 内容                                                                                |
| ---------------- | ----------------------------------------------------------------------------------- | ---------------- |
| Graph API ルート | `https://graph.mapillary.com`                                                       |
| ベクタタイル     | `https://tiles.mapillary.com/maps/vtp/mly1_public/2/{z}/{x}/{y}?access_token=TOKEN` |
| 画像メタ取得     | `?fields=id,geometry,sequence_id,compass_angle,is_pano,captured_at,quality_score`   |
| 認証             | クライアント用アクセストークン（`MLY                                                | ...`）。露出前提 |
| 制約             | bbox は 0.01度四方未満。広域は Python SDK 相当のタイル分割で対応                    |
| ビューア         | MapillaryJS（`viewer.moveTo(imageId)` で前進ナビ）                                  |
| 義務             | 出典表示（Mapillaryホーム/画像ページへのリンク）必須                                |

### 8.2 Google Maps Embed API（フォールバック）

| 項目           | 内容                                                                              |
| -------------- | --------------------------------------------------------------------------------- |
| エンドポイント | `https://www.google.com/maps/embed/v1/streetview`                                 |
| 主要パラメータ | `key`, `location=lat,lng`, `heading`, `pitch`, `fov`                              |
| 料金           | 無料・無制限                                                                      |
| キー保護       | Embed API のみ有効化した専用キー + HTTPリファラ制限（`https://USER.github.io/*`） |
| 制約           | iframeのため画像有無の取得不可（=カバレッジ判定はMapillary側で行う）              |

### 8.3 経路探索

| 項目           | OpenRouteService（推奨）                                          | OSRM（公開デモ）                                                                            |
| -------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| エンドポイント | `POST https://api.openrouteservice.org/v2/directions/driving-car` | `GET https://router.project-osrm.org/route/v1/driving/{lng,lat;lng,lat}?geometries=geojson` |
| 認証           | 無料キー                                                          | 不要                                                                                        |
| 備考           | 安定。本番寄り                                                    | SLA無し・レート制限あり。試作向け                                                           |

### 8.4 ジオコーディング / タイル

| 用途             | サービス                                                   | 備考     |
| ---------------- | ---------------------------------------------------------- | -------- |
| 地点検索         | Photon `https://photon.komoot.io/api/?q=...`               | キー不要 |
| ベース地図タイル | OpenFreeMap `https://tiles.openfreemap.org/styles/liberty` | キー不要 |

---

## 9. 共有URL設計

### 9.1 方針

再生は `ShareableRouteParams`（出発地・目的地・オプション）から決定的に再構築できる。したがって**共有はURLにこの数点を載せるだけ**で成立し、動画ファイルの書き出しは不要。

- **geometry（経路ポリライン）はURLに載せない**。開いた側が経路探索を再実行して取得する（URLを短く保つ）。
- ルーティング結果はほぼ安定だが、提供側更新で将来わずかに変わり得る。厳密再現が必要になった場合は経由点（waypoints）を追加でURLに載せる拡張余地を残す。

### 9.2 URLフォーマット

静的ホスティング（GitHub Pages）と相性の良い **hash ルーティング**を採用（サーバ側ルーティング不要）。

```
https://USER.github.io/<repo>/#/r?o=35.681,139.767&d=35.658,139.701&step=25&src=auto&t=120
```

| パラメータ | 意味                                  | 既定         |
| ---------- | ------------------------------------- | ------------ |
| `o`        | 出発地 `lat,lng`                      | 必須         |
| `d`        | 目的地 `lat,lng`                      | 必須         |
| `step`     | サンプリング間隔(m)                   | 25           |
| `src`      | ソース方針 `auto`/`mapillary`/`embed` | auto         |
| `t`        | 開始フレーム（ディープリンク）        | 省略時は先頭 |

### 9.3 動作

- **起動時**: `useUrlState` が hash を解析 → `ShareableRouteParams` を復元 → セッション構築パイプラインを実行 → `t` があればそのフレームへシーク。
- **共有時**: `useShareUrl` が現在の出発地・目的地・オプション（必要なら現在フレームを `t` に）からURLを生成。`navigator.share`（対応端末）またはクリップボードコピー。
- **再生中の更新**: 再生位置はURLに毎フレーム書き込まない（履歴汚染を避ける）。共有操作時のみスナップショットとして `t` を埋める。

---

## 10. PWA設計

### 10.1 方針

vite-plugin-pwa（Workbox）で manifest と Service Worker を生成し、インストール可能・スタンドアロン起動・アプリシェルのオフライン化を実現する。
**ただし街路画像・経路探索・地図タイルは通信必須**であり、オフラインで再生はできない。PWA化の主目的は「インストール性とアプリ体験」であって完全オフライン動作ではない、と明確に切り分ける。

### 10.2 Web App Manifest（要点）

| 項目                               | 値 / 注意                                                                |
| ---------------------------------- | ------------------------------------------------------------------------ |
| `name` / `short_name`              | アプリ名                                                                 |
| `start_url` / `scope`              | **GitHub Pages の base（`/<repo>/`）配下に合わせる**（最重要）           |
| `display`                          | `standalone`                                                             |
| `theme_color` / `background_color` | スプラッシュ・ステータスバー用                                           |
| `icons`                            | 192 / 512 px（`maskable` 用も用意）。iOS向けに `apple-touch-icon` も設置 |

### 10.3 Service Worker キャッシュ戦略

| 対象                         | 戦略                             | 備考                                           |
| ---------------------------- | -------------------------------- | ---------------------------------------------- |
| アプリシェル（JS/CSS/HTML）  | Precache                         | ビルド成果物。`autoUpdate` で更新              |
| フォント                     | CacheFirst                       | 期限付き                                       |
| OpenFreeMap タイル           | StaleWhileRevalidate（控えめに） | 提供側の規約・鮮度に配慮。件数・期限を制限     |
| Mapillary画像 / Google Embed | **キャッシュしない**             | 規約・鮮度・容量の観点で不可。常にネットワーク |

### 10.4 GitHub Pages 固有の注意

- HTTPS は `github.io` で満たされる（PWA要件クリア）。
- SW のスコープと `start_url` は **必ず base パス込み**にする（vite-plugin-pwa の `base` 設定で吸収）。
- SPA の `404.html` フォールバックと SW の登録順序が競合しないよう、ナビゲーションフォールバックはアプリシェルへ向ける。
- iOS は PWA 機能が限定的（インストールプロンプト非対応など）。`standalone` 表示と apple-touch-icon で最低限を担保する。

---

## 11. ディレクトリ構成

```
/
├─ index.html
├─ vite.config.ts            # base: '/<repo>/', VitePWA() 設定
├─ package.json
├─ tsconfig.json
├─ .github/workflows/deploy.yml
├─ README.md
├─ public/
│   ├─ icons/                # 192/512/maskable, apple-touch-icon
│   └─ manifest.webmanifest  # （プラグイン生成でも可）
└─ src/
   ├─ main.tsx
   ├─ App.tsx
   ├─ config.ts              # 環境変数・定数（CoverageConfig 既定値）
   ├─ types.ts               # 5章のドメインモデル
   ├─ api/
   │   ├─ routing.ts         # ORS / OSRM
   │   ├─ geocode.ts         # Photon
   │   ├─ mapillary.ts       # Graph API / カバレッジ取得
   │   └─ googleEmbed.ts     # Embed URL ビルダー
   ├─ lib/
   │   ├─ geo.ts             # bearing / distance ヘルパ
   │   ├─ sampleFrames.ts    # turf によるサンプリング
   │   ├─ coverage.ts        # bboxタイル分割・最近傍マッチ・セグメント化
   │   └─ urlState.ts        # ShareableRouteParams ⇄ URL hash
   ├─ hooks/
   │   ├─ useRoute.ts
   │   ├─ useRouteSession.ts
   │   ├─ usePlayback.ts
   │   ├─ useGeocode.ts
   │   ├─ useUrlState.ts
   │   ├─ useShareUrl.ts
   │   └─ usePwaInstall.ts
   ├─ state/
   │   └─ store.ts           # Zustand（sessionStore / playbackStore）
   └─ components/
       ├─ RoutePlanner.tsx
       ├─ MapView.tsx
       ├─ StreetViewPlayer.tsx
       ├─ MapillaryViewer.tsx
       ├─ GoogleEmbedViewer.tsx
       ├─ PlaybackControls.tsx
       ├─ ShareButton.tsx
       └─ InstallPrompt.tsx
```

---

## 12. デプロイ設計

### 12.1 ビルド設定

- `vite.config.ts` に `base: '/<リポジトリ名>/'` を設定（GitHub Pages のサブパス対応）。`VitePWA({ base })` も同じ base に揃える。
- SPAは単一ページ構成を基本とする（多段ルートを使う場合は `404.html` フォールバックを用意）。共有URLは hash 方式のため、404フォールバック問題を避けやすい。

### 12.2 公開フロー（GitHub Actions）

```
push (main) → Actions: install → build（manifest/SW生成含む）→ dist/ を Pages へデプロイ
```

### 12.3 キー管理（静的ホスティングの前提）

| キー               | 露出 | 保護策                                                                          |
| ------------------ | ---- | ------------------------------------------------------------------------------- |
| Google Embed キー  | する | Embed APIのみ有効化 + リファラ制限。Embedは無料・無制限なので課金リスクほぼ無し |
| Mapillary トークン | する | クライアント用トークンであり露出前提。利用規約に沿う                            |
| ORS キー（採用時） | する | リファラ/利用制限。無料枠内運用                                                 |

> ビルド時に GitHub の Secrets を `VITE_*` 環境変数として注入するが、バンドルには必ず残る。保護は「制限」で担保する。

---

## 13. 制約・リスク・留意点

| 項目                    | 内容                                    | 対応                                                                     |
| ----------------------- | --------------------------------------- | ------------------------------------------------------------------------ |
| Mapillaryカバレッジの穴 | クラウドソースのため道により画像が無い  | 非カバー区間はGoogle Embedへ自動フォールバック（網羅性を担保）           |
| 撮影方向の不一致        | 画像が進行方向と逆向きのことがある      | `compass_angle` で進行方向に近い画像を優先                               |
| bbox 0.01度制約         | 広域を一括取得できない                  | ルートをタイル分割して取得                                               |
| 公開デモのレート制限    | OSRM/Photon公開エンドポイントはSLA無し  | 本番はORS無料キー等へ切替可能な構成にしておく                            |
| Embedのコマ送り性質     | iframeは滑らかな動画ではない            | 主体をMapillaryに置き、Embedは欠落区間の補完に限定。ダブルバッファで緩和 |
| 出典表示義務            | Mapillary画像はクレジット必須           | ビューアにクレジット表示を常設                                           |
| キー露出                | 静的配信のため秘匿不可                  | リファラ/API制限で保護（12.3）                                           |
| 動画ファイル書き出し    | 街路画像の録画・再配布は規約リスク大    | 書き出しは行わず、共有URLによる再現で代替                                |
| PWAのオフライン誤解     | 画像/経路は通信必須でオフライン再生不可 | アプリシェルのみオフライン、と仕様・UIで明示                             |
| 共有URLの経路再現性     | 提供側更新で経路がわずかに変わる可能性  | 端点＋オプションで実用上十分。必要時は経由点を追加                       |

---

## 14. 画面設計（画面一覧・遷移）

> 画面の数・役割・遷移・URL対応・各画面の構成領域を定める。**配色やレイアウトの作り込みは §20（ビジュアルデザイン）で行う**。ここは情報設計（IA）とナビゲーションに限定する。

### 14.1 設計方針

- 物理的には単一ページSPAだが、論理的に **2つの主画面（計画 / 再生）＋ 6つのオーバーレイ** で構成する。
- **URL（hash, §9）が画面状態の真実の源**。`route params` の有無で初期表示画面が決まる。
- モバイルファースト。主画面は全画面、補助情報はシート/オーバーレイで重畳する。

### 14.2 画面一覧

**主画面（2）**

| ID  | 画面           | 役割                             | URL                       | 主な構成領域                                                                               |
| --- | -------------- | -------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------ |
| S1  | 計画（Plan）   | 出発地・目的地の指定とルート確定 | `#/`（params無し/不完全） | MapView（操作可）/ RoutePlanner / 再生CTA / InstallPrompt                                  |
| S2  | 再生（Player） | ルートの街路ビュー再生           | `#/r?o=…&d=…`             | StreetViewPlayer / ミニMapView / PlaybackControls / ShareButton / Attribution / 戻る・編集 |

**オーバーレイ（6・主画面に重畳。画面数には数えない）**

| ID  | 名称         | 出る画面 | トリガ               | 構成                                                         |
| --- | ------------ | -------- | -------------------- | ------------------------------------------------------------ |
| O1  | ローディング | S2       | セッション構築中     | LoadingOverlay（BuildPhase / 進捗）                          |
| O2  | エラー       | S1 / S2  | AppErrorKind 発生    | ErrorBanner（致命=ブロック / 非致命=トースト）               |
| O3  | 共有         | S2       | ShareButton          | OS共有シート（navigator.share）or コピー通知                 |
| O4  | 設定         | S1 / S2  | 設定ボタン           | step / src方針 / 既定速度（= `ShareableRouteParams` に対応） |
| O5  | PWA設置      | S1       | beforeinstallprompt  | InstallPrompt（状態は §16D）                                 |
| O6  | オフライン   | 全       | offline かつ通信操作 | アプリ内 OfflineFallback / SWの `offline.html`（§19.2）      |

> **画面数の結論**: 主画面は2。残りはオーバーレイ/シートで、独立画面としては作らない（SPAの単一ページ内で重畳）。

### 14.3 画面遷移

```mermaid
flowchart TD
  L([起動 / URL解析]) -->|route params 無し| S1[S1 計画]
  L -->|route params 有り＝共有URL| O1((O1 ローディング))
  S1 -->|2点確定して再生| O1
  O1 -->|構築成功| S2[S2 再生]
  O1 -->|失敗| O2{{O2 エラー}}
  O2 -->|retry| O1
  O2 -->|2点を変更| S1
  S2 -->|戻る / 編集| S1
  S2 -->|共有| O3[/O3 共有/]
  O3 --> S2
  S1 -.設定.-> O4[/O4 設定/]
  S2 -.設定.-> O4
  O4 -.閉じる.-> S1
  S1 -.設置可.-> O5[/O5 PWA設置/]
  S1 -.オフライン.-> O6[/O6 オフライン/]
  S2 -.オフライン.-> O6
```

- **共有URLからの起動**は `起動 → O1 → S2` の最短経路でディープリンクされる。
- **S2 → S1（編集）**では、現在の出発地・目的地を `RoutePlanner` に復元する。

### 14.4 画面と状態の対応

| 画面/OL         | `PlaybackState.status`（§16A） | 補足                                       |
| --------------- | ------------------------------ | ------------------------------------------ |
| S1 計画         | `idle`                         | 2点確定で `building` へ                    |
| O1 ローディング | `building`                     | `BuildPhase`（§16B）を表示                 |
| S2 再生         | `paused` / `playing` / `ended` | `activeSource`（§16C）がビューアを決定     |
| O2 エラー       | `error`                        | `AppErrorKind` で表示と回復を分岐（§17.2） |

各画面に配置するコンポーネントのPropsは §15、状態遷移は §16 を参照。

### 14.5 ナビゲーション・履歴の扱い

- S1 ↔ S2 は **hashの変化**（`#/` ↔ `#/r?…`）で表現し、ブラウザの戻る/進むに自然対応させる。
- 再生位置 `t` は共有操作時のみURLに書く（毎フレームは書かない＝履歴汚染回避, §9.3）。
- オーバーレイ（O1〜O6）は**履歴に積まない**。モーダル系（O3/O4）はブラウザの戻るで閉じる挙動を付与してよい。

---

## 15. コンポーネント詳細設計（Props）

§5のドメインモデルと§7のフックに整合する形でPropsを定義する。表示専用コンポーネントはロジックを持たず、状態・コールバックを上位から受け取る。

```ts
// ---- 入力 / 地図 ----
interface RoutePlannerProps {
  origin: LngLat | null
  destination: LngLat | null
  onPick: (which: "origin" | "destination", at: LngLat) => void // 地図クリック由来
  onSearch: (which: "origin" | "destination", query: string) => void // Photon検索
  onSubmit: () => void // セッション構築を開始
  disabled?: boolean // building中は無効化
}

interface MapViewProps {
  session: RouteSession | null
  currentFrame: number
  showCoverage?: boolean // Mapillary緑線の重畳
  interactive?: boolean // クリック/ドラッグ許可
  onMapClick?: (at: LngLat) => void
  onSeek?: (frameIndex: number) => void // ルート線クリックでシーク
}

// ---- 街路ビュー ----
interface StreetViewPlayerProps {
  session: RouteSession
  playback: PlaybackState // status / currentFrame / activeSource
  embedApiKey: string
  mapillaryToken: string
  onReady?: (source: SourceKind) => void
  onImageError?: (frameIndex: number) => void // 欠落時のスキップ/切替トリガ
}

interface MapillaryViewerProps {
  // 主体・常時マウント
  accessToken: string
  imageId: string | null // 現フレームの最近傍画像
  bearing: number // 進行方向（POV合わせ）
  active: boolean // 非表示時は描画停止（負荷削減）
  onLoad?: (imageId: string) => void
  onError?: (imageId: string, error: unknown) => void
}

interface GoogleEmbedViewerProps {
  // 補完・iframeダブルバッファ
  apiKey: string
  position: LngLat
  heading: number
  pitch?: number // 既定 0
  fov?: number // 既定 80
  active: boolean
}

// ---- 操作 / 共有 / 設置 ----
interface PlaybackControlsProps {
  status: PlaybackState["status"]
  currentFrame: number
  totalFrames: number
  speed: number
  onPlay: () => void
  onPause: () => void
  onSeek: (frameIndex: number) => void
  onSpeedChange: (speed: number) => void
  disabled?: boolean
}

interface ShareButtonProps {
  params: ShareableRouteParams
  includeCurrentFrame?: boolean // t を付与（ディープリンク）
  onShared?: (url: string, method: "share" | "clipboard") => void
}

interface InstallPromptProps {
  state: PwaInstallState // §16D 参照
  onInstall: () => void
  onDismiss: () => void
}

// ---- 状態系UI（§17）----
type BuildPhase = "geocoding" | "routing" | "sampling" | "coverage" | "binding" | "segmenting"

type AppErrorKind =
  | "geocode_failed"
  | "route_failed"
  | "no_route"
  | "coverage_failed"
  | "no_coverage_no_embed"
  | "image_failed"
  | "offline"
  | "unknown"

interface LoadingOverlayProps {
  phase: BuildPhase
  progress?: number // 0..1（coverage取得など測定可能な段階）
  message?: string
}

interface ErrorBannerProps {
  kind: AppErrorKind
  message: string
  fatal: boolean // true=操作ブロック / false=トースト継続
  onRetry?: () => void
  onDismiss?: () => void
}

interface OfflineFallbackProps {
  onRetry: () => void // 再接続後の再読み込み
}

interface AttributionProps {
  // 出典表示（必須・N-4）
  source: SourceKind
  capturedAt?: string // Mapillary captured_at
  imageId?: string // Mapillary画像ページへのリンク用
}
```

---

## 16. 状態遷移図

> 以降は Mermaid 記法（GitHub等でそのまま図として表示される）。

### 16A. 再生状態（PlaybackState.status）

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> building: submit（2点確定）
  building --> paused: 構築成功（frame=0）
  building --> error: 失敗
  paused --> playing: play
  playing --> paused: pause
  playing --> ended: 末尾到達
  playing --> playing: フレーム前進 / seek
  paused --> paused: seek
  ended --> playing: 先頭から再生
  ended --> paused: seek
  error --> building: retry
  paused --> building: 新ルート
  playing --> building: 新ルート
```

### 16B. セッション構築パイプライン（BuildPhase）

```mermaid
stateDiagram-v2
  [*] --> geocoding
  geocoding --> routing: 座標確定
  routing --> sampling: LineString取得
  sampling --> coverage: RouteFrame[]生成
  coverage --> binding: 画像点を収集
  binding --> segmenting: 各点にソース割当
  segmenting --> ready: PlaybackSegment[]
  ready --> [*]
  geocoding --> failed: geocode_failed
  routing --> failed: route_failed / no_route
  coverage --> binding: coverage_failed（=全Embed扱いで継続・非致命）
  failed --> [*]
```

### 16C. ビューア・ソース切替（再生中）

各フレームの `FrameBinding.source` に従って切り替える。境界の手前で次ビューアを事前準備（プリロード）する。

```mermaid
stateDiagram-v2
  [*] --> mapillary
  mapillary --> mapillary: moveTo（次画像）
  google_embed --> google_embed: iframe差替（次地点）
  mapillary --> google_embed: 次フレームbinding = embed
  google_embed --> mapillary: 次フレームbinding = mapillary
```

### 16D. PWAインストール（PwaInstallState）

```mermaid
stateDiagram-v2
  [*] --> checking
  checking --> unsupported: イベント無し / 既にinstalled
  checking --> installable: beforeinstallprompt 捕捉
  installable --> prompting: ユーザー操作
  prompting --> installed: accepted（appinstalled）
  prompting --> dismissed: dismissed
  dismissed --> installable: 再表示条件を満たす
  installed --> [*]
  unsupported --> [*]
```

```ts
type PwaInstallState =
  | "checking"
  | "unsupported"
  | "installable"
  | "prompting"
  | "installed"
  | "dismissed"
```

### 16E. ネットワーク状態

```mermaid
stateDiagram-v2
  [*] --> online
  online --> offline: offline イベント
  offline --> online: online イベント
  offline --> offline: 通信操作 → OfflineFallback 表示
```

---

## 17. ローディング / エラー / 空状態のUI設計

> ビジュアル（配色・レイアウト）は別途。ここでは「いつ・何を・どの粒度で出すか」の挙動仕様を定める。

### 17.1 ローディング

- **段階表示**: `LoadingOverlay` に `BuildPhase` を表示（geocoding→…→segmenting）。`coverage` は測定可能なため `progress`（取得タイル数/総数）を出す。
- **早期描画**: `routing` 完了時点で地図とルート線を先に表示し、`coverage`/`binding` はサブの進捗インジケータで継続（全画面ブロックしない）。
- **再生中バッファ**: フレーム画像のロードが閾値（例: 300ms）を超えたときのみスピナーを出し、瞬間的なロードではちらつかせない。MapillaryJSは自前のロード表示、Embedはダブルバッファで黒画面を回避。

### 17.2 エラー（種別 → 表示と回復）

| `AppErrorKind`              | 致命 | 表示                                     | 回復操作                 |
| --------------------------- | ---- | ---------------------------------------- | ------------------------ |
| `geocode_failed`            | 非   | トースト「地点が見つかりません」         | 入力し直し               |
| `route_failed` / `no_route` | 致命 | バナー「経路を取得できません」           | retry / 2点を変更        |
| `coverage_failed`           | 非   | トースト（区間は全てEmbed扱いで継続）    | 自動継続                 |
| `no_coverage_no_embed`      | 致命 | バナー「表示できる街路画像がありません」 | Embedキー設定/ルート変更 |
| `image_failed`              | 非   | 無音でスキップ or 一時Embed切替          | 自動                     |
| `offline`                   | 致命 | `OfflineFallback`                        | 再接続→再読み込み        |
| `unknown`                   | 致命 | バナー＋詳細トグル                       | retry                    |

- **致命 vs 非致命**を `ErrorBanner.fatal` で区別。致命は操作ブロック、非致命はトーストで再生継続。

### 17.3 空状態

- ルート未確定: 「出発地と目的地を指定してください」を地図上にプロンプト表示。
- 片方のみ指定: もう一方の指定を促す。

---

## 18. アクセシビリティ設計

| 領域             | 要件                                                                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| キーボード操作   | Space=再生/一時停止、←/→=1フレーム、`[`/`]`=セグメント移動、Home/End=先頭/末尾、+/-=速度。全操作にフォーカスリング                                     |
| セマンティクス   | 操作はネイティブ`button`、シークは`input[type=range]`。`aria-label`は日本語。シークは`aria-valuetext`で位置を言語化（例:「全体の40%、出発から3.2km」） |
| ライブリージョン | `aria-live="polite"`でソース切替や主要マイルストーンを通知（毎フレームは抑制＝スロットリング）                                                         |
| 画像の代替       | パノラマはSRで読めないため、現在地名/座標・走行距離をテキストで併記。地図マーカーにもアクセシブル名                                                    |
| 色依存の回避     | ソース区別（緑=Mapillary/橙=Embed）を色だけに頼らず、凡例ラベルと線種（実線/破線）でも区別                                                             |
| モーション       | `prefers-reduced-motion`時は自動パン・登場アニメを抑制、トランジションを簡素化                                                                         |
| コントラスト     | 画像上の操作・テキストはスクリム（半透明背景）でWCAG AAを確保                                                                                          |
| タッチ目標       | 最小44×44px                                                                                                                                            |
| 出典表示         | `Attribution`はフォーカス可能なリンクとして常設（N-4）                                                                                                 |
| 省データ         | `Save-Data`ヒント時は画質/プリロードを抑制                                                                                                             |

---

## 19. PWAアセット・オフラインフォールバック

### 19.1 アイコン一式（制作済み）

`pwa-assets/` に同梱。ブランド（地味な濃紺背景＋Mapillary緑のルート＋再生バッジ＋目的地ピン）で統一。

| ファイル                         | 用途                 | 備考                                    |
| -------------------------------- | -------------------- | --------------------------------------- |
| `icon.svg`                       | ベクター原本         | 再生成・スケールの基準                  |
| `icons/icon-192.png`             | manifest（any）      | 192×192                                 |
| `icons/icon-512.png`             | manifest（any）      | 512×512                                 |
| `icons/icon-maskable-512.png`    | manifest（maskable） | セーフゾーン余白付き（中央約74%）       |
| `icons/apple-touch-icon-180.png` | iOS                  | 不透明・角丸はOS側                      |
| `icons/favicon-32.png`           | ファビコン           | 32×32                                   |
| `manifest.webmanifest`           | マニフェスト本体     | `start_url`/`scope`は`./`（baseに追従） |

`<head>`への参照例:

```html
<link rel="manifest" href="manifest.webmanifest" />
<link rel="icon" href="icons/favicon-32.png" sizes="32x32" />
<link rel="apple-touch-icon" href="icons/apple-touch-icon-180.png" />
<meta name="theme-color" content="#0e141a" />
```

### 19.2 オフラインフォールバック

`pwa-assets/offline.html` を同梱（制作済み）。Service Workerの**ナビゲーションフォールバック**として登録し、ドキュメント取得がオフラインで失敗した際に表示する。

- 内容: 「オフラインです」＋通信が必要な機能の明示＋利用可否リスト＋再読み込みボタン。`online`イベントでボタンを強調。
- 自己完結（外部依存なし）でブランド配色に統一。
- アプリ内では `OfflineFallback`（§15）が `online/offline` イベントを購読し、再生・構築の通信操作時に同等の案内を出す。

Workbox（vite-plugin-pwa）側の対応:

```ts
// ナビゲーションのオフライン時フォールバック
workbox: {
  navigateFallback: "offline.html",     // baseに追従
  runtimeCaching: [/* fonts: CacheFirst / OpenFreeMap: SWR（控えめ） */]
}
// Mapillary / Google Embed はキャッシュ対象外
```
