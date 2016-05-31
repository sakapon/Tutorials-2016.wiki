画像を指でつまんで、移動およびズームします。

### 実装手順
1. [プロジェクトを準備します](Setup-Leap-Motion)。

1. [LeapManager.cs](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/FingersTrackerLeap/LeapManager.cs) を追加します。  
LeapManager クラスにより、各フレームを IObservable\<Frame\> として受け取ることができます。

1. [AppModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/ImagePinchLeap/AppModel.cs) を追加して実装します。  
指先の座標を追跡します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/ImagePinchLeap/MainWindow.xaml) を実装します。  
指先の座標を表示するには、ItemsControl コントロールを利用します。

![Image Pinch](https://github.com/sakapon/Tutorials-2016/blob/master/Images/Leap-v2/ImagePinchLeap.gif)
