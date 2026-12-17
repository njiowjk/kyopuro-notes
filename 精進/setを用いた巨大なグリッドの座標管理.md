# ABC436 C - 2x2 Placing｜setを用いた巨大なグリッドの座標管理

## 問題概要

N×Nのグリッドに対して、M回のブロック配置操作を行う。

各操作では、指定された座標を左上とする2×2のブロックを配置する。
ただし、既に配置されたブロックと1マスでも重なる場合は配置しない。

最終的に配置されたブロックの個数を求める。

## 制約

- 2 ≤ N ≤ 10^9
- 1 ≤ M ≤ 2×10^5
- 1 ≤ Ri, Ci ≤ N-1

## 解法

### 1. setによる座標管理

最初は二次元配列を用いて、各マスが使用済みかどうかを
管理しようとした。

```cpp
vector<vector<bool>> visited(n, vector<bool>(n, false));
```

しかし、Nの最大値は10^9なので、最大で10^18個の
マスを管理する必要があり、メモリ制限を超えてしまう。

一方、操作回数Mは最大2×10^5であり、
1回の操作で使用するマスは4個である。

したがって、実際に使用されるマスは最大でも

4M = 8×10^5

個である。

そこで、使用済みのマスの座標だけをsetで管理する。

```cpp
set<pair<int, int>> st;
```

座標をpairとして保存することで、二次元配列を
用意する必要がなくなる。

### 2. 2×2の座標を列挙する

左上の座標を(ci, cj)とすると、
確認する座標は以下の4個である。

- (ci, cj)
- (ci+1, cj)
- (ci, cj+1)
- (ci+1, cj+1)

方向配列を用いて列挙する。

```cpp
int di[] = {1, 0, 1, 0};
int dj[] = {1, 0, 0, 1};

rep(k, 4) {
    int ni = ci + di[k];
    int nj = cj + dj[k];
}
```

### 3. ブロックを配置できるか確認する

setのcontains()を使用して、
4マスの中に使用済みのマスが存在するか確認する。

```cpp
bool flag = true;

rep(k, 4) {
    int ni = ci + di[k];
    int nj = cj + dj[k];

    if (st.contains({ni, nj})) {
        flag = false;
        break;
    }
}

if (!flag) continue;
```

1マスでも使用済みであれば、配置操作を行わない。

### 4. ブロックを配置する

4マスすべてが空いていることを確認できた場合のみ、
各座標をsetに追加する。

```cpp
rep(k, 4) {
    int ni = ci + di[k];
    int nj = cj + dj[k];

    st.insert({ni, nj});
}

ans++;
```

確認処理と追加処理を分けることが重要である。

## コード

```cpp
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll n, m;
    cin >> n >> m;

    vector<pair<int, int>> v(m);
    rep(i, m) {
        cin >> v[i].first >> v[i].second;
    }

    set<pii> st;

    int di[] = {1, 0, 1, 0};
    int dj[] = {1, 0, 0, 1};

    ll ans = 0;

    rep(i, m) {
        ll ci = v[i].first;
        ll cj = v[i].second;

        bool flag = true;

        // 配置できるか確認
        rep(k, 4) {
            int ni = ci + di[k];
            int nj = cj + dj[k];

            if (st.contains({ni, nj})) {
                flag = false;
                break;
            }
        }

        if (!flag) continue;

        // ブロックを配置
        rep(k, 4) {
            int ni = ci + di[k];
            int nj = cj + dj[k];

            st.insert({ni, nj});
        }

        ans++;
    }

    cout << ans << endl;

    return 0;
}
```

## 計算量

### 時間計算量

setに保存する要素数は最大4M個。

- contains()：O(log M)
- insert()：O(log M)
- 1回の操作：O(log M)

M回の操作を行うため、

O(M log M)

### 空間計算量

使用済みのマスは最大4M個であり、
入力の保存にもM個分の領域を使用するため、

O(M)

## 今回の学び

### 巨大なグリッドはsetで管理する

座標の範囲が非常に大きくても、
実際に使用する座標が少ない場合はsetを利用できる。

| データ構造 | 空間計算量 | 存在確認 |
| --- | --- | --- |
| 二次元配列 | O(N²) | O(1) |
| set | O(M) | O(log M) |

グリッド問題だからといって、必ずしも
二次元配列を使用する必要はない。

座標の範囲だけでなく、実際に使用する座標の個数にも注目する。

### setのcontains()

```cpp
set<pii> st;

st.insert({2, 3});

st.contains({2, 3}); // true
st.contains({3, 2}); // false
```

contains()は指定した要素が存在するかをbool型で返す。

C++20以降で使用できる。

以下の書き方でも同様の判定が可能。

```cpp
st.count({2, 3})
st.find({2, 3}) != st.end()
```

### 確認と更新を分ける

複数の条件をすべて満たした場合のみ更新する問題では、
確認しながら更新してはいけない。

今回の場合、途中までマスを使用済みにした後で
重なりが見つかると、不正な配置が残ってしまう。

1. すべての条件を確認する
2. 条件を満たした場合のみ更新する

という順序で処理する。

## 注意点

### 1-indexedと0-indexedを混同しない

元のコードでは1-indexedで座標を管理しているにもかかわらず、
以下の範囲外判定を行っていた。

```cpp
if (ni < 0 || ni >= n ||
    nj < 0 || nj >= n)
    continue;
```

この条件では、座標がNである有効なマスまで
確認対象から除外されてしまう。

1-indexedの場合は以下が正しい。

```cpp
if (ni < 1 || ni > n ||
    nj < 1 || nj > n)
    continue;
```

ただし、今回の問題では制約によってブロックが
グリッドの範囲外に出ないことが保証されている。

したがって、範囲外判定自体が不要である。

## 応用

以下のような問題でもsetによる座標管理が有効。

- 巨大なグリッドの訪問済み管理
- 障害物の座標管理
- ロボットの移動シミュレーション
- 複数の図形の重複判定
- 使用する座標が少ないグリッド問題

特に、N ≤ 10^9、M ≤ 2×10^5のように
座標範囲と操作回数に大きな差がある場合は、
setやmapの利用を検討する。