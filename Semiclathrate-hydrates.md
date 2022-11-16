# Semiclathrate hydrates

## Note

You need the development version of GenIce for this feature.

```
pip install git+https://github.com/vitroid/genice.git@groups
```

I separate the chemical groups into plugins so that you can prepare your own groups.
Bond lengths are defined in the plugins. (Bond angles are always 109.5 degrees).
There are two choices for the butyl groups by default: One is all-atom and the other is the united-atom.

Here is a sample procedure:
1. Run genice without specifying ions nor guests.

```
genice2 HS1 > HS1.gro
```

2. See the structure and decide where to replace the water molecules with ions. Here, I decide to replace water 3 with `N` and 1 with `Br`. 

```
genice2 HS1 --anion 1=Br --cation 3=N --depol=optimal > HS1-doped.gro
```

3. You will see the information about the positions of the cages around the cation. It says that the dopand 3 (N) is surrounded by four cages named 9, 11, 13, and 7.

```
INFO     Cages adjacent to dopant 3: {9, 11, 13, 7}
```

4. Place butyl group in these cages. `11=Bu:3` means that a (united-atom) butyl group is growing from cation 3 and occupies the cage 11.

```
genice2 HS1 --anion 1=Br --cation 3=N --depol=optimal -H 9=Bu:3 -H 11=Bu:3 -H 13=Bu:3 -H 7=Bu:3 > HS1-semi.gro
```

If you prefer an all-atom model, replace `Bu` with `CH3CH2CH2CH2`.

5. The generated atomic positions are sometimes very bad. Please relax the structure before the production MD run. Choosing random seeds with `-s` option may help.


***

# セミクラスレートハイドレート

## 注

この機能を利用するには、GenIceの開発版が必要です。

```
pip install git+https://github.com/vitroid/genice.git@groups
```

化学グループをプラグインに分離して、自分でグループを用意できるようにしています。
結合長はプラグインで定義しています。(結合角は常に109.5度)。
ブチル基はデフォルトで2つの選択肢があります。一つはall-atomで、もう一つはunited-atomです。

以下は手順例です。
1. イオンやゲストを指定せずにgeniceを実行します。

```
genice2 HS1 > HS1.gro
```

2. 構造を見て、水分子のどこをイオンに置き換えるかを決めます。ここでは、3番目の水を`N`に、1番目を`Br`に置き換えることにします。

```
genice2 HS1 --anion 1=Br --cation 3=N --depol=optimal > HS1-doped.gro
```

3. カチオンの周りのカゴの位置の情報が表示されます。ドーパンド3(N)は9、11、13、7という名前の4つのケージに囲まれていると書いてあります。

```
INFO Cages adjacent to dopant: {9, 11, 13, 7}.
```

4. これらのカゴにブチル基を配置します。`11=Bu:3`は、カチオン3からブチル基が成長し、ケージ11を占有することを意味します。

```
genice2 HS1 --anion 1=Br --cation 3=N --depol=optimal -H 9=Bu:3 -H 11=Bu:3 -H 13=Bu:3 -H 7=Bu:3 > HS1-semi.gro
```

もし、全原子モデルを希望する場合は、`Bu`を`CH3CH2CH2`に置き換えてください。

5. 生成された原子位置が非常に悪いことがあるので、MDを実行する前に構造を緩和してください。`-s` オプションで乱数の種を選択するとよいでしょう。


