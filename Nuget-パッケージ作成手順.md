
### パッケージ対象の EXE ファイルの署名

Visual Studio 2022 フォルダの中にある「Visual Studio 2022 Developer Command Prompt」で コマンドプロンプトを開く

signtool sign コマンドで 下記の DLL を電子署名する。

```
ListContents\bin\Release\netcoreapp2.0\DotNetZip.dll
Zip\bin\Release\DotNetZip.dll
```

### nuget パッケージの作成

nuget.exe は 別途ダウンロードして PATH の通った場所に置いておく。

```
nuget.exe pack DotNetZip.1.16.1.nupkg
```

### 作成した nuget パッケージの電子署名

```
nuget sign DotNetZip.1.16.1.nupkg -Timestamper http://timestamp.comodoca.com/rfc3161 -CertificateFingerprint 「証明書のフィンガプリント」
```

### nuget パッケージを github の パッケージに登録する。

https://github.com/settings/tokens 
のページへ行き `write:packages` 権限を持った `personal access token (classic)` を発行する。

```
dotnet nuget add source --username kkato233 --password 「上記で発行したパスワード」 --store-password-in-clear-text --name github_kkato233 "https://nuget.pkg.github.com/kkato233/index.json"
```
github nuget パッケージライブラリに公開

```
dotnet nuget push "DotNetZip.1.16.1.nupkg"  --api-key 「上記で発行したパスワード」 --source "github_kkato233"
```

[パッケージセッティング](https://github.com/users/kkato233/packages/nuget/DotNetZip/settings) の 下の方にある
「Danger Zone」 の中の「Change package visibility」をクリックして 「Public」に変更する。

これで、他の github ユーザも このパッケージを nuget 経由で ダウンロードする事ができる。

