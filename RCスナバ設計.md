# RCの値の決定

[このサイト](https://e2e.ti.com/blogs_/b/powerhouse/archive/2016/05/05/calculate-an-r-c-snubber-in-seven-steps)を参考にRCスナバ
の値を決定していく.

出力のリンギングが観察しやすいようにゲート抵抗は小さな値を使う.
まずドレイン・ソース間に何もつながった場合のリンギングの周波数f0を測定する.

![](images/rc-snubber/0nF.png)

f0=34722kHzぐらい.
次にMOSFETの出力容量の数倍のキャパシタC1(ここではC1=470nF)を付けて
ドレイン・ソース間のリンギングの周波数f1を測定する.

![](images/rc-snubber/470nF.png)

m=f0/f1=14.4

したがって寄生容量と寄生インダクタンス
```
C0=2264pF
L=9.3nH
```
と求まる.

よってスナバは
```
R=√(L/C0)=2Ω
C=3*C0=6800pF
```
にする.

この時時定数は
```
τ=RC=14ns
```       
=>    1/20k=5000ns
                        5000ns*1%= 50ns
                        50ns/τ=3.57
                        e^(-3.57)*100=2.8%
P=C*Vcc^2*f=0.07822695760746774       =>    0805(定格0.1W)を使う

# 動作確認
RCスナバなしで2A流したときのローサイドのドレイン・ソース間電圧
![](images/rc-snubber/RigolDS2Adrainsorce.png)
RCスナバありで2A流したときのローサイドのドレイン・ソース間電圧
![](images/rc-snubber/RigolDS2ASNUBBER.png)
RCスナバありで20A流したときのローサイドのドレイン・ソース間電圧
![](images/rc-snubber/RigolDS20ASNUBBER.png)