ソート アルゴリズムを可視化します。  
データ バインディング、MVVM パターンおよび非同期処理を学習するためのチュートリアルです。上級者向けです。

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. NuGet パッケージ マネージャーで [ReactiveProperty](https://www.nuget.org/packages/ReactiveProperty/) をインストールします。

1. ソート アルゴリズムとなる [SortHelper.cs](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Sort/SortViewerWpf/SortHelper.cs) を実装します。

1. Model となる [AppModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Sort/SortViewerWpf/AppModel.cs) を実装します。

1. ViewModel となる [MainViewModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Sort/SortViewerWpf/MainViewModel.cs) を実装します。  
ソートをバックグラウンド スレッドで実行し、その経過を定期的に UI に反映させます。

1. View となる [MainWindow.xaml](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Sort/SortViewerWpf/MainWindow.xaml) を実装します。  
最初に、Window.DataContext に MainViewModel のインスタンスを設定します。これによりデータ バインディングができるようになります。

![Sort Viewer](https://github.com/sakapon/Tutorials-2016/blob/master/Images/XAML/SortViewerWpf-300-QM.gif)
