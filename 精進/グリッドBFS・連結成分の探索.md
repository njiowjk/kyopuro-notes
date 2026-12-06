# C - Puddles｜グリッドBFS・連結成分の探索

- 日付：2026-12-02
- Difficulty：364
- 分野：BFS、グリッド、連結成分
- 時間計算量：O(HW)
- 空間計算量：O(HW)

## 問題概要

H × W のグリッドが与えられる。

- `#`：黒マス
- `.`：白マス

上下左右につながっている白マスの連結成分のうち、グリッドの最外周に接していないものの個数を求める。

## 解法

すべてのマスを順番に確認し、未訪問の白マスを発見したら BFS を行う。

1. 未訪問の白マスを探す。
2. BFS で上下左右につながっている白マスをすべて探索する。
3. 探索中に最外周のマスを訪問したか記録する。
4. BFS 終了後、最外周に接していなければ答えを1増やす。

1回の BFS で1つの連結成分を探索できる。

## 学んだこと

### 1. グリッドの入力

```cpp
vector<string> s(h);
rep(i, h) cin >> s[i];
```

`vector<string> s;` では要素数が0なので、添字を使って入力を受け取ることができない。

あらかじめ要素数を指定する必要がある。

### 2. 二次元の訪問済み管理

```cpp
vector<vector<bool>> visited(h, vector<bool>(w, false));
```

`visited[i][j]` によって、座標 `(i, j)` が訪問済みか管理する。

通常のグラフ BFS では一次元配列を使うが、グリッド BFS では二次元配列を使う。

### 3. 上下左右への移動

```cpp
int di[] = {-1, 1, 0, 0};
int dj[] = {0, 0, -1, 1};

rep(k, 4) {
    int ni = ci + di[k];
    int nj = cj + dj[k];
}
```

移動方向を配列で管理することで、上下左右への移動を1つのループで処理できる。

| k | di[k] | dj[k] | 方向 |
|---|---|---|---|
| 0 | -1 | 0 | 上 |
| 1 | 1 | 0 | 下 |
| 2 | 0 | -1 | 左 |
| 3 | 0 | 1 | 右 |

変数名の意味：

- `i, j`：BFS の開始地点
- `ci, cj`：現在探索している座標（current）
- `ni, nj`：次に探索する座標（next）
- `di, dj`：座標の変化量

### 4. キューに座標を格納する

グリッドでは行番号と列番号の両方を管理する必要がある。

```cpp
queue<pii> q;
q.push({i, j});
visited[i][j] = true;
```

`pii` は `pair<int, int>` の型エイリアス。

キューから取り出すときは構造化束縛を利用する。

```cpp
auto [ci, cj] = q.front();
q.pop();
```

これは以下のコードと同じ意味。

```cpp
pii p = q.front();
int ci = p.first;
int cj = p.second;
q.pop();
```

- `q.front()`：先頭の要素を取得する。
- `q.pop()`：先頭の要素を削除する。
- `q.empty()`：キューが空か判定する。

### 5. 移動可能かどうかの判定

```cpp
if (ni < 0 || ni >= h ||
    nj < 0 || nj >= w)
    continue;

if (s[ni][nj] == '#')
    continue;

if (visited[ni][nj])
    continue;

visited[ni][nj] = true;
q.push({ni, nj});
```

グリッド BFS では以下の条件を確認する。

1. グリッドの範囲内か。
2. 移動可能なマスか。
3. 未訪問のマスか。

範囲外アクセスを防ぐため、必ず最初に座標の範囲を確認する。

また、訪問済みにするタイミングはキューに追加するとき。

取り出すときに訪問済みにすると、同じマスが複数回キューに追加される可能性がある。

### 6. 最外周の判定

0-indexed のグリッドでは、以下の条件のいずれかを満たせば最外周である。

```cpp
if (ci == 0 || ci == h - 1 ||
    cj == 0 || cj == w - 1) {
    is_puddle = false;
}
```

BFS を開始する前に `is_puddle = true` としておき、一度でも最外周に到達したら `false` に変更する。

最外周に到達しても BFS を途中で終了してはいけない。

同じ連結成分に含まれるすべてのマスを訪問済みにする必要があるため。

## グリッドBFSの汎用テンプレート

```cpp
vector<vector<bool>> visited(h, vector<bool>(w, false));

int di[] = {-1, 1, 0, 0};
int dj[] = {0, 0, -1, 1};

rep(i, h) rep(j, w) {
    if (s[i][j] == '#') continue;
    if (visited[i][j]) continue;

    queue<pii> q;
    q.push({i, j});
    visited[i][j] = true;

    // 連結成分ごとの変数を初期化

    while (!q.empty()) {
        auto [ci, cj] = q.front();
        q.pop();

        // 現在のマスに対する処理

        rep(k, 4) {
            int ni = ci + di[k];
            int nj = cj + dj[k];

            if (ni < 0 || ni >= h ||
                nj < 0 || nj >= w) continue;

            if (s[ni][nj] == '#') continue;
            if (visited[ni][nj]) continue;

            visited[ni][nj] = true;
            q.push({ni, nj});
        }
    }

    // 連結成分全体に対する処理
}
```

## 提出用コード

```cpp
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    ll h, w;
    cin >> h >> w;

    vector<string> s(h);
    rep(i, h) cin >> s[i];

    vector<vector<bool>> visited(h, vector<bool>(w, false));

    int di[] = {-1, 1, 0, 0};
    int dj[] = {0, 0, -1, 1};

    int ans = 0;

    rep(i, h) rep(j, w) {
        if (s[i][j] == '#') continue;
        if (visited[i][j]) continue;

        queue<pii> q;
        q.push({i, j});
        visited[i][j] = true;

        bool is_puddle = true;

        while (!q.empty()) {
            auto [ci, cj] = q.front();
            q.pop();

            if (ci == 0 || ci == h - 1 ||
                cj == 0 || cj == w - 1) {
                is_puddle = false;
            }

            rep(k, 4) {
                int ni = ci + di[k];
                int nj = cj + dj[k];

                if (ni < 0 || ni >= h ||
                    nj < 0 || nj >= w) continue;

                if (s[ni][nj] == '#') continue;
                if (visited[ni][nj]) continue;

                visited[ni][nj] = true;
                q.push({ni, nj});
            }
        }

        if (is_puddle) ans++;
    }

    cout << ans << endl;

    return 0;
}
```

## 今回の実装ミス・注意点

### 変数の再宣言

間違い：

```cpp
bool is_puddle = true;

if (条件) {
    bool is_puddle = false;
}
```

`if` 文の中で新しい変数を宣言しているため、外側の変数の値は変化しない。

正しい書き方：

```cpp
bool is_puddle = true;

if (条件) {
    is_puddle = false;
}
```

変数のスコープに注意する。

### ans++ の位置

間違い：

```cpp
while (!q.empty()) {
    // BFS
    if (is_puddle) ans++;
}
```

while 文の中に書くと、領域単位ではなくマス単位で加算してしまう。

正しい書き方：

```cpp
while (!q.empty()) {
    // BFS
}

if (is_puddle) ans++;
```

それぞれのループが何を単位として処理しているか意識する。

| ループ | 処理単位 |
|---|---|
| rep(i, h) rep(j, w) | 探索開始地点 |
| while (!q.empty()) | 連結成分内の各マス |
| rep(k, 4) | 現在のマスに隣接する4マス |

- マス単位の処理：while 文の内側
- 連結成分単位の処理：while 文の外側
- グリッド全体の処理：二重ループの外側

## 計算量

時間計算量：O(HW)

外側の二重ループで全 HW マスを確認する。

BFS では visited によって、各マスがキューに追加される回数は最大1回となる。

各マスについて上下左右の4方向を確認するため、

O(HW + 4HW) = O(HW)

となる。

二重ループの内側に while 文があるからといって、
O((HW)^2) になるわけではない。

while 文の実行回数を全体で考えることが重要。

空間計算量：O(HW)

グリッド、訪問済み配列、キューの管理に必要となる。

## 今後の問題への応用方針

以下のようなキーワードが問題文に出てきたら、グリッド BFS の利用を検討する。

- 上下左右につながっている
- 連結成分
- 島の個数
- 領域の個数
- 領域の面積
- 壁に囲まれている
- 到達可能なマス
- 迷路の最短経路
- 塗りつぶし

BFS 内の処理を変更することで、さまざまな問題に応用できる。

| 求めたいもの | 実装方針 |
|---|---|
| 連結成分の個数 | BFS 終了後に ans++ |
| 領域の面積 | BFS 中にマス数を加算 |
| 最大の領域面積 | BFS 終了後に max で更新 |
| 最外周に接しているか | bool 型の変数で管理 |
| 最短経路 | dist の二次元配列を利用 |
| 到達可能なマスの個数 | 訪問したマスを数える |

通常のグラフと異なり、グリッドでは隣接リストを作成する必要がない。

座標と移動方向の配列を利用することで、隣接頂点を直接求められる。

## まとめ

- グリッドをグラフとして捉える。
- queue<pair<int, int>> で座標を管理する。
- 移動方向を配列で管理する。
- 範囲外・障害物・訪問済みの順番で確認する。
- 1回の BFS で1つの連結成分を探索する。
- マス単位の処理と連結成分単位の処理を区別する。
- 計算量はループの深さではなく、全体の実行回数で考える。

## 確認状況

コードの論理は確認済み。実際のジャッジへの提出結果は未確認。

#競プロ #BFS #グリッドBFS #連結成分 #グラフ