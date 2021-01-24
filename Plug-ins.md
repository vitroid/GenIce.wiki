GenIce provides a variety of features through plug-ins. There are four types of plug-ins: format, lattice, molecule, and loader, each of which is called at the appropriate time.

It is also easy to use your own plug-ins.

## Lattice plug-in

Lattice plug-ins are plug-ins that define crystal structures (Size, shape, molecular location, and binding of the unit cell). For example, to generate the structure for ice II, run the following command:

    % genice 2 > 2.gro
	
Inside GenIce, `lattices/2.py` plug-in is called to define the placement of water molecules. GenIce comes with hundreds of ice structures pre-loaded as lattice plug-ins. You can also define your own ice structure.

## Molecule plug-in

Molecule plug-ins are plug-ins that define the model of water molecules. For example, if you want to use TIP4P (4-site model) as the water molecule model, specify the molecular model with the `-w` option as follows:

    % genice CS2 -w tip4p > CS2.gro
	
The molecule plug-in is also called to specify a guest molecule for the class rate hydrate. You can also define your own molecules.

## Format plug-in

Format plug-ins are plug-ins that define output formats. For example, if you want to obtain the barycentric position and Euler angles of a water molecule instead of its atomic coordinates, specify the output format as follows:

    % genice 3 -f euler > 3.euler

Other plug-ins output analysis results instead of outputting molecular coordinates. The `_ RDF`plug-in outputs radial distribution functions between all atomic species.

    % genice 5 -f _RDF > 5.rdf

You can also implement your own output formats and analyses as plug-ins.

The format plug-in is called at each stage of the seven stages that produce the crystal structure to assemble the output data in stages. For example, if the output data is composed up to the second stage, the processing after the third stage is not performed. Each plug-in specifies what to do at each stage.

## Loader plug-in

While `genice` uses the lattice plug-in to generate a new crystal structure, `analice` reads an existing coordinate file and processes it. The loader plug-in is used by `analice` to read coordinate files of various formats.

Normally, `analice` looks at the extension of the file to load and automatically selects the plug-in type. For example, if a file with the extension `.gro` is specified, the `loaders/gro.py` plug-in is called. You can also specify the plug-in type with the `-s` option. You can also implement your own loader plug-in.

| Suffix | Plug-in | File type |
|-------|------------|------------|
| `gro`| `gro.py`   | Gromacs    |
| `mdv`| `mdv.py`   | MDView (Angstrom) |
| `mdva` | `mdva.py` | MDView (Atomic unit)|


## User-defined Plug-ins

Within the directory from which you run the `genice`/`analice` command, you can create subdirectories such as `formats/`and `molecules/` and include your own format and molecule plug-ins that GenIce can use.

----

GenIceでは、さまざまな機能をプラグインで実現しています。プラグインにはformat, lattice, molecule, loaderの4種類があり、それぞれが適切なタイミングで呼び出されます。

ユーザーが独自に作成したプラグインを利用することも容易です。

## Latticeプラグイン

結晶構造(単位胞の大きさ、形、分子の位置、結合)を定義するプラグインです。例えば、氷IIの構造を生成する場合には、次のようなコマンドを実行します。

    % genice 2 > 2.gro
	
この時、GenIce内部では、lattices/2.pyプラグインが呼び出されて、水分子の配置を定義しています。GenIceには数百種類の氷の構造があらかじめlatticeプラグインとして準備されています。また、ユーザーが独自の氷の構造を定義することもできます。

## Moleculeプラグイン

水分子のモデルを定義するプラグインです。例えば、水分子モデルとしてTIP4P (4サイトモデル)を採用したい場合には、以下のように`-w`オプションで分子モデルを指定します。

    % genice CS2 -w tip4p > CS2.gro
	
moleculeプラグインは、クラスレートハイドレートのゲスト分子を指定する場合にも呼び出されます。また、ユーザーが独自の分子を定義することもできます。

## Formatプラグイン

出力形式を定義するプラグインです。例えば、水分子の原子座標ではなく、重心位置とオイラー角を得たい場合には、次のように出力形式を指定します。

    % genice 3 -f euler > 3.euler

また、分子の座標を出力する代わりに、解析結果を出力するプラグインもあります。`_RDF`プラグインは、すべての原子種の間の動径分布関数を出力します。

    % genice 5 -f _RDF > 5.rdf

ユーザーが独自の出力フォーマットや解析手法をプラグインとして実装することも可能です。

formatプラグインは、結晶構造を生成する7つのステージの各段階で呼び出され、段階的に出力データを組みたてていきます。例えば、第2ステージまでで出力データが構成しおえた場合には、第3ステージ以降の処理は行われません。それぞれのプラグインが、そのステージでどんな処理を行うかを規定しています。

## Loaderプラグイン

`genice`がlatticeプラグインを使って結晶構造を新規に生成するのに対し、`analice`は既存の座標ファイルを読みこんで、それに対して処理を行います。`analice`がさまざまなフォーマットの座標ファイルを読み込むために利用するのがloaderプラグインです。

通常、`analice`は読み込むファイルの拡張子を見て、自動的にプラグインの種類を選びます。例えば、拡張子が`.gro`のファイルが指定された場合には、`loaders/gro.py`プラグインが呼び出されます。`-s`オプションで、プラグインの種類を明示することも可能です。また、ユーザーが独自のloaderプラグインを実装することもできます。

| 拡張子 | プラグイン名 | ファイル形式 |
|-------|------------|------------|
| `gro`| `gro.py`   | Gromacs    |
| `mdv`| `mdv.py`   | MDView (Angstrom) |
| `mdva` | `mdva.py` | MDView (Atomic unit)|


## ユーザー定義プラグイン

`genice`/`analice`コマンドを実行するディレクトリ内に、`formats/`や`molecules/`といったサブディレクトリを作り、その中に自作のformatプラグインやmoleculeプラグインを入れておくと、それらもGenIceから利用できます。

自作プラグインのプログラム方法は、プラグインの種類によってかなり違います。
	