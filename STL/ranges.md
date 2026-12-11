
C++20から導入された、範囲を直接扱う標準ライブラリ。

従来のSTLアルゴリズムと異なり、
begin()・end()を省略してコンテナを直接渡せる。

using namespace std; を前提とする。

## 関数一覧

| 用途 | コード | 計算量 |
|---|---|---|
| ソート | `ranges::sort(a)` | O(N log N) |
| 逆順 | `ranges::reverse(a)` | O(N) |
| 最小値 | `ranges::min(a)` | O(N) |
| 最大値 | `ranges::max(a)` | O(N) |
| 最小・最大値 | `ranges::minmax(a)` | O(N) |
| 最小要素の位置 | `ranges::min_element(a)` | O(N) |
| 最大要素の位置 | `ranges::max_element(a)` | O(N) |
| 検索 | `ranges::find(a, x)` | O(N) |
| 個数 | `ranges::count(a, x)` | O(N) |
| 二分探索 | `ranges::binary_search(a, x)` | O(log N) |
| lower_bound | `ranges::lower_bound(a, x)` | O(log N) |
| upper_bound | `ranges::upper_bound(a, x)` | O(log N) |
| equal_range | `ranges::equal_range(a, x)` | O(log N) |
| ソート済み判定 | `ranges::is_sorted(a)` | O(N) |
| 重複除去 | `ranges::unique(a)` | O(N) |
| 値の埋め込み | `ranges::fill(a, x)` | O(N) |
| 条件付き検索 | `ranges::find_if(a, f)` | O(N) |
| 条件付き個数 | `ranges::count_if(a, f)` | O(N) |
| 条件を1つでも満たす | `ranges::any_of(a, f)` | O(N) |
| 条件をすべて満たす | `ranges::all_of(a, f)` | O(N) |
| 条件を1つも満たさない | `ranges::none_of(a, f)` | O(N) |
| 連続した値の代入 | `ranges::iota(a, x)` | O(N) ※C++23 |

計算量はvectorを使用する場合。

二分探索系の関数はソート済みの配列が前提。

## ソート

### 昇順

```cpp
ranges::sort(a);
```

### 降順

```cpp
ranges::sort(a, greater<>());
```

### 比較関数を指定する

```cpp
ranges::sort(a, [](const auto& x, const auto& y) {
    return x.second < y.second;
});
```

## 射影（projection）

rangesの一部の関数では、
比較や検索の対象となる値を指定できる。

例えばpairの第2要素を基準にソートしたい場合、
比較関数を書かずに第2要素を直接指定できる。

### pairの第1要素でソート

```cpp
vector<pair<int, int>> a;

ranges::sort(a, {}, &pair<int, int>::first);
```

### pairの第2要素でソート

```cpp
ranges::sort(a, {}, &pair<int, int>::second);
```

第2引数の `{}` はデフォルトの昇順比較。

### pairの第2要素で降順ソート

```cpp
ranges::sort(a, greater<>(), &pair<int, int>::second);
```

### ラムダ式による射影

絶対値の昇順にソートする。

```cpp
ranges::sort(a, {}, [](int x) {
    return abs(x);
});
```

元の要素を書き換えるわけではなく、
比較に使用する値だけを指定する。

### 構造体のメンバでソート

```cpp
struct Item {
    int id;
    int cost;
};

vector<Item> a;

ranges::sort(a, {}, &Item::cost);
```

### 複数の条件を使用する

第2要素の昇順、第2要素が同じなら第1要素の降順。

```cpp
ranges::sort(a, [](const auto& x, const auto& y) {
    if (x.second != y.second) {
        return x.second < y.second;
    }
    return x.first > y.first;
});
```

単純な比較なら射影、
複雑な比較なら比較関数を使用する。

## 最小値・最大値

### 値の取得

```cpp
int mn = ranges::min(a);
int mx = ranges::max(a);
```

### 最小値・最大値の同時取得

```cpp
auto [mn, mx] = ranges::minmax(a);
```

値を取得する関数は空でない配列が前提。

### イテレータの取得

```cpp
auto mn = ranges::min_element(a);
auto mx = ranges::max_element(a);
```

### インデックスの取得

```cpp
int min_idx = ranges::min_element(a) - a.begin();
int max_idx = ranges::max_element(a) - a.begin();
```

### 最小・最大インデックスの同時取得

```cpp
auto [mn, mx] = ranges::minmax_element(a);

int min_idx = mn - a.begin();
int max_idx = mx - a.begin();
```

minmax_elementでは、最小値が複数ある場合は最初、
最大値が複数ある場合は最後の位置を返す。

### pairの第2要素が最大の要素

```cpp
auto it = ranges::max_element(a, {}, &pair<int, int>::second);

if (it != a.end()) {
    auto [x, y] = *it;
}
```

計算量：O(N)

## 検索

### 指定した値を検索

```cpp
auto it = ranges::find(a, x);

if (it != a.end()) {
    int idx = it - a.begin();
}
```

存在しない場合はa.end()を返す。

### 存在判定

```cpp
bool ok = ranges::find(a, x) != a.end();
```

### 条件を満たす要素を検索

```cpp
auto it = ranges::find_if(a, [&](int x) {
    return x >= k;
});
```

条件を満たす最初の要素を返す。

### pairの第2要素を検索

```cpp
auto it = ranges::find(a, x, &pair<int, int>::second);
```

第2要素がxである最初のpairを取得する。

計算量：O(N)

## 個数計算

### 指定した値の個数

```cpp
int cnt = ranges::count(a, x);
```

### 条件を満たす要素の個数

```cpp
int cnt = ranges::count_if(a, [&](int x) {
    return x >= k;
});
```

### pairの第2要素による個数計算

```cpp
int cnt = ranges::count(a, x, &pair<int, int>::second);
```

第2要素がxであるpairの個数。

計算量：O(N)

## 条件判定

ラムダ式がtrueを返す要素について判定する。

### any_of

条件を満たす要素が1つでも存在するか。

```cpp
bool ok = ranges::any_of(a, [](int x) {
    return x < 0;
});
```

### all_of

すべての要素が条件を満たすか。

```cpp
bool ok = ranges::all_of(a, [](int x) {
    return x > 0;
});
```

### none_of

条件を満たす要素が1つも存在しないか。

```cpp
bool ok = ranges::none_of(a, [](int x) {
    return x == 0;
});
```

### 外側の変数を使用する

```cpp
bool ok = ranges::all_of(a, [&](int x) {
    return l <= x && x <= r;
});
```

### 空配列の場合

| 関数 | 戻り値 |
|---|---|
| any_of | false |
| all_of | true |
| none_of | true |

計算量：O(N)

途中で結果が確定した場合は走査を終了する。

## 二分探索

ソート済みの配列が前提。

### 存在判定

```cpp
bool ok = ranges::binary_search(a, x);
```

### lower_bound / upper_bound

```cpp
auto left = ranges::lower_bound(a, x);
auto right = ranges::upper_bound(a, x);
```

### インデックスの取得

```cpp
int l = ranges::lower_bound(a, x) - a.begin();
int r = ranges::upper_bound(a, x) - a.begin();
```

| 条件 | インデックス |
|---|---|
| x以上の最小値 | l |
| xより大きい最小値 | r |
| x未満の最大値 | l - 1 |
| x以下の最大値 | r - 1 |

存在しない場合もあるため、参照前に範囲を確認する。

### equal_range

```cpp
auto [l, r] = ranges::equal_range(a, x);

int cnt = r - l;
```

xと等しい要素の範囲を取得する。

### pairの第2要素で二分探索

```cpp
ranges::sort(a, {}, &pair<int, int>::second);

auto it = ranges::lower_bound(
    a, x, {}, &pair<int, int>::second
);
```

第2要素がx以上の最初のpairを取得する。

計算量：O(log N) ※vectorの場合

set・mapではコンテナ自身のメンバ関数を使用する。

## ソート済み判定

### 昇順

```cpp
bool ok = ranges::is_sorted(a);
```

### 降順

```cpp
bool ok = ranges::is_sorted(a, greater<>());
```

### pairの第2要素

```cpp
bool ok = ranges::is_sorted(
    a, {}, &pair<int, int>::second
);
```

等しい値が隣接していてもtrueになる。

計算量：O(N)

## 重複除去

```cpp
ranges::sort(a);

auto ret = ranges::unique(a);
a.erase(ret.begin(), ret.end());
```

ソートと組み合わせることで、
同じ値を1つにまとめられる。

### 構造化束縛を使用する

```cpp
ranges::sort(a);

auto [l, r] = ranges::unique(a);
a.erase(l, r);
```

uniqueは隣接する重複要素をまとめる。

実際にコンテナのサイズを変更するにはeraseが必要。

### 座標圧縮

```cpp
vector<int> b = a;

ranges::sort(b);

auto [l, r] = ranges::unique(b);
b.erase(l, r);

for (auto& x : a) {
    x = ranges::lower_bound(b, x) - b.begin();
}
```

計算量：O(N log N)

## 逆順・循環移動

### 逆順

```cpp
ranges::reverse(a);
```

### 左にk個回転

```cpp
ranges::rotate(a, a.begin() + k);
```

### 右にk個回転

```cpp
ranges::rotate(a, a.end() - k);
```

0 <= k <= N が前提。

計算量：O(N)

## 初期化

### fill

すべての要素を指定した値にする。

```cpp
ranges::fill(a, 0);
```

### 2次元配列

```cpp
for (auto& row : dp) {
    ranges::fill(row, LINF);
}
```

### iota（C++23）

連続した値を代入する。

```cpp
vector<int> a(5);

ranges::iota(a, 0);

// {0, 1, 2, 3, 4}
```

C++23の標準ライブラリで使用できる。
コンパイラ環境によっては未対応の場合がある。

計算量：O(N)

## views

元のコンテナをコピーせず、
別の見方で走査するための仕組み。

元のコンテナ自体は並べ替えられない。

### views::reverse

逆順に走査する。

```cpp
for (int x : a | views::reverse) {
    cout << x << '\n';
}
```

### views::iota

連続する整数を生成する。

```cpp
for (int i : views::iota(0, n)) {
    cout << i << '\n';
}
```

0以上n未満を走査する。

0 <= n が前提。

### 整数の逆順ループ

```cpp
for (int i : views::iota(0, n) | views::reverse) {
    cout << i << '\n';
}
```

n-1から0まで走査する。

### views::filter

条件を満たす要素だけを走査する。

```cpp
for (int x : a | views::filter([](int x) {
    return x % 2 == 0;
})) {
    cout << x << '\n';
}
```

元の配列から要素を削除するわけではない。

### views::transform

変換した値を走査する。

```cpp
for (ll x : a | views::transform([](int x) {
    return 1LL * x * x;
})) {
    cout << x << '\n';
}
```

### views::take

先頭k個の要素を走査する。

```cpp
for (int x : a | views::take(k)) {
    cout << x << '\n';
}
```

### views::drop

先頭k個の要素を飛ばす。

```cpp
for (int x : a | views::drop(k)) {
    cout << x << '\n';
}
```

kは非負とする。

### 部分区間の走査

半開区間[l, r)を走査する。

```cpp
for (int x : a | views::drop(l) | views::take(r - l)) {
    cout << x << '\n';
}
```

0 <= l <= r <= N が前提。

### 複数のviewsを組み合わせる

偶数だけを逆順に走査する。

```cpp
auto v = a
    | views::filter([](int x) {
        return x % 2 == 0;
    })
    | views::reverse;

for (int x : v) {
    cout << x << '\n';
}
```

### vectorへの変換（C++23）

```cpp
auto b = a
    | views::filter([](int x) {
        return x % 2 == 0;
    })
    | ranges::to<vector<int>>();
```

viewsは基本的に遅延評価される。
ranges::toを使用すると実際のコンテナを生成できる。

ranges::toは標準ライブラリの対応状況に注意する。

元のコンテナを参照するviewを使用する場合は、
元のコンテナの寿命やイテレータの無効化に注意する。

## 従来のSTLとの対応

| 従来 | ranges |
|---|---|
| `sort(a.begin(), a.end())` | `ranges::sort(a)` |
| `reverse(a.begin(), a.end())` | `ranges::reverse(a)` |
| `*min_element(a.begin(), a.end())` | `ranges::min(a)` |
| `*max_element(a.begin(), a.end())` | `ranges::max(a)` |
| `find(a.begin(), a.end(), x)` | `ranges::find(a, x)` |
| `count(a.begin(), a.end(), x)` | `ranges::count(a, x)` |
| `lower_bound(a.begin(), a.end(), x)` | `ranges::lower_bound(a, x)` |
| `upper_bound(a.begin(), a.end(), x)` | `ranges::upper_bound(a, x)` |
| `fill(a.begin(), a.end(), x)` | `ranges::fill(a, x)` |

## 注意点

- rangesの関数でも基本的な計算量は変わらない。
- set・mapの検索や二分探索はメンバ関数を優先する。
- ranges::min・max・minmaxは空でない範囲に使用する。
- ranges::uniqueの後はeraseでサイズを変更する。
- 射影は比較や検索に使用する値を指定する。
- viewsは元のコンテナをコピーしたものではない。
- accumulate・partial_sumなどは従来の関数を使用できる。

## 関連

- STL/便利関数
- STL/sort-search
- STL/lower_bound, upper_bound
- STL/ラムダ式
- STL/pair-tuple