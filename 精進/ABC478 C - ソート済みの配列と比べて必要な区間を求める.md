# ABC478 C - Sort Subarray（不一致の両端からソート区間を決める）

## 問題概要

整数列 $A$ の連続する $K$ 要素を選び、その区間を昇順に並べる操作をちょうど1回行う。結果を全体で昇順にできるか判定する。$1\le K<N\le 2\times10^5$、$1\le A_i\le N$ で、同じ値も現れる。 [AtCoder 公式問題文](https://atcoder.jp/contests/abc478/tasks/abc478_c)

## 解法と実装の要点

$A$ のコピーを全体で昇順にソートし、目標の配列 $B$ を作る。操作で変えられるのは選んだ区間の中だけなので、$A_i\ne B_i$ の位置をすべて含める必要がある。最初と最後の不一致を $l,r$ とすると、必要な区間の幅は $r-l+1$。

反対に、不一致をすべて含む長さ $K$ の区間を選べるなら、その区間の外では $A$ と $B$ が一致する。$A$ と $B$ は全体で各値の出現回数が同じなので、区間内でも各値の出現回数が一致する。区間だけをソートすれば、$B$ の同じ位置と一致する。$[l,r]$ を含む長さ $K$ の区間は、$r-l+1\le K$ なら取れる。 [AtCoder 公式解説](https://atcoder.jp/contests/abc478/editorial/26536?lang=ja)

提示コードは1回の走査で、最初の不一致でだけ `l` を代入し、不一致を見つけるたびに `r` を更新する。全一致なら `l == -1` のままで、どの区間を選んでソートしても昇順が保たれる。

## 自作の解答コード（C++）

~~~cpp
// https://github.com/njiowjk/kyopuro-notes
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

    ll n, k;
    cin >> n >> k;
    vl a(n);
    rep(i, n) cin >> a[i];

    vl b(n);

    rep(i, n) b[i] = a[i];

    sort(all(b));

    ll l = -1;
    ll r = -1;

    rep(i, n) {
        if (a[i] != b[i]) {
            if (l == -1) l = i;
            r = i;
        }
    }

    if (l == -1 || r - l + 1 <= k) {
        cout << "Yes" << endl;
    }
    else {
        cout << "No" << endl;
    }

    return 0;
}
~~~

## アルゴリズム例（長さ K のソート区間を実際に選ぶ）

不一致区間が長さ $K$ に収まる場合、0始まりの開始位置を `min(l, n - k)` にすると、配列の末尾を超えずに必要な範囲を含められる。全一致の場合は末尾の $K$ 要素を選ぶ。次の例では、不一致は添字2〜4にあり、添字1から4要素をソートして `1 2 3 4 5` を得る。 [STL の sort](../STL/sort-search.md#sort)

~~~cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    vector<int> a = {1, 2, 5, 3, 4};
    const int n = 5;
    const int k = 4;
    auto target = a;
    sort(target.begin(), target.end());

    int l = n;
    int r = -1;
    for (int i = 0; i < n; ++i) {
        if (a[i] != target[i]) {
            l = min(l, i);
            r = i;
        }
    }

    if (r != -1 && r - l + 1 > k) {
        cout << "No\n";
        return 0;
    }
    const int start = min(l, n - k);
    sort(a.begin() + start, a.begin() + start + k);

    for (int i = 0; i < n; ++i) {
        cout << a[i] << (i + 1 == n ? '\n' : ' ');
    }
}
~~~

## 計算量と注意点

- 全体をソートする時間は $O(N\log N)$、不一致を探す走査は $O(N)$。追加メモリはコピーの $O(N)$。
- `r - l + 1` は不一致箇所の個数ではなく、不一致の両端を含む区間の長さ。間に一致する位置があっても幅に含める。
- `sort(first, last)` の終端は含まれないので、添字 `start + k` の直前までが対象になる。
- 目標との不一致で変更範囲を絞る考え方は、1要素を抜いて挿し直す問題でも使える。 [ABC484 C の精進ノート](ABC484%20C%20-%20最初と最後の不一致で巡回シフトの区間を絞る.md)

## 確認状況

- 掲載コードと提示コードの全文を照合した。C++17 で公式サンプル3件、すべての長さ $K$ の区間を実際にソートする解法との照合976件、最大サイズの境界ケース4件を確認した。
- アルゴリズム例を実行して、ソート後の出力が `1 2 3 4 5` になることを確認した。
- AtCoder の提出結果は未確認。
