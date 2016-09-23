BMI (Body Mass Index) を計算するためのツールです。  
データ バインディングおよび MVVM パターンを学習するためのチュートリアルです。

### プロジェクト構成
- [BmiWpf1](https://github.com/sakapon/Tutorials-2016/tree/master/XAML/Bmi/BmiWpf1)
 - MV パターン
- [BmiWpf2](https://github.com/sakapon/Tutorials-2016/tree/master/XAML/Bmi/BmiWpf2)
 - MVVM パターン

### 実装手順
MVVM パターンの場合 (BmiWpf2) のみ記述します。  
XAML の編集には Blend を使います。

1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. NuGet パッケージ マネージャーで [ReactiveProperty](https://www.nuget.org/packages/ReactiveProperty/) をインストールします。

1. Model となる [Body.cs](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Bmi/BmiWpf2/Body.cs) を実装します。

1. ViewModel となる [MainViewModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Bmi/BmiWpf2/MainViewModel.cs) を実装します。

1. View となる [MainWindow.xaml](https://github.com/sakapon/Tutorials-2016/blob/master/XAML/Bmi/BmiWpf2/MainWindow.xaml) を実装します。  
最初に、`Window.DataContext` に MainViewModel のインスタンスを設定します。これによりデータ バインディングができるようになります。

![BMI](https://github.com/sakapon/Tutorials-2016/blob/master/Images/XAML/BmiWpf.gif)
