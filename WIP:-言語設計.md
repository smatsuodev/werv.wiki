# 基本構文
## EBNF
```ebnf
program = stmt*
stmt = expr ';'?
expr = let_expr | if_expr | return_expr | assign
let_expr = 'let' (ident | ident '(' ident,* ')') '=' expr
if_expr = 'if' expr expr ('else' expr)?
return_expr = 'return' expr
assign = relation ('=' relation)?
relation = add ('==' add | '!=' add | '<' add | '<=' add | '>' add | '>=' add)*
add = mul ('+' mul | '-' mul)*
mul = index ('*' index | '/' index)*
index = call ('[' expr ']')*
call = unary ('(' expr,* ')')?
unary = '!' unary | '-' primary | '&' unary | '*' unary | primary
primary = '(' expr ')' | block_expr | array | integer | ident | bool
block_expr = '{' stmt* '}'
array = '[' expr,* ']'
integer = [0-9]*
ident = ([a-zA-Z] | '_') ([a-zA-Z0-9] | '_')*
bool = 'true' | 'false'
```
### EBNFに関するメモ
- 繰り返し記号`*`は右再帰でも表現できるが、単純に実装すると再帰関数のネストが深くなってスタックオーバーフローの原因になる。そこで、基本は`*`を使ってループで実装し、どうしても再帰にしたい場合のみ右再帰を使用する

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
fn hello(): string = {
  print("hello");
  return "hello";
};
```