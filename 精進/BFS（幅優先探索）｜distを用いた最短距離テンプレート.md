# BFS（幅優先探索）｜distを用いた最短距離テンプレート

## 1. BFSの基本

BFSは、始点から距離が近い順に頂点を探索するアルゴリズム。

すべての辺の移動コストが等しい場合、最短距離を求めることができる。

queue（FIFO：先入れ先出し）を利用する。

dist配列は以下の2つの役割を持つ。

- 訪問済みかどうかの管理
- 始点からの最短距離の管理

```cpp
dist[v] == -1  // 未訪問
dist[v] != -1  // 訪問済み
```

## 2. グラフBFSテンプレート

### 隣接リストによる最短距離

```cpp
vi bfs(const vvi& g, int s) {
    int n = g.size();
    vi dist(n, -1);
    queue<int> q;

    dist[s] = 0;
    q.push(s);

    while (!q.empty()) {
        int v = q.front();
        q.pop();

        for (int nv : g[v]) {
            // 訪問済み
            if (dist[nv] != -1) continue;

            // 移動条件があればここで判定

            dist[nv] = dist[v] + 1;
            q.push(nv);
        }
    }

    return dist;
}
```

### 使用例

```cpp
int n, m;
cin >> n >> m;

vvi g(n);

rep(i, m) {
    int a, b;
    cin >> a >> b;
    a--; b--;

    g[a].push_back(b);
    g[b].push_back(a);
}

vi dist = bfs(g, 0);

cout << dist[n - 1] << endl;
```

有向グラフの場合は逆方向の辺を追加しない。

### 計算量

- N：頂点数
- M：辺数

時間計算量：O(N + M)
空間計算量：O(N)（隣接リストを除く）

## 3. 二次元グリッドBFSテンプレート

### 上下左右への最短距離

```cpp
vvi bfs(const vector<string>& s, int si, int sj) {
    int h = s.size();
    int w = s[0].size();

    int di[] = {-1, 1, 0, 0};
    int dj[] = {0, 0, -1, 1};

    vvi dist(h, vi(w, -1));
    queue<pii> q;

    dist[si][sj] = 0;
    q.push({si, sj});

    while (!q.empty()) {
        auto [ci, cj] = q.front();
        q.pop();

        rep(k, 4) {
            int ni = ci + di[k];
            int nj = cj + dj[k];

            // 範囲外
            if (ni < 0 || ni >= h ||
                nj < 0 || nj >= w) continue;

            // 訪問済み
            if (dist[ni][nj] != -1) continue;

            // 障害物
            if (s[ni][nj] == '#') continue;

            // その他の移動条件があればここで判定

            dist[ni][nj] = dist[ci][cj] + 1;
            q.push({ni, nj});
        }
    }

    return dist;
}
```

### 使用例

```cpp
int h, w;
cin >> h >> w;

vector<string> s(h);
rep(i, h) cin >> s[i];

vvi dist = bfs(s, 0, 0);

cout << dist[h - 1][w - 1] << endl;
```

始点は通行可能なマスであることを前提とする。

### 計算量

時間計算量：O(HW)
空間計算量：O(HW)

各マスを最大1回訪問し、4方向を確認する。

## 4. 移動方向の管理

### 4方向

```cpp
int di[] = {-1, 1, 0, 0};
int dj[] = {0, 0, -1, 1};
```

### 8方向

```cpp
int di[] = {-1, -1, -1, 0, 0, 1, 1, 1};
int dj[] = {-1, 0, 1, -1, 1, -1, 0, 1};
```

8方向の場合はループ回数も変更する。

```cpp
rep(k, 8) {
    int ni = ci + di[k];
    int nj = cj + dj[k];
}
```

## 5. 移動条件付きBFS

問題固有の移動条件が存在する場合は、
キューに追加する前に条件を確認する。

```cpp
// 範囲外
if (ni < 0 || ni >= h ||
    nj < 0 || nj >= w) continue;

// 訪問済み
if (dist[ni][nj] != -1) continue;

// 問題固有の移動条件
if (移動条件を満たさない) continue;

// 距離の確定
dist[ni][nj] = dist[ci][cj] + 1;
q.push({ni, nj});
```

### 例：現在より大きい値にのみ移動可能

```cpp
if (a[ni][nj] <= a[ci][cj]) continue;
```

### 例：隣接マスとの値の差がK以下

```cpp
if (abs(a[ni][nj] - a[ci][cj]) > k) continue;
```

### 例：C - Melonpan

始点のdistを1とした場合。

```cpp
// 奇数番目 → 偶数番目：減少
if (dist[ci][cj] % 2 == 1 &&
    a[ci][cj] <= a[ni][nj]) continue;

// 偶数番目 → 奇数番目：増加
if (dist[ci][cj] % 2 == 0 &&
    a[ci][cj] >= a[ni][nj]) continue;
```

基本的なBFSの構造を変えずに対応できる。

## 6. 複数始点BFS（Multi-source BFS）

複数の始点のうち、最も近い始点からの距離を求める。

最初にすべての始点をキューに追加する。

```cpp
vvi dist(h, vi(w, -1));
queue<pii> q;

rep(i, h) {
    rep(j, w) {
        if (s[i][j] == 'S') {
            dist[i][j] = 0;
            q.push({i, j});
        }
    }
}
```

以降は通常のBFSと同じ。

### 利用できる問題

- 最も近い施設までの距離
- 複数地点から広がる感染
- 火災の延焼時間
- 黒いマスが周囲に広がるまでの時間

すべての始点を同時に探索することで、
始点ごとにBFSを実行する必要がなくなる。

時間計算量：O(HW)

## 7. 状態付きBFS

座標や頂点だけでは、その後の移動条件が決まらない場合、
distに状態を追加する。

```cpp
vector<vector<vi>> dist(
    h, vector<vi>(w, vi(2, -1))
);

queue<tuple<int, int, int>> q;

dist[si][sj][0] = 0;
q.push({si, sj, 0});
```

取り出し方：

```cpp
auto [ci, cj, state] = q.front();
q.pop();
```

距離の更新：

```cpp
if (dist[ni][nj][next_state] != -1) continue;

dist[ni][nj][next_state] =
    dist[ci][cj][state] + 1;

q.push({ni, nj, next_state});
```

### 利用できる問題

- 壁を1回だけ壊せる
- 鍵を持っているかどうか
- 特殊能力を使用したかどうか
- 移動方向によって次の行動が変わる
- 到達時の偶奇によって移動条件が変わる

同じ座標でも状態が異なれば別の頂点として扱う。

ただし、座標から状態を一意に決定できる場合は、
状態を追加する必要はない。

状態数をKとすると、

時間計算量：O(HWK)
空間計算量：O(HWK)

※各状態からの遷移数が定数の場合。

## 8. BFSではなぜ距離の大小比較が不要なのか

```cpp
if (dist[ni][nj] != -1) continue;

dist[ni][nj] = dist[ci][cj] + 1;
```

BFSではqueueによって距離が小さい順に探索される。

```
距離0 → 距離1 → 距離2 → 距離3 → ...
```

したがって、最初に発見した経路が必ず最短経路となる。

後からより短い経路が見つかることはないため、
訪問済みの頂点を更新する必要はない。

また、より長い経路が見つかっても、
訪問済み判定によって更新されない。

以下のような処理は不要。

```cpp
dist[nv] = min(dist[nv], dist[v] + 1);
```

未訪問を-1で管理している場合、
単純にminを使用すると-1が残ってしまう。

## 9. ゴール到達時の早期終了

特定のゴールまでの最短距離だけが必要な場合、
ゴールに到達した時点で探索を終了できる。

```cpp
while (!q.empty()) {
    auto [ci, cj] = q.front();
    q.pop();

    if (ci == gi && cj == gj) {
        cout << dist[ci][cj] << endl;
        return 0;
    }

    // 通常のBFS
}

cout << -1 << endl;
```

すべての頂点への距離が必要な場合は早期終了しない。

## 10. 注意点

### キューに追加する時点で訪問済みにする

```cpp
dist[ni][nj] = dist[ci][cj] + 1;
q.push({ni, nj});
```

キューから取り出すときではなく、
追加するときに訪問済みとして記録する。

同じ頂点が複数回キューに追加されることを防ぐ。

### 始点の初期値

移動回数を求める場合：

```cpp
dist[si][sj] = 0;
```

始点を含めた通過マス数を求める場合：

```cpp
dist[si][sj] = 1;
```

### 範囲外アクセス

必ず配列にアクセスする前に範囲を確認する。

```cpp
if (ni < 0 || ni >= h ||
    nj < 0 || nj >= w) continue;

if (dist[ni][nj] != -1) continue;
```

### 到達不可能

未訪問の頂点には-1が残る。

```cpp
cout << dist[gi][gj] << endl;
```

問題が到達不可能時に-1を要求する場合、
そのまま出力できる。

## 11. 最短経路アルゴリズムの使い分け

| 条件          | アルゴリズム           |
| ----------- | ---------------- |
| 移動コストがすべて1  | BFS              |
| 複数始点からの最短距離 | Multi-source BFS |
| 移動に追加状態が必要  | 状態付きBFS          |
| 移動コストが0または1 | 0-1 BFS          |
| 移動コストが非負    | ダイクストラ法          |
| 負の辺が存在する    | ベルマンフォード法        |
| 全頂点間の最短距離   | ワーシャルフロイド法       |
|             |                  |

## 12. 今後の問題への応用方針

1. 最小移動回数や最短距離を求める問題か確認する。
2. 移動コストがすべて等しければBFSを検討する。
3. グラフか二次元グリッドかを確認する。
4. distを-1で初期化する。
5. 始点の距離を設定してqueueに追加する。
6. 範囲・訪問済み・移動条件を確認する。
7. 距離を確定してqueueに追加する。
8. 座標や頂点だけで状態を管理できるか考える。
9. 必要に応じて複数始点BFSや状態付きBFSに拡張する。

## 最重要ポイント

- BFSは最初に発見した時点で最短距離が確定する。
- distで訪問管理と最短距離管理を兼ねる。
- 距離の大小比較による更新は不要。
- キューに追加する時点で訪問済みにする。
- 問題固有の移動条件はcontinueで処理する。
- 基本テンプレートを維持しながら問題に応じて拡張する。