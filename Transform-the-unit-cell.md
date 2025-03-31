2025-03-29 Update: Reshaping feature is now provided as an option of genice2 command instead of a plugin. Some part of the document is rewrited accordingly.


***

The smallest crystal structure produced by GenIce may differ in shape and size from the original unit cell. For example, the original unit cell of ice Ic is so small and the unit cell in GenIce is twice as large as the original unit cell because of the difficulty in counting the ring structure of the hydrogen-bonding network. The unit cell of ice II is rhombohedral, but the smallest structure of ice II produced by GenIce is a rectangular parallelepiped formed by fusing several cells. In GenIce, this is called the unit cell.

Use the `--rep 'option to repeat the unit cells along the a, b, and c axes. In the following example, the unit cell of ice Ih is repeated 2, 3, and 5 times along the a, b, and c axes to produce a structure of 480 molecules.

    genice2 1h -r 2 3 5 > large1h.gro

You may want to reorient the axis in a different direction from the unit cell. For example, if you want to simulate an ice surface where the 110 faces of cubic ice 1c are exposed, use `--reshape` option.

```bash
% mkdir lattices
% genice2 1c --reshape 1,1,0,1,-1,0,0,0,1 -f gro > 1c110.gro
```

Nine integers in the reshape plugin indicates the orientations of the axes. Write the axes of the original unit cell as a, b, and c, and the axes of the new unit cell as A, B, and C, then there is a following relation.

* A = 1a + 1b + 0c
* B = 1a - 1b + 0c
* C = 0a + 0b + 1c

a and b axes of the resultant structure is √2 times longer than the original cubic cell.

In another case, if you want to make an orthorhombic unit cell from a cubic cell of ice Ic or from a rhombohedral cell of ice II and IV, use the following conversion matrix.

```
genice2 II --reshape 1,1,1,1,-1,0,1,1,-2 -f gro > ice2.gro
```

* A = 1a + 1b + 1c
* B = 1a - 1b + 0c
* C = 1a + 1b - 2c

![Illustration of reshape](https://github.com/vitroid/GenIce/raw/main/figure/reshape.png)

Figure: Another example of `reshape`.

In fact, the `--rep` option is just a special case of the `--reshape` option. The `--rep a b c` option is always replaced by `--reshape a,0,0,0,b,0,0,0,c`.

Note that not all cells can be converted to an orthorhombic cell.

----

GenIceで生成される最小の結晶構造は、本来の単位胞とは形も大きさも異なる場合があります。例えば氷Icの単位胞はあまりに小さくて、水素結合ネットワークの環構造を数えるのに支障があるので、本来の単位胞の倍の大きさになっています。また、氷IIの単位胞は本来なら菱面体型ですが、GenIceが生成する氷IIの最小構造は、単位胞をいくつか融合してできた直方体の形になっています。GenIceではこれを単位胞と呼びます。

単位胞をa,b,c軸方向に整数倍した構造を生成するには、`--rep`オプションを使います。以下の例では、氷Ihの単位胞をa,b,c軸方向にそれぞれ2、3、5倍した、480分子からなる構造を生成します。

    genice2 1h -r 2 3 5 > large1h.gro

単位胞とは違う方向に軸をとりなおしたい場合もあるでしょう。例えば、立方晶の氷1cの110面が露出するような氷表面のシミュレーションを行いたい場合は、`--reshape`オプションを指定します。

```bash
% mkdir lattices
% genice2 1c --reshape 1,1,0,1,-1,0,0,0,1 -f gro > 1c110.gro
```

reshapeプラグインの9個の整数は、新しくとりなおしたa,b,c軸の方向を示しています。もとの単位胞の軸をa,b,c、新しい単位胞の軸をA,B,Cと書くと、

* A = 1a + 1b + 0c
* B = 1a - 1b + 0c
* C = 0a + 0b + 1c

という関係になります。

こうして得られる構造は、a,b軸がもとの単位胞の√2倍の長さになっています。

別のケースとして、氷Icのように立方体の単位胞や、氷IIや氷IVのような菱面体の単位胞を直方体に変換したい場合には、次の変換行列が適します。

```
genice2 II --reshape 1,1,1,1,-1,0,1,1,-2 -f gro > ice2.gro
```

* A = 1a + 1b + 1c
* B = 1a - 1b + 0c
* C = 1a + 1b - 2c

![Illustration of reshape](https://github.com/vitroid/GenIce/raw/main/figure/reshape.png)

Figure: Another example of `reshape`.

実際のところ、`--rep`オプションは`--reshape`オプションの特殊なケースにすぎません。`--rep a b c`オプションは`--reshape a,0,0,0,b,0,0,0,c`で常に置きかえられます。

全てのセルが直方体に変換できるわけではないことに注意して下さい。