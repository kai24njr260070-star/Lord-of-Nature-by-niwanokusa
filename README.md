# 自然郷 (Scratch 3 → C# → WebGL)

`自然郷 (5).sb3` の内容をビルド時に C# へ変換し、Unity の WebGL ビルドとしてサイトで遊べるようにしたものです。
実行時に Scratch VM でブロックを解釈するのではなく、全てのスクリプトが生成された C# メソッドとして動きます。

- サイト (preview): https://site-jmt5jx-preview.freebuff.site

## 構成

| パス | 内容 |
| --- | --- |
| `自然郷 (5).sb3` | 入力の Scratch 3 プロジェクト |
| `tools/export.mjs` | コスチューム/音を `UnityProject/Assets/Resources/Scratch` に書き出し、プロジェクトデータ (`Sb3Data.g.cs`) を生成 |
| `tools/codegen.mjs` | 10,008 ブロックを C# のスクリプト (`Sb3Scripts.g.cs`、47 個の hat、13 個の独自ブロック) に変換 |
| `tools/package-site.sh` | WebGL ビルドを `site/webgl` にコピー |
| `UnityProject/Assets/Scripts/Sb3/` | ランタイム本体（スプライト、当たり判定、入力、描画） |
| `site/` | 配信用（Worker + マニフェスト + ビルド） |

## 変換と実行

```bash
# 1. アセットとプロジェクトデータを書き出す
node tools/export.mjs "自然郷 (5).sb3" UnityProject

# 2. ブロックを C# に変換する
node tools/codegen.mjs "自然郷 (5).sb3" UnityProject

# 3. テクスチャ設定・シーン作成
/Applications/Unity/Hub/Editor/2022.3.62f2/Unity.app/Contents/MacOS/Unity \
  -batchmode -quit -projectPath "$(pwd)/UnityProject" \
  -executeMethod Sb3.EditorTools.Sb3Setup.Run -logFile /tmp/sb3setup.log

# 4. ヘッドレスで動作確認（任意）
... -executeMethod Sb3.EditorTools.Sb3SmokeTest.Run -logFile /tmp/sb3smoke.log

# 5. WebGL ビルドと配信パッケージ
... -executeMethod Sb3.EditorTools.Sb3Setup.BuildWebGL -logFile /tmp/sb3build.log
bash tools/package-site.sh
```

Unity で開く場合は Unity Hub から `UnityProject` を開き、`Assets/Scenes/Main.unity` を再生します。

## 操作

- 緑の旗（またはヘルパーの Green Flag ボタン）: リセット
- タイトルの START をクリック: 開始
- `w` `a` `s` `d`: 移動、`v`: リペアキット
- マウス: 攻撃

## Scratch との一致

- VM は Scratch と同じ 30 steps/秒（`Application.targetFrameRate = 30`）。フレーム依存のループ（攻撃モーション、生成）も同じ速さになります。
- 位置・サイズ・回転スタイル、ステージ境界のクランプ、`left-right` の反転、吹き出し以外の見た目エフェクト、変数・リストの型変換、比較（数値優先・大文字小文字無視）、乱数・四捨五入・剰余、クローン上限 300、メッセージの待機などを scratch-vm の実装に合わせています。
- コスチュームは `bitmapResolution` を pixels-per-unit として読み込み、SVG はラスタライズして使用します。当たり判定はテクスチャのアルファからマスクを作って行います。

### 未実装・差異

- FISHEYE エフェクト、BRIGHTNESS/COLOR は近似、`say`/`think`（吹き出し）は未実装（プロジェクトでは未使用）。
- 変数モニター、音の待機（`play until done` はクリップ長で待機）、`glide` のイージングは Scratch と同じ線形です。
- ヘルパー UI（Green Flag / Stop All）は 4:3 ステージの外（レターボックス）にだけ描画し、余白が無い場合は表示しません。
- Scratch 版と並べての比較はしていません（WebGL のサイト表示とヘッドレス実行、Play モードの描画キャプチャで確認）。
