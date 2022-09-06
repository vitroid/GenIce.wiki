Zeolite has a structure similar to ice. For example, the structure of a zeolite MTN has the same network structure as ice XVI. More than 200 kinds of zeolites have been discovered so far, and most of them have the same 4 coordinate network structure as ice, so they can be directly converted into (metastable and hypothetical) ice structure.

An external plugin, genice-cif, can be installed to generate intact ice structures from the IZA Database of Zeolite Structures. Install genice2-cif as follows:.

    % pip install genice2-cif

For example the following command will prepare an ice of SOD (Sodalite) structure.

    % genice2 zeolite[SOD] > SOD.gro

![Zeolitic ice SOD](https://github.com/vitroid/GenIce/raw/master/docs/SODx222.png)

Figure: Zeolitic ice SOD, drawn with the following command (extra plugins `genice2-cif` and `genice2-svg` are installed.)

```bash
genice2 zeolite[SOD] -f svg[shadow:rotatex=5:rotatey=5] -r 2 2 2 > SOD.svg
```

----

ゼオライトは氷とよく似た構造を持っています。例えば、ゼオライトMTNの構造は、氷XVIと同じネットワーク構造をもっています。これまでに200種類以上のゼオライトが発見され、そのほとんどは氷と同じ、4配位のネットワーク構造をもっているので、そのまま(準安定で仮想的な)氷の構造に変換することができます。

外部プラグインである[genice-cif](https://github.com/vitroid/genice-cif)をインストールすると、[IZA Database of Zeolite Structures](http://www.iza-structure.org/databases/)にある構造をそのまま氷の構造として生成できます。genice2-cifは以下のようにしてインストールします。

    % pip install genice2-cif

例えば、SOD (Sodalite)構造の氷をつくりたいなら、以下のコマンドを実行します。

    % genice2 zeolite[SOD] > SOD.gro

![Zeolitic ice SOD](https://github.com/vitroid/GenIce/raw/master/docs/SODx222.png)

図: ゼオライト氷SOD, 下のコマンドで生成 (外部プラグイン `genice2-cif` と `genice2-svg` を使用.)

```bash
genice2 zeolite[SOD] -f svg[shadow:rotatex=5:rotatey=5] -r 2 2 2 > SOD.svg
```

