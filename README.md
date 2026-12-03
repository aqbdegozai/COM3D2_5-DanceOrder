# -
ダンス選択補助プラグイン v1.0.0

BepInEx 5 導入済みの Windows 版 COM3D2.5 用です。
ゲーム終了後、ZIP 内の BepInEx フォルダーをゲームのフォルダーに重ねてください。

選曲画面で Shift＋F7、Quest 3 の左コントローラーでは X で開閉します。
曲名・歌手名から選べます。並び順は ID 順または曲名順です。

開閉キーを変更するには、ゲームを一度起動して終了し、
BepInEx/config/local.com3d25.danceorder.cfg の [Controls] で
初期設定は ToggleKey = F7 と RequireShift = true です。
既に ToggleKey を設定済みの場合は、その値が優先されます。
キー単体で開閉する場合は RequireShift = false にしてください。
指定できるキーは F1～F15、A～Z、Alpha0～Alpha9 です。

