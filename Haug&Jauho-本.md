主にPat II "Nonequilibrium Many-Body Theory"をまとめる．
[日本物理学会誌の書評](https://doi.org/10.11316/butsuri1946.54.5.375_1)にある通り，非平衡Green関数法の導入部分はコンパクトにまとまっている分，あまり親切ではないように思う．

まとめたもの：[PDF](https://github.com/serendipity3/NEGF/blob/master/Haug-Jauho.pdf)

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
