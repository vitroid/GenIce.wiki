## Cage information is missing in the crystal structure

In GenIce2, the `--assess_cages` option has been added for cases where cage information is not included in the crystal lattice data. In the example below, one of the dodecahedral cages of the DOH (sH) hydrate (there are two types) is filled with methane.

```shell
genice2 DOH --assess_cages -r 2 2 2 -g A12a=me > output.gro
```

## Look up cages in Gromacs outputs

When Gromacs simulates the spontaneous formation of a clathrate hydrate from an aqueous solution, the trajectory may have a cage-like structure. You can use the external `genice2-cage` plugin to find it out.

```bash
pip install genice2-cage
```

A typical clathrate hydrate cage is a 10- to 20-hedral cage consisting of only 4-, 5-, or 6-membered rings. To detect this, use a command such as the following:

```bash
analice2 output.gro -H H -O O -w tip4p -f cage[10-20:ring=4-6]
```

`-H` and `-O` specifies the labels for hydrogen and oxygen in the Gromacs file.

Then you will get the output like following.

```
Cage 0: (0.3210629804603331, 0.5472966563158128, 0.296569238873769) 10 hedron
  Ring 3112: (0.26907623255152646, 0.5402898613866303, 0.28480659081662124) 6 gon
    Nodes: [3446, 6827, 6821, 6760, 2754, 1726]
  Ring 3113: (0.30123819073913627, 0.5320125746829685, 0.259455021335314) 6 gon
    Nodes: [3446, 6827, 6821, 999, 4561, 1681]
  Ring 3115: (0.2952168818936886, 0.5672722935117082, 0.33551997756963636) 6 gon
    Nodes: [2754, 1726, 5151, 6150, 5701, 7444]
  Ring 3116: (0.31356774656125147, 0.5816953265156833, 0.2869234915193971) 6 gon
    Nodes: [3446, 1726, 5151, 1410, 7420, 1681]
  Ring 3448: (0.2906858945665161, 0.511557985043145, 0.3025484439403703) 6 gon
    Nodes: [2754, 6760, 6821, 999, 969, 7444]
...
```

It shows the center of mass position (cell relative) and number of faces for the cage, the center of mass position and number of vertices (water molecule) for each face, and labels for the vertices that make up the face. If you find it a bit verbose for readability, choose the JSON format. The JSON format is easy to read in a variety of programming languages.

```bash
analice2 output.gro -H H -O O -w tip4p -f cage[12-20:ring=4-6:JSON]
```

If the input file contains multiple frames, you should specify the template of the output file name with `-o` option.

JSON format contains the following information.

* rings: A list of lists of water labels that make up each ring.
* cages: A list of lists of labels for the rings that make up each cage.
* ringpos, cagepos: A list of fractional positions of the centers of mass of rings and cages.

Here is a sample python code to show the contents.

```python
import numpy as np
import json
with open("cages00000.json") as f:
    cages = json.load(f)

# the dimension of the cell; should be read from the gro file.
cell = np.array([10.01000, 2.51000, 2.51000])

# convert the vector to a diagonal matrix/
cellmat = np.diag(cell)

# fractional to absolute coordinate
cagepos = np.array(cages["cagepos"]) @ cellmat
print("Centers of the cages")
print(cagepos)

# rings is a list of the labels of molecules.
# Only the water molecules are labelled and the number starts from zero.
rings = cages["rings"]

for cage in cages["cages"]:
    # count the number of cycles (faces)
    print(f"{len(cage)}-hedra")
    for ringid in cage:
        vertices = rings[ringid]
        print(f"{len(vertices)}-gon", vertices)
```




The "polyhedron" that the cage plug-in can detect satisfies the following conditions and, unlike geometric polyhedra, allows curved faces. It does not detect cavities whose Euler characteristic is not 2, such as channels or pores.[MBO2007]

1. A vertex is shared by two or three faces.
2. Two faces share an edge.
3. The Euler characteristic F-E+V is 2, where F, E, and V are the number of faces, edges, and vertices constituting the polyhedron.

## References

[MBO2007] M. Matsumoto, A. Baba, and I. Ohmine, Topological building blocks of hydrogen bond network in water, J. Chem. Phys. 127, 134504 (2007). http://doi.org/10.1063/1.2772627

----

## 結晶構造にケージの情報が含まれていない場合

GenIce2では、結晶格子のデータにケージの情報が含まれていない場合のために、--assess_cagesオプションが追加されました。下の例では、DOH (sH) ハイドレートの12面体ケージ(2種類ある)の一方をメタンで埋めます。


```shell
genice2 DOH --assess_cages -r 2 2 2 -g A12a=me > output.gro
```

## Gromacsの出力の中にケージを探す

クラスレートハイドレートが水溶液から自発的に生成するような条件をGromacsでシミュレーションすると、トラジェクトリの中に、ケージのような構造ができているかもしれません。これを見付けだすのに、拡張プラグイン`genice2-cage`が利用できます。

```bash
pip install genice2-cage
```

典型的なクラスレートハイドレートのケージは10〜20面体で、4、5、6員環のみからできています。これを検出するには、以下のようなコマンドを使います。

```bash
analice2 output.gro -H H -O O -w tip4p -f cage[10-20:ring=4-6]
```

`-H`と`-O`はGromacsファイル内での水素と酸素のラベルです。

すると、以下のような出力が得られます。

```
Cage 0: (0.3210629804603331, 0.5472966563158128, 0.296569238873769) 10 hedron
  Ring 3112: (0.26907623255152646, 0.5402898613866303, 0.28480659081662124) 6 gon
    Nodes: [3446, 6827, 6821, 6760, 2754, 1726]
  Ring 3113: (0.30123819073913627, 0.5320125746829685, 0.259455021335314) 6 gon
    Nodes: [3446, 6827, 6821, 999, 4561, 1681]
  Ring 3115: (0.2952168818936886, 0.5672722935117082, 0.33551997756963636) 6 gon
    Nodes: [2754, 1726, 5151, 6150, 5701, 7444]
  Ring 3116: (0.31356774656125147, 0.5816953265156833, 0.2869234915193971) 6 gon
    Nodes: [3446, 1726, 5151, 1410, 7420, 1681]
  Ring 3448: (0.2906858945665161, 0.511557985043145, 0.3025484439403703) 6 gon
    Nodes: [2754, 6760, 6821, 999, 969, 7444]
...
```

ケージの重心位置(セル内相対)と面の数、それぞれの面の重心位置と頂点(水分子)の数、面を構成する頂点のラベルが表示されています。可読性のために少し冗長だと感じる場合は、JSON形式を選びましょう。JSON形式なら、さまざまなプログラム言語で簡単に読みこめます。

```bash
analice2 output.gro -H H -O O -w tip4p -f cage[12-20:ring=4-6:JSON]
```

入力ファイルに複数のフレームが含まれている場合、出力ファイル名のテンプレートを `-o` オプションで指定する必要があります。

ここでは、内容を表示するためのpythonのサンプルコードを示します。

JSON形式の内容は次の通りです。

* rings: それぞれの環を構成する水分子のラベルのリストのリスト
* cages: それぞれのケージを構成する環のラベルのリストのリスト
* ringpos, cagepos: 環とケージの重心位置(セル相対)のリスト

```python
import numpy as np
import json
with open("cages00000.json") as f:
    cages = json.load(f)

# the dimension of the cell; should be read from the gro file.
cell = np.array([10.01000, 2.51000, 2.51000])

# convert the vector to a diagonal matrix/
cellmat = np.diag(cell)

# fractional to absolute coordinate
cagepos = np.array(cages["cagepos"]) @ cellmat
print("Centers of the cages")
print(cagepos)

# rings is a list of the labels of molecules.
# Only the water molecules are labelled and the number starts from zero.
rings = cages["rings"]

for cage in cages["cages"]:
    # count the number of cycles (faces)
    print(f"{len(cage)}-hedra")
    for ringid in cage:
        vertices = rings[ringid]
        print(f"{len(vertices)}-gon", vertices)
```

なお、cageプラグインが検出できる「多面体」とは以下の条件をみたすもので、幾何学的な多面体とは異なり、曲がった面を許容します。また、チャネルや細孔などの、Euler標数が2でない形状の空洞は検出しません。[MBO2007]

1. 1つの頂点を2つまたは3つの面が共有する。
2. 1つの辺を2つの面が共有する。
3. Euler標数F-E+Vが2である。ただし、F、E、Vは多面体を構成する面、辺、頂点の数である。

## References

[MBO2007] M. Matsumoto, A. Baba, and I. Ohmine, Topological building blocks of hydrogen bond network in water, J. Chem. Phys. 127, 134504 (2007). http://doi.org/10.1063/1.2772627
