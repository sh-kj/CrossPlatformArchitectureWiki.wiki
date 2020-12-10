# 俺たちのClean Architecture

詳細は→みてね
[CleanArchitecture.pdf](https://github.com/sh-kj/CrossPlatformArchitectureWiki/files/5671167/CleanArchitecture.pdf)


# 概念図
![CleanArchitecture 001](https://user-images.githubusercontent.com/1881137/101738764-f8cf1f00-3b09-11eb-867a-555356586b0d.jpeg)

# 実際の運用

プロジェクトはドメインプロジェクト、プラットフォーム(iOS/Android)プロジェクトと分離する。

## ドメインプロジェクト

守備範囲は TopLayer, DomainLayer, ViewModel  
Zeplinが吐き出すスタイルガイドもここで受けたいところ。

## プラットフォームプロジェクト

エントリポイントはここにある。  
守備範囲は PresentationLayer, BaseLayer

