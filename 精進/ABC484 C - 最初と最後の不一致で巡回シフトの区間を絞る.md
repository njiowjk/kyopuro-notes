# ABC484 C - Move One Card（不一致の両端と区間の巡回シフト）

## 問題概要

数列 $A$ から要素を一つ抜き、好きな位置へ挿し直す操作を1回行う。結果を $B$ と一致させられるかを判定する。元の位置への挿し直しも可能。$1\le N\le 2\times10^5$、各要素の値は $1$ から $N$。 [AtCoder 公式問題文](https://atcoder.jp/contests/abc484/tasks/abc484_c)

## 解法と実装の要点

要素を右へ移す操作は、移動元から移動先までの区間を1要素ぶん左に巡回シフトすることに相当する。要素を左へ移す操作なら、同じ区間を1要素ぶん右に巡回シフトする。

最初と最後の不一致の添字を $l,r$ とする。操作区間の外は値が変わらないので、変換できるなら、その区間は $[l,r]$ を含む。より広い区間の右シフトで変換できるなら、$l\le i<r$ のすべてで $A_i=B_{i+1}$ が成り立つ。また、移動は値の出現回数を保ち、$[l,r]$ の外は一致する。このため、区間内の対応する要素を取り除くと、残る $A_r$ と $B_l$ も一致する。左シフトも同様に考えられるので、$[l,r]$ の2方向だけを調べればよい。 [AtCoder 公式解説](https://atcoder.jp/contests/abc484/editorial/29001)

| 方向 | 反対端への移動 | 内側の比較（$l\le i<r$） |
| --- | --- | --- |
| 右へ1要素 | $A_r=B_l$ | $A_i=B_{i+1}$ |
| 左へ1要素 | $A_l=B_r$ | $A_{i+1}=B_i$ |

全要素が一致する場合は、抜いた要素を同じ位置に戻せばよい。最初の不一致を探して `l == -1` なら、その場で `Yes` を出力する。

## 自作の解答コード（C++、修正版）

提示コードに、全要素が一致する場合の早期終了を加えた。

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
    ll n;
    cin >> n;
    vl a(n);
    vl b(n);

    rep(i, n) cin >> a[i];
    rep(i, n) cin >> b[i];

    ll l = -1;
    ll r = -1;

    rep(i, n) {
        if (a[i] != b[i]) {
            l = i;
            break;
        }
    }

    if (l == -1) {
        cout << "Yes\n";
        return 0;
    }

    for (int i = n - 1; i >= 0; i--) {
        if (a[i] != b[i]) {
            r = i;
            break;
        }
    }

    bool right = false;
    bool left = false;

    if (a[r] == b[l]) right = true;
    if (a[l] == b[r]) left = true;

    rep(i, r - l) {
        if (a[l + i] != b[l + 1 + i]) {
            right = false;
        } 

        if (a[l + 1 + i] != b[l + i]) {
            left = false;
        }
    }

    if (right || left) cout << "Yes" << endl;
    else cout << "No" << endl;

    return 0;
}
~~~

## アルゴリズム例（区間の巡回シフト）

`std::rotate(first, middle, last)` は、半開区間 `[first, last)` の先頭に `middle` の要素が来るように並べ替える。以下では $0\le l\le r<N$ とし、両端を含む区間 `[l, r]` に対応する `last` は `begin() + r + 1`。左へ1要素移すときは `middle` を `l + 1`、右へ1要素なら `r` に置く。区間の長さが1の場合も同じ呼び出しで扱える。 [STL の rotate](../STL/便利関数.md#rotate)

~~~cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

void print(const vector<int>& values) {
    for (size_t i = 0; i < values.size(); ++i) {
        cout << values[i] << (i + 1 == values.size() ? '\n' : ' ');
    }
}

int main() {
    const vector<int> a = {1, 2, 3, 4, 5};
    const int l = 1;
    const int r = 3;

    vector<int> left = a;
    rotate(left.begin() + l, left.begin() + l + 1, left.begin() + r + 1);
    print(left);  // 1 3 4 2 5

    vector<int> right = a;
    rotate(right.begin() + l, right.begin() + r, right.begin() + r + 1);
    print(right);  // 1 4 2 3 5
}
~~~

## 計算量と注意点

- 時間は $O(N)$。両端の不一致を探し、区間内を一度走査して2方向の条件を比較する。
- メモリは入力の2配列に $O(N)$、判定用の追加メモリは $O(1)$。
- 全一致の入力では `l` と `r` の初期値が `-1` のため、添字に使う前に `Yes` を返す。$N=1$ もこの分岐に入る。
- 不一致区間の中にも一致する箇所があり得る。途中の一致箇所を含めて、ずらした添字の対応を確認する。

## 今回の学びと応用

数列の並び替えでは、不一致の両端から変更の必要な範囲を絞れる。今回のように要素の出現回数が保存されると、一対一の対応を作った後、まだ対応していない値の関係も確認できる。

## 確認状況

- 修正版は C++17 で公式サンプル4件、抜き取りと挿し直しを直接列挙する解法との照合836件、最大サイズの境界ケース3件を確認した。
- 巡回シフトのサンプルは C++17 で左右それぞれの出力を確認した。
- AtCoder の提出結果は未確認。
