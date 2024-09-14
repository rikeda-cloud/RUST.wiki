# 使い方
1. `cargo new PROJECT_NAME` RUSTプロジェクトを作成<br>(`cargo new PROJECT_NAME --lib` ライブラリを作成するプロジェクトを作成)
2. `git init && git add * && git commit -m "[init]"` 最初のコミットを作成
3. `git remote add origin gitのリポジトリURL && git push -u origin master` リポジトリの初期化
4. `cd PROJECT_NAME && cargo run` プロジェクトを開始
5. `cargo check` コンパイルの確認
6. `cargo build` ビルドのみ実行(`cargo build --release` 最適化を行いビルドする)
7. `cargo run` ビルドと実行
8. `cargo test` 記述されたテストの実行
9. `rustc *.rs` コンパイルする

# 命名規則(RUSTは言語レベルで命名規則が指定されている)
1. 定数名はアッパースネークケース
2. 型名はアッパーキャメルケース
3. 変数名やプリミティブ型、フィールド識別子(構造体内のメンバ変数名)はスネークケース

# 基本
* RUSTでは整数と浮動小数点数の四則演算はできない(1 + 0.1)。整数を浮動小数点リテラルに変換すれば可能(1. + 0.1)
* `let val = 1;`や`let val; val = 1;`で宣言・初期化する
* `let val = 1; val = 2`;はコンパイルエラーになる。`let mut val = 1; val = 2;`ならコンパイル可能
* mutableで宣言した変数を変更しない場合にwarningを出す
* エラーやワーニングを制御可能
```
#[deny(unused_mut)]
#[warning(unused_mut)]
#[allow(unused_mut)]
```
* 変数名をアンダーバー始まりにするとunused_variablies警告が出ない
* 変数名をアンダーバーのみにするとその変数を評価した場合にコンパイルエラーとなる
* `1 == true` のような型の異なる比較はコンパイルエラー
* 変数の初期化後に型の異なる値を代入するとコンパイルエラー(回避策として、同じ変数名で宣言し直す(シャドーイングという))
```
let mut a = 1; // 整数型、mutable
a = 2;
// a = 3.33 コンパイルエラー
let a = 3.33; //　浮動小数型、immutable
```
* RUSTでは標準ライブラリはインクルードせずに使用可能
```
let s = "abc";
print!("len({}) = {}", s, str::len(s)); // プロシージャ形式
print!("len({}) = {}", s, s.len()); // オブジェクト指向形式
```
* 無限ループはwhile文ではなく、loop文で記述する
* for文は下記のような記法となる。また、右に指定した範囲を含む・含まないを制御できる
```
for i in 1..5 {print!("{}", i);} // 1,2,3,4
for i in 1..=5 {print!("{}", i);} // 1,2,3,4,5
```
* for文に評価式を指定する場合の挙動(for文の上限・下限を評価、ループの実行回数はこの評価された値に依存する)
```
let mut limit = 4;
// 1 ~ 6
for i in 1..limit + 2 {
    print!("({},{})", i, limit); // "(1,4)(2,3)(3,2)(4,1)(5,0)"
    limit -= 1;
}
print!("{}", limit); // "-1"
```
* 変数のアドレスを表示
```
let b1 = true;
let b2 = true;
let b3 = true;
print!("{:p} {:p} {:p}", &b1, &b2, &b3);
```

## メモリ割り当て
* 静的割り当て・・・staticキーワードを使用。変数の型の指定が必須。値の変更不可
* スタック割り当て・・・letキーワードを使用。数MB程度。プリミティブ型や配列などのコンパイル時にサイズが判明するもののみでベクタのようなものはスタックに割り当てることは不可能
* ヒープ割り当て・・・`Box::new`によって割り当てる。メモリはスコープを抜けた時に自動的に開放される。freeする関数は用意されていない！！

## use
```
use std::mem; // C++のusing std;と同様
use std::mem::*; // ワイルドカードでまとめることも可能
mem::size_of<i8>();
```

## クロージャ
* 型推論可能・１つの式が本体・クロージャ外のスコープの変数にアクセス可能なインライン無名関数
```
let mut ary = [2, 3, 1, 0];
ary.sort_by(|a, b| b.cmp(a)); // |引数, 引数| 式　のような形式で記述する
ary.sort_by(|a: &i8, b: &i8| -> std::cmp::Ordering {b.cmp(a)}); // |引数: 型, 引数: 型| -> 戻り値 {式}　のような形式でもOK
print!("{:?}", ary);
```

## コマンドライン引数
```
fn main() {
    let args: std::env::Args = std::env::args();
    for arg in args {
        print!("[{}]", arg);
    }
    println!();
    for arg in std::env::args() {
        print!("[{}]", arg);
    }
}
```

## exitステータス
```
fn main() {
    std::process::exit(1);
}
```

## 環境変数
```
fn main() {
    for var in std::env::vars() {
        println!("[{}] = [{}]", var.0, var.1);
    }
    println!();

    println!("{:?}", std::env::var("abc"));
    std::env::set_var("abc", "abc");
    println!("{:?}", std::env::var("abc"));

    print!(
        "{}",
        if std::env::var("OK").is_ok() {
            "OK"
        } else {
            "NO"
        }
    );
    std::env::set_var("OK", "OK");
    print!(
        ", {}",
        match std::env::var("OK") {
            Ok(value) => value,
            Err(err) => format!("Error: {}", err),
        }
    );
}
```

## ファイルへの書き込み・読み込み
```
fn main() {
    let filename: String = "data1.txt".to_string();
    write_to_file(&filename, "abc".as_bytes()).unwrap();
    println!("{}", read_from_file(&filename).unwrap());
}

fn write_to_file(filename: &String, data: &[u8]) -> Result<(), std::io::Error> {
    use std::io::Write;
    let mut file = std::fs::File::create(filename).unwrap();
    file.write_all(data)
}

fn read_from_file(filename: &String) -> Result<String, String> {
    use std::io::Read;
    let mut file = std::fs::File::open(filename).unwrap();
    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => Ok(contents),
        Err(_) => Err("Error".to_string()),
    }
}
```