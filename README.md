# Yota-Plugin.3gx
趣味のプラグインです。
基本的に実機で制作しているため、Citra・Azaharなどで動かないコードがあるかもしれません。

※開発にはAIを使用しています

## ダウンロード
[Releases](https://github.com/Yota1430/Yota-Plugin.3gx/releases/latest) から、遊ぶゲームに合った `.3gx` をダウンロードしてください。

| ゲーム（日本版） | ファイル |
|---|---|
| 妖怪ウォッチバスターズ 赤猫団 / 白犬隊 | `YotaPlugin-Busters.3gx` |
| 妖怪ウォッチ2 真打 | `YotaPlugin-Shinuchi.3gx` |
| 妖怪ウォッチ2 元祖 / 本家 | `YotaPlugin-GansoHonke.3gx` |
| 妖怪ウォッチ3 スキヤキ | `YotaPlugin-Sukiyaki.3gx` |
| 妖怪ウォッチ3 スシ / テンプラ | `YotaPlugin-SushiTempura.3gx` |
| 妖怪ウォッチバスターズ2 ソード / マグナム | `YotaPlugin-Busters2.3gx` |
| 上のゲーム以外 | `YotaPlugin-Nocheat.3gx`（チートはなく、ツールだけ） |

## 3gx の配置場所
SD カードの `luma/plugins/` の中に、ゲームのタイトル ID の名前のフォルダを作り、その中に 3gx を入れます。

| ゲーム | 配置場所 |
|---|---|
| バスターズ 赤猫団 | `/luma/plugins/000400000016C700/YotaPlugin-Busters.3gx` |
| バスターズ 白犬隊 | `/luma/plugins/000400000016C600/YotaPlugin-Busters.3gx` |
| 真打 | `/luma/plugins/0004000000155100/YotaPlugin-Shinuchi.3gx` |
| 元祖 | `/luma/plugins/000400000012F900/YotaPlugin-GansoHonke.3gx` |
| 本家 | `/luma/plugins/000400000012F800/YotaPlugin-GansoHonke.3gx` |
| スキヤキ | `/luma/plugins/00040000001AF400/YotaPlugin-Sukiyaki.3gx` |
| スシ | `/luma/plugins/0004000000191000/YotaPlugin-SushiTempura.3gx` |
| テンプラ | `/luma/plugins/0004000000191100/YotaPlugin-SushiTempura.3gx` |
| バスターズ2 ソード | `/luma/plugins/00040000001C9400/YotaPlugin-Busters2.3gx` |
| バスターズ2 マグナム | `/luma/plugins/00040000001C9C00/YotaPlugin-Busters2.3gx` |

フォルダの構成の例（赤猫団と真打の場合）:
```
SD カード
├─ luma
│   └─ plugins
│       ├─ 000400000016C700
│       │   └─ YotaPlugin-Busters.3gx
│       └─ 0004000000155100
│           └─ YotaPlugin-Shinuchi.3gx
└─ YotaFiles   ← 設定・辞書など（プラグインが作ります）
```

### Nocheat（ほかのゲームで使うとき）
`YotaPlugin-Nocheat.3gx` は、次のどちらかに置きます。
- 全部のゲームで使う: 名前を `default.3gx` に変えて `/luma/plugins/default.3gx` に置く
  （タイトルのフォルダに 3gx があるゲームでは、そちらが先に読まれます）
- 1 つのゲームだけで使う: 上と同じように `/luma/plugins/<タイトル ID>/` に置く

[改造版 Luma3DS（MyLuma3DS）](https://github.com/Yota1430/MyLuma3DS/releases/latest) を使っている場合は、`/YotaFiles/YotaPlugin-Nocheat.3gx` に置くだけで、プラグインのない全部のゲームで読まれます。

### 注意
- 1 つのフォルダに `.3gx` を 2 つ以上入れると、起動するたびにどれを使うか選ぶ画面が出ます。
- 違うゲーム用の 3gx が読まれたときは、合う 3gx をダウンロードして切り替えるか聞かれます。
- 一度入れたあとは、新しい版が出るとプラグインの中でアップデートできます。

## 使い方
1. HOME メニューで L + ↓ + SELECT を押して Rosalina メニューを開き、「Plugin Loader」を Enabled にする
2. ゲームを起動する
3. SELECT でプラグインのメニューを開く

## 漢字変換の辞書（JPDict.bin）
キーボードの漢字変換に使う辞書です（約 34MB。なくても、ネット変換などは使えます）。
初めて起動したときにダウンロードするか聞かれます。手で入れるときは、リリースの `JPDict.bin` を `/YotaFiles/JPDict.bin` に置いてください。
