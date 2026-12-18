[← C# 教科書の目次へ戻る](../README.md)

# 基礎 12：画面付きアプリ（WPF）の最小構成

> **このページのゴール**: コンソールアプリと画面付きアプリ（WPF）の一番の違いをつかみ、「入力 → 追加 → 一覧更新 → 非同期保存」が動く最小の画面を作れるようになること。

---

## 1. コンソールと WPF の違い（項目別の対比）

| 項目 | コンソールアプリ | WPF アプリ（Windows デスクトップ） |
|---|---|---|
| **動き方** | `Main` の上から下へ動いて終わる | 画面が開いたまま待ち、**ボタンが押されるたびに**対応メソッドが動く |
| **画面の作り方** | `Console.WriteLine` | `MainWindow.xaml` に部品を並べ、`MainWindow.xaml.cs` に処理を書く |
| **一覧の入れ物** | `List<T>` | `ObservableCollection<T>`（追加・削除すると画面が自動で描き換わる） |
| **作成コマンド** | `dotnet new console -n MyApp` | `dotnet new wpf -n MyWpfApp` |

---

## 2. 最小 WPF アプリ（`MainWindow.xaml` と `MainWindow.xaml.cs`）

### 画面の設計（`MainWindow.xaml`）

```xml
<Window x:Class="MyWpfApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="読書メモ" Width="400" Height="320">
    <StackPanel Margin="12">
        <TextBox x:Name="TitleTextBox" Margin="0,0,0,8" />
        <StackPanel Orientation="Horizontal" Margin="0,0,0,8">
            <Button Content="追加" Click="AddButton_Click" Width="80" Margin="0,0,8,0" />
            <Button Content="保存" Click="SaveButton_Click" Width="80" />
        </StackPanel>
        <ListBox x:Name="BooksListBox" Height="150" Margin="0,0,0,8" />
        <TextBlock x:Name="StatusTextBlock" Text="準備完了" />
    </StackPanel>
</Window>
```

### 画面の裏側の処理（`MainWindow.xaml.cs`）

```csharp
using System;
using System.Collections.ObjectModel;
using System.IO;
using System.Text.Json;
using System.Windows;

namespace MyWpfApp
{
    public partial class MainWindow : Window
    {
        private readonly ObservableCollection<string> _items = new ObservableCollection<string>();
        private readonly string _savePath = Path.Combine(AppContext.BaseDirectory, "books.json");

        public MainWindow()
        {
            InitializeComponent();
            BooksListBox.ItemsSource = _items;
        }

        private void AddButton_Click(object sender, RoutedEventArgs e)
        {
            string title = TitleTextBox.Text.Trim();
            if (string.IsNullOrEmpty(title))
            {
                StatusTextBlock.Text = "書名を入力してください";
                return;
            }
            _items.Add(title);
            TitleTextBox.Text = "";
            StatusTextBlock.Text = "追加しました（合計: " + _items.Count + "件）";
        }

        // ボタンのクリック処理は WPF の都合で async void になるため、必ず中で try / catch する
        private async void SaveButton_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                StatusTextBlock.Text = "保存中...";
                string json = JsonSerializer.Serialize(_items);
                await File.WriteAllTextAsync(_savePath, json);
                StatusTextBlock.Text = "保存しました（" + _items.Count + "件）";
            }
            catch (Exception ex)
            {
                StatusTextBlock.Text = "保存失敗: " + ex.Message;
            }
        }
    }
}
```

- **この WPF アプリで起きること**:
  1. 入力欄に「こころ」を入れて **追加** を押す → 一覧に `こころ` が増え、表示が `追加しました（合計: 1件）` に変わる。
  2. **保存** を押す → 画面が固まらずに `保存中...` → `保存しました（1件）` に変わる。
- **つまずきやすい点**: ボタンのクリック処理で `await` を使うときは、例外を外へ逃がすとアプリごと落ちるため、必ずメソッドの中で `try / catch` します。

---

次へ → [発展 01：書き換えを防ぐ（不変設計）](../advanced/01-immutability.md)
