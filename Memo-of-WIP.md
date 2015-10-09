Memo of WIP
===

## v1.3で変更されている箇所

- __add__ `private _array<string[]>`
- __add__ `private _hasSurrogatePair<boolean>`
- __add__ `public hasSurrogatePair()`
- __add__ `public hasUnpairedSurrogate()`
- __add__ `public removeUnpairedSurrogate()`
- __add__ `public toNarrowSymbol()`
- __add__ `public toWideSymbol()`
- __add__ `private _update()`
- __change__ `concat()` にて `_update()` 処理
- __change__ `replace()` にて `_update()` 処理
- __change__ `slice()` にてサロゲートペアがある場合は一度配列化
- __change__ `substr()` にてサロゲートペアがある場合は一度配列化
- __change__ `substring()` にてサロゲートペアがある場合は一度配列化
- __change__ `size()` にてサロゲートペアがある場合は一度配列化したものの長さを返す
- __remove__ 内部関数 `toRegExp()`
