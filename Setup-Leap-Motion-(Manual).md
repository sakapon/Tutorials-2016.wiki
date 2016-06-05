.NET で Leap Motion Controller を利用するには、Leap Motion SDK に含まれる 3 つの DLL (Leap.dll、LeapCSharp.dll、LeapCSharp.NET4.0.dll) が必要です。  
あらかじめこれらのパスを確認しておきます。  
なお、v1 と v2 では手順は変わりません。

### セットアップ手順 (方法 1)
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. NuGet パッケージ マネージャーで [ReactiveProperty](https://www.nuget.org/packages/ReactiveProperty/) をインストールします。

1. プロジェクトの参照に LeapCSharp.NET4.0.dll を追加します。

1. プロジェクトを右クリックして [追加] – [既存の項目] を選択し、Leap.dll および LeapCSharp.dll をリンクとして追加します。

1. Leap.dll および LeapCSharp.dll のプロパティで、[出力ディレクトリにコピー] を [新しい場合はコピーする] に設定します。

### セットアップ手順 (方法 2)
1. Visual Studio で新しいプロジェクトを作成します。  
[WPF アプリケーション] を選択します。

1. NuGet パッケージ マネージャーで [ReactiveProperty](https://www.nuget.org/packages/ReactiveProperty/) をインストールします。

1. プロジェクトの参照に LeapCSharp.NET4.0.dll を追加します。

1. プロジェクトのプロパティを開いて、  
[ビルド イベント] - [ビルド後イベントのコマンド ライン] に次のコマンドを設定します。  
これで、ビルド時に DLL が bin にコピーされるようになります。

```
copy "$(ProjectDir)..\..\..\Lib\Leap 2.3.1\Leap.dll" "$(TargetDir)"
copy "$(ProjectDir)..\..\..\Lib\Leap 2.3.1\LeapCSharp.dll" "$(TargetDir)"
```

#### 参照
- [Leap Motion のセットアップ](https://sakapon.wordpress.com/2014/09/30/leapmotion-setup/)
- [Leap Motion v2 のセットアップ](https://sakapon.wordpress.com/2016/04/19/leapmotion-v2-setup/)
