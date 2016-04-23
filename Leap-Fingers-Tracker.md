指先の位置を追跡して表示します。

### 実装手順
1. [プロジェクトを準備します](wiki/Setup-Leap-Motion)。

1. [FrameListener.cs](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial02/FingersTracker/FrameListener.cs) を追加して実装します。  
  FrameListener クラスは、コールバック方式を実現するための Listener の実装です。

1. [AppModel.cs](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial02/FingersTracker/AppModel.cs) を追加して実装します。  
  指先の座標を追跡します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2014/blob/master/LeapTutorial02/FingersTracker/MainWindow.xaml) を実装します。  
  指先の座標を表示するには、ItemsControl コントロールを利用します。
