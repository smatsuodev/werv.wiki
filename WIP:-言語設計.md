# 基本構文
## EBNF
```
program = stmt*
stmt = stmtbody ";"
stmtbody = letstmt | fndefstmt | returnstmt | expr
letstmt = "let" ident "=" expr
fndefstmt = "fn" ident params  "=" expr
params = "(" (ε | ident ("," ident)*) ")"
returnstmt = "return" expr
expr = if | block | bool | equal
if = "if" expr block ("else" if | block)?
block = "{" stmt* block_return? "}"
block_return = expr
bool = bool_unary
bool_unary = "!" bool_unary | bool_primary
bool_primary = "true" | "false" | primary
equal = relational ("==" relational | "!=" relational)?
relational = mod ("<" mod | "<=" mod | ">=" mod | ">" mod)?
mod = add ("%" add)*
add = mul ("+" mul | '-' mul)*
mul = unary ("*" unary | '/' unary)*
unary = "-"? primary
primary = ident args? | number | string | "(" expr ")"
args = "(" (ε | expr ("," expr)*) ")"
```
## ll(1)版
```ebnf
program = stmt*
stmt = let_stmt | return_stmt | expr_stmt
let_stmt = "let" let_ident "=" expr ";"
let_ident = ident ( "(" let_params ")" )?
let_params = ident ( "," ident )*
return_stmt = "return" expr ";"
expr_stmt = expr ";"
expr = if_expr | block_expr | equal
if_expr = "if" expr expr ( "else" expr )
block_expr = "{" stmt* "}"
equal = relation ( "==" relation | "!=" relation )
relation = add ( "<" add | "<=" add | ">" add | ">=" add )
add = mul ( "+" mul | "-" mul )*
mul = unary ( "*" unary | "/" unary )*
unary = "-"? primary
primary = number | ident ( "=" expr | "(" fn_args ")" )? | str | bool | "(" expr ")"
number = [0-9]*
ident = [A-z] | "_" ( [A-z0-9] | "_" )*
fn_args = expr ( "," expr )*
str = '"' ( (char except double quote and backslash) | "\" . ) '"' 
bool = "true" | "false"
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