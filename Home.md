# 俺たちのiOS/Androidネイティブアプリのクロスプラットフォーム開発手法

# Xamarin

C#で書けるので我々的に大本命。

## Xamarin.Forms

iOS/AndroidのネイティブAPIをXamarinが抽象化し、View部分を同じソースコードで書けるようにしたもの。  
iOSとAndroidを同一のC#プロジェクトで作ることができる。  

#### View定義

XML(xaml)もしくはC#コード(Xamarin.Forms独自API)で行える。  
UIパーツ等の見た目上はネイティブアプリと区別がつかないものが作れるが、**抽象化のせいでどちらかのプラットフォームにしかない機能などは使えない。**  
どうしても使いたい場合はUnityのネイティブプラグインよろしく、swiftやJavaを書いてC#から呼び出すことになる。

## Xamarin.iOS/Android (Xamarin Nativeとも呼ばれる)

**iOS/AndroidのネイティブAPIと同じ名前の関数がC#に存在し、呼び出せる。**  
当然、iOS/Androidは別プロジェクトとして作ることになる。  
薄いラッパーと呼ばれていて、各プラットフォームのAPIが増えたらC#側も即座に対応されるので **C#から呼び出せない機能は無い。**

#### View定義

- iOS: Storyboard, xib, C#コード(UIKitのラッパー)
- Android: axml, C#コード(AndroidのUIクラスのラッパー)

XCodeやAndroidStudioのGUIエディターを使ってStoryboard/xib/axmlを作ることも可能。

# 結論

Xamarin.iOS/Androidを使う。  
Clean Architecture+Rxの設計でDomainとViewを分離し、Domain層を共通プロジェクトとする。  

View定義は各プラットフォームプロジェクトのC#コードで行う。  
**GUIエディターは実験や見た目のテスト用に使うだけにして、本制作はコードで行う。**  
XDやZeplinから色やフォントの抽象化支援が来るのでこれは使っていきたいところ。共通プロジェクトに色定義の定数クラスが置かれるイメージ。