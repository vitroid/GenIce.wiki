There are two polytypes in ice I,  a cubic Ic and a hexagonal Ih, whose Gibbs free energies are very close, but the latter is slightly more stable, and most naturally occurring ice I has an Ih structure.

The relationship between ice Ic and ice Ih can be likened to that between fcc (face-centered cubic lattice) and hcp (hexagonal close-packed structure) in a close-packed structure. In other words, by changing the stacking order of the layers, it is possible to make a crystal of these two structures mixed in any ratio.

One can use the `one` plug-in to generate ice I with any stacking order. For example, if you want to generate a crystal with five layers of ice Ih and one layer of ice Ic, do the following.

    % genice2 one[hhhhhhchhhhhhhc] > SD.gro

(Note: There also is an `eleven` plugin for hydrogen-ordered ice with stacking disorder.)

(Note 2: Brackets may require quotation marks to avoid interference by the shell)

The `one` plug-in is included in genice2.

----

氷Iには立方晶のIcと六方晶のIhが存在し、それらのGibbs自由エネルギーは非常に近いのですが、後者のほうがわずかに安定で、天然に存在するIのほとんどはIh構造です。

氷Icと氷Ihの関係は、最密充填構造のfcc(面心立方格子)とhcp(六方最密充填構造)の関係に例えられます。つまり、層の積み重ね順を変えることで、これら2種類の構造を任意の比率で混ぜた結晶を作ることができます。

`one`プラグインを使うことで、任意のスタッキング順序の氷を生成できます。例えば、氷Ihが5層に対し、氷Icが1層介在した結晶を生成したいなら、以下のようにして下さい。

    % genice2 one[hhhhhchhhhhc] > SD.gro

(積層無秩序性をもつ水素秩序氷XIを生成する`eleven`プラグインもあります。)

(シェルによっては角括弧をパターンマッチングと誤解する場合があります。引用符をつけて下さい。)

`one`プラグインはgenice2に含まれています。