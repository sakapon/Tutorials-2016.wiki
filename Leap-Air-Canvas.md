領域 z < 0 における指先の軌跡を描画します。

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. NuGet パッケージ マネージャーで [Monsoon.Reactive.Leap2](https://www.nuget.org/packages/Monsoon.Reactive.Leap2/) をインストールします。

1. [AppModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/AirCanvasLeap/AppModel.cs) を追加して実装します。  
指先の座標を追跡します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/AirCanvasLeap/MainWindow.xaml) を実装します。  
InkCanvas コントロールを配置するだけです。

1. [MainWindow.xaml.cs](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/AirCanvasLeap/MainWindow.xaml.cs) を実装します。  
InkCanvas コントロールに軌跡を描画します。  
データ バインディングを利用できないため、コード ビハインドを使用します。

![Air Canvas](https://github.com/sakapon/Tutorials-2016/blob/master/Images/Leap-v2/AirCanvasLeap.gif)
