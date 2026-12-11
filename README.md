# ダンス選択補助

曲名や歌手名からダンスを探せます。Quest 3 のコントローラーにも対応します。

[![最新版](https://img.shields.io/github/v/release/aqbdegozai/COM3D2_5-DanceOrder.svg?label=Latest)](https://github.com/aqbdegozai/COM3D2_5-DanceOrder/releases/latest) [![累計DL](https://img.shields.io/github/downloads/aqbdegozai/COM3D2_5-DanceOrder/total.svg?label=%E7%B4%AF%E8%A8%88DL&color=007ec6)](https://github.com/aqbdegozai/COM3D2_5-DanceOrder/releases)

**必要な環境・ファイル**　Windows 版 COM3D2.5 と BepInEx 5

[![最新版をダウンロード](https://img.shields.io/badge/最新版をダウンロード-238636?style=for-the-badge)](https://github.com/aqbdegozai/COM3D2_5-DanceOrder/releases/latest)　[更新履歴](https://github.com/aqbdegozai/COM3D2_5-DanceOrder/releases)

## 導入方法

配布ページの **Assets** から `COM3D25-DanceOrder-…zip` をダウンロードしてください。

1. ゲームを終了し、ZIP を展開します。
2. 中の `BepInEx` フォルダーを COM3D2.5 のゲームフォルダーに重ねてコピーします。

## 操作方法

選曲画面で **Shift＋F7**、Quest 3 では左コントローラーの **X** で開閉します。曲名・歌手名で絞り込み、ID 順または曲名順に並べ替えられます。

### 開閉キーの変更

ゲームを一度起動して終了し、`BepInEx/config/local.com3d25.danceorder.cfg` の `[Controls]` を編集します。

- 初期値は `ToggleKey = F7` と `RequireShift = true` です。設定済みのキーが優先されます。
- キー単体で開閉する場合は `RequireShift = false` にします。
- 指定できるキーは F1～F15、A～Z、Alpha0～Alpha9 です。

---

[aqbdegozai のプラグイン一覧](https://github.com/aqbdegozai/COM3D2_5_StudioAssist/blob/main/PLUGINS.md)
