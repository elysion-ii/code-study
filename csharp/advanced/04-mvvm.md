[← C# 教科書の目次へ戻る](../README.md)

# 発展 04：WPF の画面とロジックを分ける（MVVM の最小形）

> **このページのゴール**: ボタンのクリック処理にすべての処理を書くのをやめ、「見た目（View）」と「状態・動き（ViewModel）」を分けてテストしやすくする最小の形をつかむこと。

---

## 1. 基礎編からの切り替え目安と役割分担（項目別の整理）

| 部品 | 役割 | 基礎編との違い |
|---|---|---|
| **View（`.xaml` / `.xaml.cs`）** | 画面の部品配置と `DataContext = viewModel;` の接続だけ | 計算や保存ロジックを持たない |
| **ViewModel（通常の `.cs`）** | 入力文字列・一覧・状態メッセージを持ち、変化を通知（`INotifyPropertyChanged`）する | 画面を開かなくても単体テストで動かせる |
| **Model（データ・保存）** | 1件のデータ型や保存クラス | 画面の部品名（`TextBox` 等）を一切知らない |

---

## 2. 最小 ViewModel（コンソールやテストからそのまま動かせる形）

```csharp
using System;
using System.Collections.ObjectModel;
using System.ComponentModel;

namespace MyApp
{
    public sealed class BookListViewModel : INotifyPropertyChanged
    {
        private string _titleInput = "";
        private string _statusMessage = "準備完了";

        public event PropertyChangedEventHandler? PropertyChanged;

        public ObservableCollection<string> Items { get; } = new ObservableCollection<string>();

        public string TitleInput
        {
            get { return _titleInput; }
            set
            {
                _titleInput = value;
                Notify(nameof(TitleInput));
            }
        }

        public string StatusMessage
        {
            get { return _statusMessage; }
            private set
            {
                _statusMessage = value;
                Notify(nameof(StatusMessage));
            }
        }

        public void AddBook()
        {
            string trimmed = TitleInput.Trim();
            if (string.IsNullOrEmpty(trimmed))
            {
                StatusMessage = "書名を入力してください";
                return;
            }
            Items.Add(trimmed);
            TitleInput = "";
            StatusMessage = "追加しました（" + Items.Count + "件）";
        }

        private void Notify(string propertyName)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }
    }

    public class Program
    {
        public static void Main(string[] args)
        {
            // 画面（Window）を開かなくても ViewModel だけで動きをテストできる
            BookListViewModel vm = new BookListViewModel();
            vm.TitleInput = "こころ";
            vm.AddBook();
            Console.WriteLine("状態: " + vm.StatusMessage + " / 登録=" + vm.Items[0]);
        }
    }
}
// 出力: 状態: 追加しました（1件） / 登録=こころ
```

- **XAML 側のつなぎ方**: `<TextBox Text="{Binding TitleInput, UpdateSourceTrigger=PropertyChanged}" />` と `<TextBlock Text="{Binding StatusMessage}" />` を書き、`MainWindow` のコンストラクタで `DataContext = new BookListViewModel();` を設定します。

---

次へ → [発展 05：待ち処理の途中キャンセル（`CancellationToken`）](./05-cancellation.md)
