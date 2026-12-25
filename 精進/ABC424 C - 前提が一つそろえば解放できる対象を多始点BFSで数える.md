# ABC424 C - New Skill Acquired（前提条件から解放先への多始点 BFS）

## 問題概要

スキル $i$ に対して、前提スキルの組 $(A_i,B_i)$ が与えられる。$(0,0)$ は初期習得済みを表す。それ以外のスキルは前提のどちらか一方を習得すると解放される。初期習得済みも含めて、最終的に習得できる個数を求める。

$1\le N\le 2\times10^5$ で、前提のある行は両方の番号が $1$ から $N$。実行時間制限は2秒、メモリ制限は1024 MiB。 [既存の問題ノート](../問題/AtCoder/abc424_c.md) · [AtCoder 公式問題文](https://atcoder.jp/contests/abc424/tasks/abc424_c)

## 解法

各前提スキルから、その習得によって解放できるスキルへ辺を張る。初期習得済みのスキルをすべてキューに入れて多始点 BFS を行う。入力はスキルごとに前提を列挙しているため、隣接リストを前提ごとに作ると、習得のたびに影響を受けるスキルだけを調べられる。 [BFS の基本](../アルゴリズム/BFS.md)

始点からの経路をたどれば、各辺の始点を習得した時点でその終点も習得できる。逆に、初期状態に含まれないスキルを習得するには、先に習得した前提が一つ必要になる。その習得順をさかのぼれば初期習得済みのスキルに着く。したがって、習得できるスキルは始点から到達できる頂点と一致する。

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
    ll n;
    cin >> n;

    vvi g(n);
    queue<int> q;
    vector<bool> visited(n, false);
    ll ans = 0;

    rep(i, n) {
        int a, b;
        cin >> a >> b;
        if (a == 0 && b == 0) {
            q.push(i);
            visited[i] = true;
            continue;
        }
        a--;
        b--;

        g[a].push_back(i);
        g[b].push_back(i);
    }

    while (!q.empty()) {
        int v = q.front();
        q.pop();
        ans++;

        for (int nv : g[v])  {
            if (visited[nv] != false)
                continue;

            visited[nv] = true;
            q.push(nv);
        }
    }

    cout << ans << endl;
    return 0;
}
~~~

## アルゴリズム例（多始点 BFS）

頂点番号が $0$ 始まりの有向グラフで、辺を1本たどるコストを1とする。始点 `0` と `1` を距離0で同じキューに入れると、`dist[v]` にどちらか近い方からの最短距離が入る。ABC424 C のように到達できたかだけを知りたい場合は、`dist[v] != -1` を使える。 [BFS の多点探索](../アルゴリズム/BFS.md#多点bfs)

~~~cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

int main() {
    vector<vector<int>> g = {{2}, {2}, {3}, {}, {}};
    vector<int> starts = {0, 1};
    int n = g.size();
    vector<int> dist(n, -1);
    queue<int> q;

    for (int s : starts) {
        dist[s] = 0;
        q.push(s);
    }

    while (!q.empty()) {
        int v = q.front();
        q.pop();

        for (int nv : g[v]) {
            if (dist[nv] != -1) continue;
            dist[nv] = dist[v] + 1;
            q.push(nv);
        }
    }

    for (int v = 0; v < n; ++v) {
        cout << dist[v] << (v + 1 == n ? '\n' : ' ');
    }
}
~~~

出力は `0 0 1 2 -1`。頂点 `2` は両方の始点から1辺で届き、頂点 `4` は到達不能なので `-1` のまま。

## 計算量と注意点

- 辺数 $E$ に対して、時間・追加メモリはともに $O(N+E)$。この問題では $E\le 2N$ なので、どちらも $O(N)$。
- $(0,0)$ は添字に変換する前に判定する。始点が一つもなければキューは空のままで、答えは0。
- キューに入れる時点で習得済みにする。同じ対象が複数の前提から解放されたり、前提番号が重複したりしても、対象は一度だけ数えられる。
- 始点から入れる循環は、入口から順に習得できる。始点から届かない循環や自己参照だけでは、最初の習得が起こらない。

## 今回の学びと応用

「どれか一つの前提で解放できる」「解放済みの状態は取り消されない」なら、解放の連鎖を有向グラフの到達可能性として扱える。すべての前提が必要な場合は、対象ごとに未達成条件数を持ち、残数が0になった時点で解放する。 [逆引きと残数で必要条件がそろった対象を数える](../分野/グラフ/逆引きと残数で必要条件がそろった対象を数える.md)

## 確認状況

- 自作の解答コードを C++17 でビルドし、公式サンプル2件、全スキルの反復走査との照合1147件、$N=200000$ の境界ケース3件で出力を確認した。
- 多始点 BFS の例も C++17 でビルドして、出力が記載どおりであることを確認した。
- AtCoder の提出結果は未確認。
