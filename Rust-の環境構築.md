# 🟩  Rustのコマンド
### ⭕️ rustup  
これはRust本体のバージョンを変更したりできるコマンドですね。
  
### ⭕️ rustc
Rustコンパイルするためのコマンド。  
Rustはコンパイラ型の言語なので、機械語に翻訳するためのコマンド

### ⭕️ clippy
linter:
コードのいい書き方や誤りを指摘

### ⭕️ rustfmt
コードを整形してくれるformatter

# 🟩  Rustのインストール
１：以下ページ上部のコマンドを、ターミナルに貼り付けて実行する.  
https://www.rust-lang.org/ja/tools/install

２：コマンド実行すると、インストールオプションについて聞かれるので、デフォルトの「１」を入力してEnter

３：実行結果の末尾に、コマンドが表示されるので、zshのコマンドをコピーし実行する

４：ターミナルを終了した後も、パスを通したままとしたいので、以下のコマンドを実行する.  
  　　`echo 'export PATH="$HOME/.cargo/bin:$PATH"'`
  
  
.
# 🟩 開発環境の構築
  
  VSCodeをインストールし、VSCodeから「rust-analyzer」のプラグインをインストールする.  
  
🟧 VisualStudioCodeのダウンロードサイト.  
　　https://code.visualstudio.com/.  
  
🟧 プラグイン.   
![image](https://github.com/user-attachments/assets/aa1fb01d-16ee-43b2-b76b-94ee2409e15a)

  
    
  
.
# 🟩  VSCodeで新規 Rust プロジェクトの作成
前提として、プロジェクトを格納するフォルダーを作成しておく.  
例）Home直下に、「workspace」「src」などのフォルダーを作成する良い

``` 
$ cd
$ mkdir workspace 👈 プロジェクトを格納するフォルダーを作成
$ cd workspace
$ cargo new プロジェクト名　👈 新規プロジェクトの作成
$ code プロジェクト名　👈 VSCodeでプロジェクトを開く
```

  
  
## 🟡「code」コマンドがないエラーが出る場合
```
１：VSCodeを開き、SHIFT + Command + P コマンドパレットを開く
２：「shell command」と入力し、「シェルコマンド：PATH内に'code'コマンドをアンインストールします」を選択
３：PCパスワードを入力し、インストールされました、と表示されれば成功
```


# 🟩  プログラムの実行
  
## 🟡プログラムの実行方法
VSCodeのターミナルより、以下のコマンドで実行できる.  
※通常、Rustを実行するには、コンパイルして実行ファイルに変換した後、実行ファイルを実行コマンドで起動する必要がある.  

`cargo run` により、**コンパイルと実行の２つ**をやってくる。

```
cargo run
```
    
  
.


  
  
## 🟡

 
```rust
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```rust
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```rust
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```rust
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```rust
```
  
    
  
.
# 🟩  

  
  
## 🟡

 
```rust
```
  
    
  
.