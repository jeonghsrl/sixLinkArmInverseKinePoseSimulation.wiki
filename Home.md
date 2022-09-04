# sixLinkArmInverseKinePoseSimulation
Invesrs kinamatic pose simulation fora   6-dof (6R) manipulator with matlab. 

* 6自由度マニピュレータの逆運動学解法のシミュレーションプログラム
* リンク長さ変更可能。
* 手先のポーズを与えて逆運動学solverで各関節角を求めて描画。
* プログラムは、6自由度の塗装ロボットアームのプログラムをベースとしている。

### ファイル構成
* armSTL  :  リンクのstlファイル格納
* func_pillarModelPoints.m : 鉄柱上の関心ポイントのポーズを読み取る
* func_sixLinkCollisionModel.m : 6自由度アームのモデル生成
* sixLinkModelAnalysis_linkParaFixed.mlx : mainファイル(live editor)
* sixLinkModelAnalysis_linkParaFixedm.m  : mainファイルのmfile version

### 使い方
1.  sixLinkModelAnalysis_linkParaFixedm.mをmatlabで開く
2. 実行する
(sixLinkModelAnalysis_linkParaFixed.mlxは、liveediterファイルである）

### 出力画像
![l2_130_13_180_l6_150](https://user-images.githubusercontent.com/39871726/188301450-650db4d2-bd11-43b7-9b7a-993c1c621b1c.jpg)

