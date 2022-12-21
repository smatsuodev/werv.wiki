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
expr = equal
equal = relation equal_seq
equal_seq = "==" relation | "!=" relation
relation = add relation_seq
relation_seq = "<" add | "<=" add | ">" add | ">=" add
add = mul add_seq*
add_seq = "+" mul | "-" mul
mul = unary mul_seq*
mul_seq = "*" unary | "/" unary
unary = "-"? primary
primary = number | ident_expr | str | bool | "(" expr ")"
number = [0-9]*
ident_expr = ident assign_body?
ident = ident_init ident_seq*
assign_body = "=" expr
ident_init = [A-z] | "_"
ident_seq = ident_init | [0-9]
str = '"' str_body* '"'
str_body = (char except double quote and backslash) | str_escape
str_escape = "\" .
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