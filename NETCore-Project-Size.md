# NET CoreフレームワークとGitHub
プロジェクトの大きさについて

`dotnet pack`コマンドでAssembly.Name.nupkg作成するとパッケージ単位が大きくなる。

- Repository
 - src Code
 - test Code

※特にcorefxなど大きいプロダクトになると、名称空間の範囲でパッケージ化になる。  
　Issue情報が複雑になる。QA管理、ルートの検索性を考えるとリポジトリ単位が良さそう。

- Repository
 - Document

- Repository
 - Homepage(gp-page)
