# Section 1: WebAssemblyの実行
## wasmtimeのインストール
WebAssemblyのランタイムとして[wasmtime](https://github.com/bytecodealliance/wasmtime)を使用します。
[README.md](https://github.com/bytecodealliance/wasmtime/blob/main/README.md)に従い、下記のコマンドを実行します。
```sh
curl https://wasmtime.dev/install.sh -sSf | bash
```

## サンプルコードの実行
インストールできたら、次のサンプルコードを `example.wat` というファイル名で保存します。
```wasm
(module
    (func $main (result i32) i32.const 57)
    (export "main" (func $main))
)
```
次のコマンドでサンプルコードを実行します。
```bash
wasmtime run --invoke main a.wat
```
`57` が表示されれば成功です。

※ 実験段階の機能を使用しているので `warning: using `--invoke` with a function that returns values is experimental and may break in the future` というエラーも出ます。