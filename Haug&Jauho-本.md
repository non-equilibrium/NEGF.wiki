主にPat II "Nonequilibrium Many-Body Theory"をまとめる．
[日本物理学会誌の書評](https://doi.org/10.11316/butsuri1946.54.5.375_1)にある通り，非平衡Green関数法の導入部分はコンパクトにまとまっている分，あまり親切ではないように思う．

まとめたもの：[PDF](https://github.com/serendipity3/NEGF/blob/master/Haug-Jauho.pdf)

以下は感想兼疑問箇所洗い出し．

# 4 Contour-Ordered Green Functions 径路順序Green関数

## 4.1 General Remarks 総説

「平衡状態のGreen関数に対する摂動論を構築する上での中心的量は，S行列S(∞, -∞)，すなわち十分遠い過去から十分遠い未来への時間発展演算子である．
しかし，非平衡状態においては系が，漸近的に長い時間で始状態に戻る保証はどこにもないので，S(∞, -∞)を用いることは避けるべきである．」

疑問：[非可逆性？](https://github.com/serendipity3/NEGF/issues/1) #issue

「そもそもの観測量の期待値の定義にいくつかの選択がありうる．
ここでは，密度行列を，熱平衡時のものを用いていたが，他にも時間依存した方法があるらしい．
ちなみに，熱平衡時の密度行列を採用する意味は「熱力学的自由度は，時間依存ハミルトニアンの速い振動には即座に追従しない」ということらしい．」

[観測量の期待値の定義問題](https://github.com/serendipity3/NEGF/issues/2) #issue

## 4.2 Two Transformations ２つの変換

経路に沿った時間発展と経路順序演算子の導入して，観測量の期待値をそれらを使って書き換える．
(4.4)式と(4.7)の等価性を示した方法が，J. Rammerの修論を参考にしているらしい．すごい．

経路順序Green関数の登場．
経路に沿って時間発展させる．
文章量を考えると仕方ないけど，経路上の時刻と実軸上の時刻の変換があまり明確ではない感じがする．
Kamenevあたりが細かく書いていた気がする．

経路順序Green関数を2つの実時間のbranchに分離することを考えると，4通りの場合分けが生じて，それぞれに対応するGreen関数が導入される．
残念なことに，図4.2にC1とかC2が記されていない．
(4.15)を見る限り， t1, t1' \in C1 などと書かれているので，C1とC2は実軸上にあると思われる．

(time-ordered) + (antitime-ordered) = (greater) + (lesser) という関係があるために，4つのGreen関数はお互い独立ではない．
そのために自由度の選び方に任意性があり，幾つかの流儀があるらしい．
まとめられたらまとめておきたい．

[どのGreen関数を使うかの流儀が本によって異なりそうなのでまとめておきたい](https://github.com/serendipity3/NEGF/issues/3) #issue

ここではgreater/lesserの他に，先進/遅延Green関数を用いることにする．
これらも完全に独立な関数ではなくて， (greater) - (lesser) = (retarded) - (advanced)という関係がある．

また，肝心の計算(4.22)→(4.24)が端折られているので， J. Rammer: Rev. Mod. Phys. 63, 781 (1991) を確認しないといけない．

[計算(4.22)→(4.24)](https://github.com/serendipity3/NEGF/issues/4) #issue

## 4.3 Analytic Continuation 解析接続