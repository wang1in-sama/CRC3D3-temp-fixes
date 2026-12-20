# CRC3D3 Temp Fixes

Unofficial BepInEx plugins for **CRC 3D 3** that work around two bugs which are **still present in game version Ver.1.4.6** (and were already present in Ver.1.1.0).

- These are client-side workarounds. **No game files are modified**; removing the DLLs restores vanilla behaviour.
- Requires **BepInEx 5.4.x (x64)**. Copy the DLLs into `CRC 3D 3/BepInEx/plugins/` and start the game.
- Only the compiled DLLs are distributed here. No game assets are included.
- Unofficial, fan-made patches. Use at your own risk.

| File | Version | Fixes |
|---|---|---|
| `CRC3D3.VoiceBankFix.dll` | 1.4.0 | Corrupted response-voice bank in one action loop (C03 personality) |
| `CRC3D3.HalfUndressFix.dll` | 1.1.0 | "Half undress" button ignores swimsuit / slip slots and pants-shift (swimsuit bottom / pants) |

Checksums: [`SHA256SUMS.txt`](SHA256SUMS.txt)

---

## English

### CRC3D3.VoiceBankFix

**Problem.** For the C03 personality ("Egao"), one of the five skill-state voice banks used by the fellatio action loop (`c3_rr_00020e`, the "skilled" variant) was shipped with dialogue lines instead of the intended moan bank. The loop therefore keeps playing spoken dialogue instead of the voice clips, and the repeated slot makes the same line come back over and over.

The original clips were not deleted: they are still in `voice.arc` as unreferenced files **`C03_00425` – `C03_00459`** (35 clips, 14–19 s each, valid Ogg Opus). The script reference was simply overwritten.

**Fix.** The plugin detects the corrupted bank at runtime, maps its 35 loop slots (`L0`–`L34`) to `C03_00425`–`C03_00459`, and rewrites the corresponding subtitle text to the matching moan text from the intact sibling bank (`c3_rr_00020d`). If detection or audio probing fails, it falls back to playing the intact sibling bank. Other personalities and the legitimate dialogue bank (`c3_sa_00017e`) are left untouched.

Config: `BepInEx/config/crc3d3.voicebankfix.cfg` — `Enabled`, `VerboseLog`.

### CRC3D3.HalfUndressFix

**Problem.** In the night-mode undressing panel, the "half undress" button (`UndressPanelController.OnUnbuttonedButtonClick`) only processes a hard-coded slot list (`wear, onepiece, outerwear, skirt, bra, panz`) and only applies the `はだけ` (hadake) resource. Clothing that uses the `mizugi` (one-piece swimsuit), `mizugi_top` (swimsuit top) or `slip` slots is therefore never half-undressed — the button appears to do nothing for those items, even though their menus do define the half-undress resource. In addition, `mizugi_buttom` (swimsuit bottom) and `panz` (pants) items define the `パンツずらし` (pants-shift) resource instead of `はだけ`, so the button has no effect on them either.

**Fix.** The plugin handles `wear, onepiece, outerwear, mizugi_top, mizugi, bra, slip, skirt` with `はだけ`, and `panz` plus `mizugi_buttom` with `パンツずらし` (falling back to `はだけ` if an item only defines that). It keeps the original toggle behaviour (click again to restore) and refreshes the maid model and the button state afterwards.

Config: `BepInEx/config/crc3d3.halfundressfix.cfg` — `Enabled`, `VerboseLog`.

### Notes

Both bugs are still present in the official Ver.1.4.6 build. Once the developer fixes them upstream, these plugins can simply be deleted.

---

## 日本語

### CRC3D3.VoiceBankFix

**症状.** 性格「みんなを幸せにする 笑顔メイド」(C03)のフェラチオ行為ループで使われる技巧状態ボイスバンクのうち、「得意」に相当する `c3_rr_00020e` が、本来の喘ぎ音声ではなく台詞データとして収録されています。そのためループ中に音声ではなく台詞が再生され、同じスロットが繰り返し選ばれることで同じ台詞が何度も戻ってきます。

本来の音声は削除されておらず、`voice.arc` 内に**未参照ファイル `C03_00425` – `C03_00459`**(35 件、各 14〜19 秒、正常な Ogg Opus)として残っています。スクリプト側の参照だけが上書きされています。

**修正内容.** 実行時に破損バンクを検出し、ループ用 35 スロット(`L0`–`L34`)を `C03_00425`–`C03_00459` に割り当て、字幕も正常な姉妹バンク(`c3_rr_00020d`)の同じスロットの喘ぎテキストへ差し替えます。検出や音声の存在確認に失敗した場合は、正常な姉妹バンクの再生にフォールバックします。他の性格や、正規の台詞バンク(`c3_sa_00017e`)には影響しません。

設定: `BepInEx/config/crc3d3.voicebankfix.cfg` — `Enabled`、`VerboseLog`。

### CRC3D3.HalfUndressFix

**症状.** 夜伽モードの脱衣パネルで「半脱」ボタン(`UndressPanelController.OnUnbuttonedButtonClick`)が処理するスロットが `wear, onepiece, outerwear, skirt, bra, panz` に固定され、しかも `はだけ` リソースしか適用されません。そのため `mizugi`(ワンピース水着)、`mizugi_top`(水着上)、`slip`(スリップ)を使う衣装は半脱状態にならず、ボタンを押しても反応しないように見えます(各メニュー側には半脱リソースが定義されています)。さらに、`mizugi_buttom`(水着下)と `panz`(パンツ)の衣装は `はだけ` ではなく `パンツずらし` リソースを定義しているため、こちらもボタンの効果がありません。

**修正内容.** `wear, onepiece, outerwear, mizugi_top, mizugi, bra, slip, skirt` は `はだけ`、`panz` と `mizugi_buttom` は `パンツずらし` で処理します(`はだけ` しか定義していない衣装は `はだけ` にフォールバック)。元のトグル動作(再クリックで復帰)を維持したうえで、モデルとボタン表示を更新します。

設定: `BepInEx/config/crc3d3.halfundressfix.cfg` — `Enabled`、`VerboseLog`。

### 補足

いずれの不具合も、公式の Ver.1.4.6 時点で未修正です。開発元が修正した後は、これらのプラグインは削除して構いません。

---

## 中文

### CRC3D3.VoiceBankFix

**问题.** 「みんなを幸せにする 笑顔メイド」（C03）在口交行为循环中使用的五个技巧状态语音库之一 `c3_rr_00020e`（对应「得意」状态）被打包成了台词数据，而不是原本的拟声库。因此循环中播放的是说话台词而不是语音，并且由于同一槽位被反复命中，同一句台词会不断重复。

原始音频并未被删除，仍以**未被引用的文件 `C03_00425` – `C03_00459`**（35 个，每个 14〜19 秒，合法 Ogg Opus）保留在 `voice.arc` 中，只是脚本引用被覆盖了。

**修复内容.** 运行时检测受损库，把 35 个循环槽位（`L0`–`L34`）映射到 `C03_00425`–`C03_00459`，同时把字幕替换为完好姊妹库（`c3_rr_00020d`）同槽位的拟声文本。若检测或音频探测失败，则回退为播放完好的姊妹库。不影响其他性格，也不影响合法的台词库（`c3_sa_00017e`）。

配置：`BepInEx/config/crc3d3.voicebankfix.cfg` — `Enabled`、`VerboseLog`。

### CRC3D3.HalfUndressFix

**问题.** 夜伽模式的脱衣面板中，「半脱」按钮（`UndressPanelController.OnUnbuttonedButtonClick`）只处理一份写死的槽位列表（`wear, onepiece, outerwear, skirt, bra, panz`），而且只应用 `はだけ` 资源。因此使用 `mizugi`（连体泳衣）、`mizugi_top`（泳衣上装）、`slip`（衬裙）槽位的衣装无法进入半脱状态，按钮看上去没有反应（这些衣装的菜单本身是定义了半脱资源的）。此外，`mizugi_buttom`（水着下，泳衣下装）与 `panz`（パンツ，内裤）衣装定义的是 `パンツずらし`（内裤拨开）资源而不是 `はだけ`，同样不会响应原版按钮。

**修复内容.** `wear, onepiece, outerwear, mizugi_top, mizugi, bra, slip, skirt` 使用 `はだけ`，`panz` 与 `mizugi_buttom` 使用 `パンツずらし`（若衣装只定义了 `はだけ` 则退回 `はだけ`）。保留原有的切换语义（再次点击恢复），并在处理后刷新模型与按钮状态。

配置：`BepInEx/config/crc3d3.halfundressfix.cfg` — `Enabled`、`VerboseLog`。

### 说明

以上两个问题在官方 Ver.1.4.6 中均仍未修复。官方修复后可自行删除这些插件。
