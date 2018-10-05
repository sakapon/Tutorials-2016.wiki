2 本の指でつまんで、画像を移動またはズームします。

### 実装手順
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. NuGet パッケージ マネージャーで [Monsoon.Reactive.Leap2](https://www.nuget.org/packages/Monsoon.Reactive.Leap2/) をインストールします。

1. [AppModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/ImagePinchLeap/AppModel.cs) を追加して実装します。  
指でつまんでいる間はドラッグします。

1. [MainViewModel.cs](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/ImagePinchLeap/MainViewModel.cs) を追加して実装します。  
画面上の変化量を実装します。

1. 画像ファイルをプロジェクトに追加します。

1. [MainWindow.xaml](https://github.com/sakapon/Tutorials-2016/blob/master/Leap-v2/LeapTutorials/ImagePinchLeap/MainWindow.xaml) を実装します。  
RenderTransform プロパティを利用して画像を変化させます。

![Image Pinch](https://github.com/sakapon/Tutorials-2016/blob/master/Images/Leap-v2/ImagePinchLeap.gif)
