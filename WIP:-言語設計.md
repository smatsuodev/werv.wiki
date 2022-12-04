# 基本構文
## 変数宣言
```
# 型推論あり
let n = 10;
let str = "hello, world";

# 型明示
let n: i32 = 10;
let str: string = "hello, world";
let id: fn(i32): i32 = (x) => x;
```
## 関数定義
```
# 戻り値と引数を型推論
fn fib(n) = fib(n-1) + fib(n-2);
fn fib(0) = 0; # パターンマッチ
fn fib(1) = 1;

# 型明示
fn id(x: i32): i32 = x

# ジェネリクス
fn add<T>(l: T, r: T) = l + r;
fn sub<T: Sub<T>>(l: T, r: T) = l - r; # 境界明示

# ブロック式と組み合わせ
fn ask_name(): string = {
  print("Your name: ");
  let name = get_line()
};
```