# C - Understory｜multisetと範囲削除

## 問題の概要

以下の2種類のクエリを処理する。

- `1 h`：高さ `h` の木を1本追加する。
- `2 h`：高さ `h` 以下の木をすべて削除する。

各クエリを処理した直後の木の本数を出力する。

制約：Q ≤ 3 × 10^5

## 解法方針

`multiset` を利用して木の高さを管理する。

- 要素が常に昇順に管理される。
- 同じ値を複数保持できる。
- 要素の追加・境界探索を O(log N) で行える。
- イテレータを指定して範囲削除ができる。

同じ高さの木が複数存在する可能性があるため、
`set` ではなく `multiset` を使用する。

## 解答コード

```cpp
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll q;
    cin >> q;

    multiset<ll> st;

    rep(i, q) {
        int a;
        ll h;
        cin >> a >> h;

        if (a == 1) {
            st.insert(h);
        } else {
            auto it = st.upper_bound(h);
            st.erase(st.begin(), it);
        }

        cout << st.size() << '\n';
    }

    return 0;
}
```

## multiset

`set` と同様に要素を昇順に管理するが、
重複する値も保持できる。

```cpp
multiset<int> st;

st.insert(3);
st.insert(1);
st.insert(3);

// {1, 3, 3}
```

| 操作 | 計算量 |
|---|---|
| insert(x) | O(log N) |
| lower_bound(x) | O(log N) |
| upper_bound(x) | O(log N) |
| find(x) | O(log N) |
| erase(it) | 償却 O(1) |
| erase(first, last) | O(log N + K) |
| size() | O(1) |

K は削除する要素数。

## upper_bound / lower_bound

```cpp
auto l = st.lower_bound(h);
auto r = st.upper_bound(h);
```

- `lower_bound(h)`：h 以上の最初の要素
- `upper_bound(h)`：h より大きい最初の要素

set・multiset ではメンバ関数を使用する。

```cpp
// O(log N)
auto it = st.upper_bound(h);

// 比較回数は O(log N) だが、
// イテレータの移動に O(N) かかる
auto it = upper_bound(st.begin(), st.end(), h);
```

## イテレータによる範囲削除

```cpp
st.erase(first, last);
```

削除範囲は半開区間 `[first, last)` である。
last が指す要素は削除されない。

今回の問題では、h より大きい最初の要素を取得し、
その直前までの要素をすべて削除する。

```cpp
auto it = st.upper_bound(h);
st.erase(st.begin(), it);
```

### 具体例

```text
st = {1, 3, 5, 5, 7, 9}
h = 5

 1   3   5   5   7   9
 ↑               ↑
begin()          it

 └── 削除範囲 ──┘

削除後：{7, 9}
```

### 条件ごとの範囲削除

```cpp
// x 未満を削除
st.erase(st.begin(), st.lower_bound(x));

// x 以下を削除
st.erase(st.begin(), st.upper_bound(x));

// x 以上を削除
st.erase(st.lower_bound(x), st.end());

// x より大きい要素を削除
st.erase(st.upper_bound(x), st.end());
```

## イテレータとインデックスの違い

vector のイテレータは引き算ができる。

```cpp
int idx = upper_bound(all(v), h) - v.begin();
```

しかし、set・multiset のイテレータは引き算ができない。

```cpp
// コンパイルエラー
int idx = st.upper_bound(h) - st.begin();
```

インデックスに変換する場合は distance() を使用する。

```cpp
int idx = distance(st.begin(), st.upper_bound(h));
```

ただし、set・multiset の distance() は
先頭から順番に要素を数えるため O(N) かかる。

今回の問題ではインデックスに変換する必要はなく、
イテレータをそのまま erase() に渡せばよい。

## multiset の削除時の注意点

```cpp
multiset<int> st = {1, 3, 3, 3, 5};
```

### 指定した値をすべて削除

```cpp
st.erase(3);

// {1, 5}
```

### 指定した値を1個だけ削除

```cpp
auto it = st.find(3);

if (it != st.end()) {
    st.erase(it);
}

// {1, 3, 3, 5}
```

値を渡すか、イテレータを渡すかによって
削除される要素数が異なるので注意する。

## 計算量

### 時間計算量

- 要素の追加：O(log N)
- 境界探索：O(log N)
- 範囲削除：O(log N + K)
- 要素数の取得：O(1)

1回のクエリで大量の要素を削除する可能性があるが、
一度追加された要素は最大1回しか削除されない。

全クエリを通した追加回数は最大 Q 回なので、
削除する要素数の合計も最大 Q 個である。

したがって、全体の時間計算量は

O(Q log Q + Q) = O(Q log Q)

となる。

このように、個々の操作の最悪計算量ではなく、
一連の操作全体の計算量を評価する考え方を
償却解析という。

### 空間計算量

O(Q)

## 今回学んだこと

- 重複する値を管理する場合は multiset を使用する。
- set・multiset ではメンバ関数の二分探索を使用する。
- イテレータは必ずしもインデックスに変換する必要はない。
- erase() にイテレータを渡すことで範囲削除ができる。
- lower_bound と upper_bound を使い分けることで、
  不等号を含む削除条件を簡単に実装できる。
- distance() はデータ構造によって計算量が異なる。
- 大量削除を伴う問題では、全操作を通した削除回数に注目する。

## 今後の問題への応用方針

要素を動的に追加・削除する問題が出たら、
まず set・multiset の利用を検討する。

特に以下の条件がある場合に有効。

- 要素を常にソートされた状態で管理したい。
- ある値以上・以下の要素を探索したい。
- 特定の範囲の要素をまとめて削除したい。
- 最小値・最大値を動的に管理したい。
- ある値に最も近い要素を探索したい。

重複を保持する必要があるかを確認して、
set と multiset を使い分ける。

また、大量の要素を削除する処理があっても、
各要素が何回処理されるかに注目して計算量を評価する。