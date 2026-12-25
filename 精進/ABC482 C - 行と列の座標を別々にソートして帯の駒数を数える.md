# ABC482 C - Band Count（行と列の座標を分けて二分探索）

## 問題概要

$H$ 行 $W$ 列のグリッド上に $N$ 個の駒がある。行の範囲または列の範囲が指定される $Q$ 個のクエリに対して、その帯に入る駒の個数を答える。$H,W$ は最大 $10^9$、$N,Q$ は最大 $3\times10^5$。駒はクエリ中に移動しない。 [AtCoder 公式問題文](https://atcoder.jp/contests/abc482/tasks/abc482_c)

## 解法と実装の要点

行を指定するクエリでは各駒の行番号だけで判定できる。列を指定する場合も同様なので、駒ごとに行番号を `row` に、列番号を `col` に1個ずつ入れ、別々に昇順でソートする。同じ行や列に複数の駒がある場合も、駒の個数ぶん座標を残す。

閉区間 $[L,R]$ を数えるとき、`lower_bound(L)` は $L$ 以上の最初の位置、`upper_bound(R)` は $R$ を超える最初の位置を返す。その間の要素がちょうど条件を満たすので、右の位置から左の位置を引けばよい。端に等しい座標もすべて数えられ、駒がない区間では両方の位置が一致する。

## 自作の解答コード（C++）

~~~cpp
// https://github.com/toppoun/kyopuro-notes
#include <bits/stdc++.h>
using namespace std;
#ifdef LOCAL
#include <atc/debug.hpp>
#else
#define debug(...) ((void)0)
#endif

// 型エイリアス
using ll = long long;
using vi = vector<int>;
using vl = vector<ll>;
using vvi = vector<vi>;
using vvl = vector<vl>;
using pii = pair<int, int>;

// 定数
const int INF = 1e9;
const ll LINF = 1e18;
const int MOD = 1e9 + 7;
const int MOD2 = 998244353;

// マクロ
#define rep(i, n) for (int i = 0; i < (int)(n); i++)
#define rep2(i, s, n) for (int i = (s); i < (int)(n); i++)
#define all(x) (x).begin(), (x).end()

// 関数
template<class T>
void print_vec(const vector<T>& v) {
    for (int i = 0; i < (int)v.size(); i++) {
        cout << v[i] << (i + 1 == (int)v.size() ? '\n' : ' ');
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    ll h, w, n, q;
    cin >> h >> w >> n >> q;

    vector<ll> row(n);
    vector<ll> col(n);

    rep(i, n) {
        cin >> row[i] >> col[i];
    }

    sort(all(row));
    sort(all(col));

    rep(i, q) {
        ll a, b, c;
        cin >> a >> b >> c;
        if (a == 1) {
            int left = (int)(lower_bound(all(row), b) - row.begin());
            int right = (int)(upper_bound(all(row), c) - row.begin());
            cout << right - left << endl;
        } else {
            int left = (int)(lower_bound(all(col), b) - col.begin());
            int right = (int)(upper_bound(all(col), c) - col.begin());
            cout << right - left << endl;
        }
    }
    return 0;
}
~~~

## アルゴリズム例（上下限の二分探索で閉区間を数える）

`positions` は行番号や列番号の列を表す。`first` は対象の先頭、`last` は対象の直後を指すイテレータ。次の例では、閉区間 $[3,5]$ にある $3,3,5$ の3個を数える。ソート済みなら境界を探す時間は $O(\log N)$。 [STL の lower_bound と upper_bound](../STL/lower_bound,%20upper_bound.md)

~~~cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> positions = {5, 3, 1, 7, 3};
    sort(positions.begin(), positions.end());

    int l = 3;
    int r = 5;
    auto first = lower_bound(positions.begin(), positions.end(), l);
    auto last = upper_bound(positions.begin(), positions.end(), r);
    cout << last - first << '\n';  // 3
}
~~~

## 計算量と注意点

- 2本の座標列をソートするのに $O(N\log N)$、クエリ1件につき二分探索2回で $O(\log N)$。座標の保存に $O(N)$ のメモリを使う。
- `row` と `col` の各要素は駒1個に対応する。座標の重複を除くと、同じ行や列にある別々の駒を数え落とす。
- 探索結果が `end()` でも、その位置を表すイテレータの差は取れる。提示コードの位置と答えは最大 $N\le 3\times 10^5$ なので `int` に収まる。
- 行と列の両方を同時に指定する長方形では、同じ駒が両条件を満たす必要がある。座標の組を保持して範囲を数える。

## 確認状況

- 自作コードとアルゴリズム例を C++17 で検証した。自作コードは公式サンプル2件、全駒を走査する解法との照合120件、最小・最大サイズの境界ケース3件で出力を確認した。
- AtCoder の提出結果は未確認。
