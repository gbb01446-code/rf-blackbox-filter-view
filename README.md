# RF Blackbox Filter View

**English version**: https://gbb01446-code.github.io/rf-blackbox-filter-view/index_en.html

Drop a Rotorflight Blackbox log (.BBL) into your browser and see which frequencies your filters actually remove: measured gyro spectra (raw vs filtered) for roll/pitch, with the measured attenuation decomposed into LPF / main-rotor RPM notch / static notch (theory) plus a residual (dynamic notch, tail & motor RPM notches, model error). It also checks whether your logged headspeed scale matches the actual rotor harmonics - a mismatch means your RPM notches are placed off-centre. v0.2: enter your tail gear ratio (optional) to add yaw charts and tail-side RPM notch theory - the ratio is verified against the measured peaks and only applied when it matches. Everything runs locally in the browser; logs are never uploaded. Validated on Rotorflight 4.6 / 4.7 logs (MSH Protos 380, ALZRC R42).

---

# RF Blackbox Filter View

**使う**： https://gbb01446-code.github.io/rf-blackbox-filter-view/index.html

Rotorflight の Blackbox ログ（.BBL）をブラウザにドロップするだけで、フィルターがどの周波数をどれだけ消しているかを、実測スペクトルと理論の内訳で表示するツールです。

**使い方**： `index.html` をブラウザで開き（または GitHub Pages の URL を開き）、.BBL ファイルをドロップするだけ。インストール不要、AI 不要、スクリプト環境不要。

## 何が見えるか

ロール／ピッチそれぞれ2段のグラフ（周波数軸は共通）です。

- **上段：振動の強さ** — ジャイロ生値（フィルター前）と全フィルター通過後（フィルター後）の実測スペクトル。メインローターの倍数ライン（1×〜4×）付き
- **下段：減衰の内訳** — 上段の差（実測の総減衰）を色分け面積で分解します
  - 青：LPF（理論計算）
  - 緑：RPMノッチ・メインローター側（理論計算）
  - 紫：静的ノッチ（理論計算）
  - オレンジ：ダイナミックノッチ＋その他（実測からの残差・推定。テール／モーター側のRPMノッチとモデル誤差を含む）

グラフの下には、実測から自動生成したコメント（所見と「次の一手」）が付きます。例：

- 1× の線の位置とヘッドスピードの照合（回転数の物差しがズレていれば、フィルター変更より先にギア比／ピニオン設定の照合を促します）
- いちばん大きな山の減衰量と判定（十分減衰していれば「変更不要」）
- ロール 1× の残りが突出していれば、フィルターではなく機械側（ブレードのバランス／トラッキング）の点検を提示

## 解析区間の切り出し（自動）

RPMノッチの位置はヘッドスピードで決まるため、バンクを混ぜるとグラフがにじみます。このツールは、モーターON の中で最も多い govRequest（バンク）の区間のうち、ヘッドスピードがバンクの90%以上で安定した区間（離陸〜着陸）を特定し、その真ん中の20秒だけを使います（離着陸の過渡を避けるため）。安定区間が10秒未満・ばらつき過大・バンク未到達（ベンチ/ブレード無しの可能性）のフライトは、グラフは参考表示のみで判定（所見）を出しません。

## 解析のルール

- コメントの数値は、そのログ自身の実測からのみ導きます。実測から量を決められないものは、方向と確認手順だけを示します
- ヘッダーの設定値は「ログ開始時に有効だったプロファイルの申告」として扱います
- 変更は一度に1つだけが前提です。効果の判定には変更前後のログの比較が必要です（このグラフを再生成して比べます）

## 前提と限界

- テール／モーター側のRPMノッチは、ギア比が Blackbox ヘッダーに含まれないため分離できず、オレンジ（残差）に含まれます
- 理論寄与は実測の総減衰で上限を切っています（瞬時値ではノッチ中心は -60 dB 以下まで落ちますが、区間平均の実測ではそこまで見えません）
- フィルター動作レートは 4000 Hz と仮定しています（500 Hz 以下の大きさにはほぼ影響しません）
- ダイナミックノッチは時変のため単一の曲線にはならず、残差として表示します
- 大きなログ（30MB級）ではデコードに十数秒かかります。スマートフォンでは重いため PC 推奨です
- 対応ファームウェアは Rotorflight 4.6 / 4.7 系で検証しています

## 検証について

開発元の実機ログ（MSH Protos 380 / ALZRC R42）で、Python による詳細解析の結果と突き合わせて検証しています。例：Protos では 1× の線が期待位置と一致（比率 0.998〜1.001）、R42 では全倍数が約0.95倍に寄ること（ヘッドスピード表示が実回転数より約5%高い）を検出。

## 関連ツール

- [RF Blackbox First Check](https://github.com/gbb01446-code/rf-blackbox-first-check) — 設定状況・基本解析・安全チェックをまとめる入口版ツール

## クレジットとライセンス

- デコーダーには Rotorflight Blackbox Explorer 本体のパーサー（rotorflight-blackbox release/2.3.0）を使用しています
- 本リポジトリは GPLv3 で公開します（同梱の `LICENSE` を参照）。パーサー部分の著作権は Rotorflight / Blackbox Explorer の開発者に帰属します

## バージョン

v0.6（2026-12-07）— 提案エンジンを追加：残留の内訳（ライン／肩／ノイズフロア）を分類し、実測に基づく変更案（LPF、RPMノッチの Q とタイプ、ダイナミックノッチ数、静的ノッチ）を優先順位と注意事項つきで提示。中心に残るラインにはノッチのダブル化を提案し、プリセット（Low/Medium/High）使用時は「強さを上げる」提案に読み替える分岐を追加（英語版の提案セクションは今後対応）
v0.5.1（2026-12-06）— ギア比照合の修正：正しい比でも「合いません（要確認）」と判定される場合があった問題を修正（混み合った帯域で強い隣のピークに判定が引っ張られる不具合と、推定側と照合側で残差の物差しが揃っていなかった不整合）。照合結果を「一致／このフライトでは確認できず／実測候補と食い違い（要確認）」の3状態に分け、証拠が足りないときは比の誤りと断定しないようにした
v0.5（2026-12-06）— フライトごとのギア比推定候補（テール／モーター、採用したフライト限り有効）と、手入力との2%超の食い違いの警告。複数フライト時の既定を「最後の有効フライト（空中20秒以上）」に変更
v0.4（2026-12-03）— 所見の下にチェックリストを追加（群遅延・フィルター後の床ノイズ・RPMノッチ中心/肩の残差・静的ノッチ・テール/モーターの切り分け等の実測項目に加え、ダイナミックノッチの実配置やサーボの発熱などログでは測れない「実機で確認」項目も道しるべとして列挙）
v0.3（2026-12-03）— モーター比（任意入力・歯数入力可）に対応し、モーター側 RPM ノッチも実測照合のうえ理論に含めるように。比の入力欄に、未入力時はテール／モーター分の減衰がオレンジ（残差）の内数になる旨の但し書きを追加
v0.2.2（2026-12-03）— 離着陸判定＋判定ゲート（不安定なフライトでは所見を出さない）、テール倍数線の色分け、要確認カードの強調、複数フライト時は最長フライトを既定選択
v0.2（2026-12-03）— テールギア比（任意入力・実測照合つき）とヨー軸グラフ
v0.1（2026-12-02）— 初版（試作）。4段グラフ（実測スペクトル＋減衰の内訳）と実測コメントの自動生成
