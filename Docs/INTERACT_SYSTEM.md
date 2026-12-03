# Interactシステム設計

この文書は、ワールド上のインタラクトからインベントリ内の並べ替え・合成までの処理を、現在のC#実装に基づいて説明します。Unity Editorでの動作確認ではなく、ソースコードとScriptableObject設定から整理した内容です。

## 1. 構成と責務

| 要素 | 責務 |
| --- | --- |
| [`IInteract`](../Assets/Scripts/Interact/Interact.cs) | 利用可能状態、実行、前提イベントの確認を定義するインターフェース。 |
| `Interact` | ワールド上のインタラクト共通処理。条件確認、取得済み状態、表示、取得後の振る舞い、状態復元を担当する抽象`MonoBehaviour`。 |
| [`InteractData`](../Assets/Scripts/Interact/InteractData.cs) | アイテムの表示情報、会話データ、再利用可否、取得後の表示制御、合成レシピ参照を持つ基底ScriptableObject。 |
| [`InteractArrangementData`](../Assets/Scripts/Interact/InteractArrangementData.cs) | 並べ替え／合成に必要な要素、正解位置、完成品、消費モードを持つデータ。UIやインベントリの動作自体は持たない。 |
| [`SearchInteractObjects`](../Assets/Scripts/Player/SearchInteractObjects.cs) | プレイヤー周辺の候補検出、前提条件による絞り込み、インタラクトマーク表示、入力イベントの処理。 |
| [`Inventory`](../Assets/Scripts/Inventory/Inventory.cs) | `InteractData`アセットをキーとして所持数を管理する。実データは`GameSession`に置かれ、シーン遷移後も維持される。 |
| [`ArrangementUIPanel`](../Assets/Scripts/UI/Arrangement/ArrangementUIPanel.cs) | レシピ検証、要素と配置先の選択、完成判定、素材消費、完成品の付与を行う。 |
| [`InteractStateStore`](../Assets/Scripts/Interact/InteractStateStore.cs) | ワールド上の`Interact`の取得・イベント完了・非アクティブ状態をシーン遷移中に保持する。 |

`InteractArrangementData`は`InteractData`を継承しますが、`Interact`コンポーネントの派生クラスではありません。ワールド上で拾う／調べる処理と、インベントリで使用するレシピデータは別の責務です。

## 2. ワールド上のインタラクト処理

### 2.1 対象の検出

1. `SearchInteractObjects.Start()`は同じGameObject上の`Collider2D`を取得します。存在しない場合はエラーを出してコンポーネントを無効にします。
2. 検索フィルターは`Interactable`レイヤーかつTriggerのColliderを対象にします。
3. 毎フレーム検索Colliderと重なるColliderを調べ、Colliderと同じGameObjectにある`IInteract`を候補として取得します。
4. `IsAvailable`がfalse、または`TryCompleteRequired()`がfalseの対象は候補から除外します。
5. 条件を満たす候補があると、入力状態が`None`、`Inventory`、`CharacterInfo`の場合にインタラクトマークを表示します。

`closestInteract`という変数名ですが、距離を計算して最も近い対象を選ぶ処理ではありません。Overlap結果の候補を使い、現在の候補が範囲内に残っていればそれを維持します。そうでなければOverlap結果の先頭の適格候補を使います。

### 2.2 入力と実行条件

`PlayerInputController`は通常状態でEまたはSpaceを受け取ると、`OnInputEKeyPressed`を通知します。`SearchInteractObjects`はこの通知を購読して対象を調べます。会話中や部屋移動画面中は同じ入力が画面操作に使われるため、インタラクト処理を行いません。

通知時の処理は次のとおりです。

1. すでに`Interact`状態なら、現在の候補とマークを消して操作を終了します。
2. それ以外は候補を再検索し、前提イベントがすべて完了しているか確認します。
3. 条件を満たす対象の`TryInteract(out InteractData)`を呼びます。
4. 成功した場合はマークを消し、候補参照をクリアします。

`TryCompleteRequired()`は、`requiredEvents`がnullまたは空ならtrueを返します。配列がある場合はすべてのイベントの`IsEventCompleted`がtrueである必要があります。`isAllCompleteTest`がtrueの場合は、テスト用に前提条件を常に通過します。

候補マークの表示条件は`IsAvailable`と`TryCompleteRequired()`です。派生クラスで`CanInteract()`だけを追加条件にしても、検索側はその条件を確認しません。実行時には`TryInteract()`内で確認されるため、必要ならマーク表示と実行条件の両方を設計してください。

### 2.3 `Interact.TryInteract()`の共通処理

標準実装は次の順で進みます。

1. `CanInteract()`を確認する。派生クラスはここで独自条件を追加できます。
2. 取得済みなら失敗する。`IsAvailable`も同じ取得済みフラグを参照します。
3. Timelineなどの`Movie`状態なら警告を出し、失敗する。
4. 進行中の操作をキャンセルする。
5. `InteractData.IsReusable`がfalseなら取得済みフラグを立てる。trueなら再実行可能なままです。
6. `IsDisabledAfterInteract`がtrueなら、設定された追加オブジェクトと自身の`SpriteRenderer`／`Collider2D`を無効にします。GameObject自体を非アクティブにする処理ではありません。
7. `IsShowPanel`がtrueなら、取得パネルを表示し、同じ`InteractData`をインベントリに1個追加します。
8. 入力状態を`Interact`にして、派生クラスの`AcquireItem()`を呼びます。

会話やミッション完了などの固有処理は共通処理に含まれません。派生クラスが`AcquireItem()`から`StartTalk()`などを開始し、適切な時点で`IsEventCompleted`を更新します。`StartTalk()`は抽象メソッドですが、基底クラスが自動で呼ぶものではありません。

### 2.4 シーン遷移をまたぐ状態

各`Interact`は`Start()`時に`Initialize()`を呼び、その後に保存状態を復元します。状態キーはシーン名と、ルートから対象までの各Transform名・Sibling Indexを連結して作られます。

シーン破棄時には次の値を`InteractStateStore`に保存します。

- アイテム取得済みか
- イベント完了済みか
- GameObjectが非アクティブか

復元時は取得済み・イベント完了状態を戻し、取得済みかつ`IsDisabledAfterInteract`の場合はSpriteRendererとColliderを再度無効にします。派生クラスの`OnStateRestored()`を呼んだ後、保存時に非アクティブであれば（`ShouldRestoreDeactivatedState`がtrueの場合）GameObjectも非アクティブにします。

これは`GameSession`内の実行時メモリーでの保持であり、アプリ再起動後まで残るセーブデータではありません。オブジェクト名、階層、Sibling Indexを変更すると状態キーも変わり、以前の状態と一致しなくなる場合があります。

## 3. Arrangementのデータモデル

`InteractArrangementData`は、UIが参照するレシピと判定条件をScriptableObjectとして表します。

| フィールド | 用途 |
| --- | --- |
| `Elements` | 2～5要素。各要素は`CorrectPosition`（正解位置）と`Ingredient`（要素のアイテムデータ）を持つ。 |
| `RequireOrder` | trueなら各要素を正しい位置に置く必要がある。falseなら全枠を埋めれば順序を問わない。 |
| `CompletedItem` | 成功時にインベントリへ追加するアイテム。必須。 |
| `UseIngredients` | trueなら各Elementの`Ingredient`を消費する。falseならレシピ自身を消費する。 |
| 基底`InteractData`の`IsShowUseButton` | レシピ自身をインベントリから使用する場合に「使用」ボタンを表示する設定。 |
| 基底`InteractData`の`ArrangementRecipe` | 素材アイテムから開くレシピへの参照。合成モードでは各素材が同じレシピを参照する。 |

### 3.1 データ検証

`TryValidate()`は`ArrangementUIPanel.Show()`から呼ばれ、次を検査します。

- `Elements`が2～5個である。
- `CompletedItem`が設定されている。
- `UseIngredients`がtrueなら、各Elementの`Ingredient`が設定されている。
- `UseIngredients`がtrueなら、各Ingredientの`ArrangementRecipe`がこのレシピ自身を参照している。
- `RequireOrder`がtrueなら、正解位置が1から要素数までの範囲で重複していない。

`RequireOrder`がfalseの場合、`CorrectPosition`は検査も判定にも使いません。`TryValidate()`はアセット保存時に自動実行される検査ではなく、実行時にパネルを開く際に呼ばれます。失敗時はエラーログを出し、パネルを開きません。

`UseIngredients`がfalseの場合、コード上はElementの`Ingredient`がnullでも`TryValidate()`を通ります。しかしUIは要素のスプライトを`Ingredient.Sprite`から取得するため、実際に使う全Elementに表示用のIngredientを割り当ててください。このモードではそれらのIngredientを消費しません。

同じIngredientを複数Elementに設定することは可能です。合成モードではElementごとに1個必要になり、同じデータを2要素に設定した場合は所持数が2個必要です。

## 4. インベントリからレシピを使う流れ

### 4.1 レシピ画面を開く

1. `InventoryUIPanel`が`Inventory`の所持データを表示します。所持アイテムのアイコンを押すと`IconClickedUIPanel`が詳細を表示します。
2. 詳細パネルは、選択アイテムの`IsShowUseButton`がtrue、または`ArrangementRecipe`が設定済みの場合に「使用」ボタンを表示します。
3. ボタンを押すと、選択アイテムに`ArrangementRecipe`があればそのレシピを開きます。なければ、選択アイテム自身が`InteractArrangementData`の場合にそのレシピを開きます。
4. `ArrangementUIPanel.Show(recipe, source)`は、レシピの妥当性、sourceの所持、レシピとの関係、UIボタン数を確認します。
   - `UseIngredients == false`: sourceはレシピ自身で、インベントリに所持している必要があります。
   - `UseIngredients == true`: sourceはレシピのIngredientのいずれかで、インベントリに所持している必要があります。
5. 配置状態を初期化し、必要な要素・配置先ボタンだけを表示してギミックUI状態にします。

### 4.2 要素を配置し、完成を判定する

1. 要素ボタンを押して要素を選択します。
2. 空いている配置先ボタンを押すと、その位置に選択要素を置きます。同じ要素は配置後に選択欄から隠れ、埋まった位置は再利用できません。
3. すべての位置が埋まると、`RequireOrder`がtrueの場合は各位置とElementの`CorrectPosition`を比較します。
4. 順番が誤っている場合は配置をリセットします。素材やレシピは消費されず、やり直せます。
5. 正解、または順不同モードで全枠が埋まった場合、必要アイテムをもう一度確認します。
6. `UseIngredients`がtrueなら各ElementのIngredientを1個ずつ消費します。falseならレシピ自身を1個消費します。
7. インベントリを閉じ、完成品の取得パネルを表示して、完成品を1個インベントリに追加します。

要素の表示時と完成直前の所持数確認は`Inventory.GetItemCount()`を使います。素材が必要数に満たない場合は選択欄に表示されず、配置中に所持状況が変わって完成時の再確認に失敗した場合はエラーを出してレシピ画面を閉じます。

戻るボタンではレシピ画面だけを閉じ、配置内容を破棄します。次に開く際は必ず新しい配置状態で始まります。Escapeでは入力コントローラーのキャンセル通知を通して、レシピ画面やインベントリなどの表示を閉じます。

## 5. レシピの設定パターン

### 5.1 所持した1アイテムを並べ替える

破れたメモの例では、`InteractArrangementData`自身がインベントリ内の使用アイテム兼レシピです。

- レシピ自身の`IsShowUseButton`を有効にする。
- `UseIngredients`を無効にし、2～5個のElementに表示用Ingredientを設定する。
- 順序が必要なら`RequireOrder`を有効にし、`CorrectPosition`を1から要素数まで重複なく設定する。
- 完成品を指定する。
- 完成時に消費されるのはElementに並べたIngredientではなく、インベントリ内のレシピ自身1個。

現在の[`InteractTornNotesData.asset`](../Assets/Datas/InteractDatas/Library/InteractTornNotesData.asset)は3要素・順序あり・素材消費なしの設定です。

### 5.2 複数の素材を合成する

ろうそくとランプの例では、各素材から同じレシピを開き、両方を消費して完成品を作ります。

- レシピの`UseIngredients`を有効にする。
- 各Elementの`Ingredient`に必要な素材を指定する。
- 各素材データの`ArrangementRecipe`に同じレシピを設定する。
- 順序を問わない場合は`RequireOrder`を無効にする。順序を問う場合は各Elementの正解位置も設定する。
- `CompletedItem`に完成品を設定する。

現在の[`InteractArrangementData_CandleLamp-Merged.asset`](../Assets/Datas/InteractDatas/Dean'sOfficeScene/InteractArrangementData_CandleLamp-Merged.asset)は順不同・素材消費ありの2要素レシピで、ろうそくとランプの各データから参照されています。

## 6. 似たギミックとの境界

このArrangement UIは、所持アイテムの使用ボタンから開く汎用的な並べ替え／合成機能です。本棚への本の返却は[`ReturnBookshelfUIPanel`](../Assets/Scripts/UI/Bookshelf_ReturnBook/ReturnBookshelfUIPanel.cs)、机の復元は[`ReturnTableUIPanel`](../Assets/Scripts/UI/ReturnTable/ReturnTableUIPanel.cs)がそれぞれ独自の配置状態と成功判定を持ち、`InteractArrangementData`によるレシピ処理とは別系統です。

## 7. 変更・検証時の確認項目

- ワールド対象のColliderが`Interactable`レイヤーにあり、同じGameObjectに`IInteract`実装がある。
- `requiredEvents`、`CanInteract()`、`IsAvailable`の条件が候補マークと実行時の両方で意図どおりか確認する。
- 取得パネル、インベントリ追加、再利用可否、取得後のRenderer／Collider制御を確認する。
- 状態復元を使う場合、階層パスとSibling Indexが安定しているか確認する。
- レシピは要素数・完成品・Ingredientの参照・正解位置を確認し、`TryValidate()`のエラーログが出ない状態にする。
- 順序ありでは正解配置と誤配置、順不同では複数の並べ方を試す。
- 同一素材を複数要素に使う場合、必要個数を用意して不足時の表示・完成判定も確認する。
- 完成時に正しい素材だけが消費され、完成品が1個追加され、取得パネルが表示されることを確認する。
