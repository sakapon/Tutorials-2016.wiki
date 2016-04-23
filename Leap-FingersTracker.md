指先の位置を追跡して表示するサンプルです。

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
  [WPF アプリケーション] を選択します。

1. [Leap Motion のセットアップ](http://sakapon.wordpress.com/2014/09/30/leapmotion-setup/)を参考に、3 つの DLL への参照を追加します。

1. NuGet の [KLibrary.ComponentModel](https://www.nuget.org/packages/KLibrary.ComponentModel/) をインストールします。

1. [FrameListener.cs](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial02/FingersTracker/FrameListener.cs) を追加して実装します。  
  FrameListener クラスは、コールバック方式を実現するための Listener の実装です。

1. [AppModel.cs](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial02/FingersTracker/AppModel.cs) を追加して実装します。  
  指先の座標を追跡します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial02/FingersTracker/MainWindow.xaml) を実装します。  
  指先の座標を表示するには、ItemsControl コントロールを利用します。
