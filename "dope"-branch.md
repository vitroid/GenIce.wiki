Ions can now be doped into hydrogen-ordered ice (such as ice 2 and ice 8) with the `dope` branch.
For example, to dope ions in ice 2, first use genice to create the structure of ice 2.

    genice 2 > 2.gro

And dope ions with `analice`.

    analice 2.gro -c 0=NH4 -a 5=F > doped.gro

Here 0th and 5th water molecules will be replaced by NH4 (united atom) and F ions, respectively.
You will see the following message during the process.

```
INFO   Anionize: {5: 'F'}.
INFO   Cationize: {0: 'NH4'}.
INFO   Number of inverted bonds by forced doping: 8
```

Here 8 hydrogen bonds were reversed to implant the ions. To dope ions in hydrogen-ordered ice, some hydrogen bonds must be reversed, and the number depends on where and how many ions are doped. We have implemented a (quite elaborate) algorithm that minimizes the number of reversed hydrogen bonds.

(You can use the `genice` command to dope ions in hydrogen-disordered ice.)

`dope` branch is available [here](https://github.com/vitroid/GenIce/tree/dope) and will be merged to the `master` branch soon.

----

`dope`ブランチで、水素秩序氷(氷2や氷8)にもイオンをドープできるようになりました。
例えば、氷2にイオンをドープする場合には、まずgeniceで氷2の構造を作ります。

    genice 2 > 2.gro

この構造に対して、analiceでドープします。

    ./analice.x 2.gro -c 0=NH4 -a 5=F > doped.gro

途中、以下のようなメッセージが表示されます。

```
INFO   Anionize: {5: 'F'}.
INFO   Cationize: {0: 'NH4'}.
INFO   Number of inverted bonds by forced doping: 8
```
イオンを埋めこむために、8本の水素結合が反転されました。水素秩序氷にイオンをドープするためには、かならず一部の水素結合を反転して無秩序化する必要がありますが、その本数はイオンをドープする場所と個数に依存します。ここでは、反転する水素結合数が最小で済むような(かなり凝った)アルゴリズムを実装しています。

(水素無秩序氷にイオンをドープする場合はgeniceコマンドだけで作業することもできます。)

`dope`ブランチは[ここ](https://github.com/vitroid/GenIce/tree/dope)からダウンロードできます。近いうちに`master`に統合します。
