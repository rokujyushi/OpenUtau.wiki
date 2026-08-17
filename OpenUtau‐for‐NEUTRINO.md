## OpenUtau-for-NEUTRINO インストール方法

### 1. 必要なもの

#### Windows版

| ファイル | 入手先 |
| --- | --- |
| `OpenUtau-win-x64.zip` | 本リリース（エディタ本体・インストーラー不要） |
| `NEUTRINO_Singer.zip` | [本リリース](https://github.com/rokujyushi/OpenUtau/releases/tag/999.999.999.999.999)（OpenUtau用の歌手ファイル一式。モデル本体は含みません） |
| NEUTRINO – Tau v3.2.2 / Muon v2.7.0（Windows・調声支援ツール同梱版）・モデルファイル | [NEUTRINO公式サイト](https://studio-neutrino.com/downloads/) |

![Windows版のダウンロード](https://github.com/user-attachments/assets/fd1f4724-deb9-430e-b399-3ba37c9abc73)

#### Mac版

| ファイル | 入手先 |
| --- | --- |
| `OpenUtau-osx-arm64.dmg` / `OpenUtau-osx-x64.dmg` | 本リリース（エディタ本体） |
| `NEUTRINO_Singer.zip` | [本リリース](https://github.com/rokujyushi/OpenUtau/releases/tag/999.999.999.999.999)（OpenUtau用の歌手ファイル一式。モデル本体は含みません） |
| NEUTRINO – Tau v3.2.2 / Muon v2.7.0・モデルファイル | [NEUTRINO公式サイト](https://studio-neutrino.com/downloads/) |

![Mac版のダウンロード](https://github.com/user-attachments/assets/28aa37d2-5614-4660-9af4-495429c654dc)

### 2. 本体の展開

**Windows** — ZIPを好きな場所に展開し、`OpenUtau-for-NEUTRINO.exe` を起動します。ポータブル動作で、設定・歌手・依存物はすべてexeと同じフォルダに保存されます。公式版OpenUtauとは実行ファイル名・アプリID・保存先が分離されているので、同時にインストールしても競合しません。

> `C:\Program Files` 配下への展開は避けてください（書き込み権限がないと設定が保存できません）。

**Mac** — DMGを開き、`OpenUtau-for-NEUTRINO.app` をアプリケーションフォルダにコピーします。

> 「アプリが壊れている」と表示される場合は、ターミナルで `xattr -rc /Applications/OpenUtau-for-NEUTRINO.app` を実行してから開き直してください。

### 3. NEUTRINO の配置

`Dependencies` フォルダに、**NEUTRINOフォルダを丸ごと**（`bin`・`settings` を含んだ状態のまま）入れてください。

```
OpenUtau-for-NEUTRINO/
├── OpenUtau-for-NEUTRINO.exe
├── Dependencies/
│   ├── NEUTRINO_v3/          ← v3系（フォルダ名を変更）
│   │   ├── bin/
│   │   └── settings/dic/     ← テーブルファイルの置き場所
│   └── NEUTRINO_v27/         ← v2.7系（フォルダ名を変更）
└── Singers/
    └── <歌手名>/             ← 歌手ファイル + モデルファイル
```

フォルダ名の付け方は3通りです。

| フォルダ名 | 動作 |
| --- | --- |
| `NEUTRINO` | **歌手のバージョン判定を無視して常にこれが使われます。** 1バージョンだけ使うならこれでOK |
| `NEUTRINO_v3` | v3系の歌手を読み込んだときに使われます |
| `NEUTRINO_v27` | v2.7系の歌手を読み込んだときに使われます |

**複数バージョンを併用する場合は `NEUTRINO` という名前を使わないでください。** `Dependencies\NEUTRINO` があると常にそちらが優先され、`_v3` / `_v27` は参照されません。

複数入れても**同時に快適に動かせるのは1バージョンだけ**です。切り替えたときはエディタを再起動してください。

> v2.7系のMuonは、v2.7の最終版でのみ利用できます。

### 4. 歌手のインストール

**3ステップあります。**

1. `NEUTRINO_Singer.zip` を解凍して必要な音源のフォルダを取り出してSingerフォルダまたはユーザーが追加したフォルダにインストールしてください。これに入っているのは、OpenUtauが歌手として認識するために必要なファイル一式（`character.yaml`など）です。
2. **モデルファイルはNEUTRINO公式からダウンロードして、歌手フォルダに追加してください。** 公式NEUTRINOの `model\<歌手名>\` の中身を `Singers\<歌手名>\` 直下にコピーします。OpenUtauは歌手フォルダをそのままモデルディレクトリとしてNEUTRINOに渡すため、モデルが無いと歌手は表示されても合成できません。v2.7系でNSFを使う場合は `vs.bin` / `va.bin` / `ve.bin` が歌手フォルダ直下に必要です。
3. **テーブルファイルの上書き（推奨）** — `NEUTRINO_Singer.zip` にはローマ字入力に対応したテーブルファイルが含まれています。これを `Dependencies\NEUTRINO*\settings\dic\japanese.utf_8.table` に上書きしてください。歌詞の読み取りはこのテーブルを参照するため、上書きしないとローマ字入力が効きません。

使用するNEUTRINOのバージョンは歌手側の `info.toml` の `version` で判定されます（`v2.7…` → `NEUTRINO_v27`、`v3…`（`v3.1` を除く） → `NEUTRINO_v3`）。

### 5. レンダリング速度について

動作はしますが、そのままでは速度に満足できない場合があります。**NEUTRINOサーバの利用を推奨します。**

- **Windows** — NEUTRINOフォルダに `bin\neutrino_client.exe` があれば、自動的にサーバ方式で動作します（`neutrino_server.exe` はOpenUtauが自動起動します）。特別な設定は不要です。
- **macOS / Linux** — NEUTRINOサーバが提供されていないため、Windowsよりレンダリングが遅くなります。ただしM4 Mac miniでは実用的な速度が出ることを確認しています。

技術的な制限：

- NEUTRINOサーバは、**ポートを変えて複数同時に起動することに対応していません。**
- **複数の歌手を同時にレンダリングすると、歌手ごとにモデルの再読み込みが発生するため、サーバ方式でも速度が落ちます。** この場合は、設定の「ミュート中のトラックをレンダリングしない」などを使って、レンダリングするトラックを手動で制御してください。

### 6. 補足

- ログに `Failed to read oudep.yaml in ...\Dependencies\NEUTRINO_v3` と出ますが、手動配置したフォルダに依存パッケージ用マニフェスト（oudep.yaml）が無いだけで、動作に影響はありません。
気になれば同梱の`NEUTRINO_v27\oudep.yaml`,`NEUTRINO_v3\oudep.yaml`ファイルをフォルダに追加してください。
- 使用中にバグを見つけたら、気軽に報告してください。