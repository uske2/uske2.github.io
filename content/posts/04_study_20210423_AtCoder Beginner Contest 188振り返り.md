---
title: "AtCoder Beginner Contest 188振り返り"
date: 2021-04-23
slug: atcoder-abc188
categories:
  - 勉強
tags:
  - AtCoder
---
2021年1月10日(日)に開催されたABC188に参加しました。ABC3問を復習します。

## A - Three-Point Shot
> バスケットボールの試合が行われており、現在の両チームの得点は$X$対$Y$です。  
> ここで$X \neq Y$であることが保証されます。現在劣勢であるチームが、3ポイントシュートを一本成功させて優勢に立つことはできますか？  
> つまり、現在得点が低い側のチームが3点を得た場合、そのチームの得点が他方のチームの得点より真に高くなるかを判定してください。
>
> **制約**
>
> - $0 \le X \le 100$
> - $0 \le Y \le 100$
> - $X \neq Y$
> - $X, Y$は整数である
>
> [https://atcoder.jp/contests/abc188/tasks/abc188\_a](https://atcoder.jp/contests/abc188/tasks/abc188_a)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Hello
{
    static void Main(string[] args)
    {
        //X,Yの値を保持する
        var X_Y = Console.ReadLine().Split().Select(x => int.Parse(x)).ToArray();
        var X = X_Y[0];
        var Y = X_Y[1];
        //回答用変数
        var ans = "No";
        if (X < Y)
        {
            if (Y < X + 3)
            {
                ans = "Yes";
            }
        }
        else
        {
            if (X < Y + 3)
            {
                ans = "Yes";
            }
        }
        Console.WriteLine(ans);
    }
}
```

## B - Orthogonality
> 2つの$N$次元ベクトル$A=(A_1, A_2, A_3, \ldots, A_N), B=(B_1, B_2, B_3, \ldots, B_N)$が与えられます。$A$と$B$の内積が$0$かどうかを判定してください。  
> すなわち、$A_1B_1+A_2B_2+A_3B_3+\cdots+A_NB_N=0$かどうかを判定してください。
>
> **制約**
>
> - $1 \le N \le 100000$
> - $-100 \le A_i \le 100$
> - $-100 \le B_i \le 100$
> - 入力に含まれる値は全て整数である
>
> [https://atcoder.jp/contests/abc188/tasks/abc188\_b](https://atcoder.jp/contests/abc188/tasks/abc188_b)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Hello
{
    static void Main(string[] args)
    {
        //Nの値を保持する
        //var X_Y = Console.ReadLine().Split().Select(x => int.Parse(x)).ToArray();
        var N = int.Parse(Console.ReadLine());
        //AとBの値を保持する
        var As = Console.ReadLine().Split().Select(x => int.Parse(x)).ToArray();
        var Bs = Console.ReadLine().Split().Select(x => int.Parse(x)).ToArray();
        //Nの数分ループしてAiとBiの積の和を計算する
        var ans = 0;
        for (int i = 0; i < N; i++)
        {
            ans += As[i] * Bs[i];
        }
        if (ans == 0)
        {
            Console.WriteLine("Yes");
        }
        else
        {
            Console.WriteLine("No");
        }
    }
}
```

## C - ABC Tournament
> 選手$1$から選手$2^N$までの$2^N$人の選手がトーナメント形式のプログラミング対決をします。  
> 選手$i$のレートは$A_i$です。  
> どの2人の選手のレートも異なり、2人の選手が対戦すると常にレートが高い方が勝ちます。  
> トーナメント表は完全二分木の形をしています。  
> より正確には、このトーナメントは以下の要領で行われます。  
> $i=1,2,3,\ldots,N$について順に、以下のことが行われる。  
> 各整数$j \ (1 \le j \le 2^{N-i})$について、まだ負けたことのない選手のうち、$2j-1$番目に番号の小さい選手と$2j$番目に番号の小さい選手が対戦する。  
> 準優勝する、すなわち最後に行われる対戦において負ける選手の番号を求めてください。
>
> **制約**
>
> - $1 \le N \le 16$
> - $1 \le A_i \le 10^9$
> - $A_i$は相異なる
> - 入力に含まれる値は全て整数である
>
> [https://atcoder.jp/contests/abc188/tasks/abc188\_c](https://atcoder.jp/contests/abc188/tasks/abc188_c)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
//using System.Array;
class Hello
{
    static void Main(string[] args)
    {
        //Nの値を保持する
        var N = (int)Math.Pow(2,int.Parse(Console.ReadLine()));
        //トーナメントの右左のブロックで最強のメンバーを特定するためNの半分の値を保持する
	var half = N/2;
        var orgArray = Console.ReadLine().Split().Select(e => int.Parse(e)).ToArray();
        var aArray = new int[half];
        var bArray = new int[half];
	//全参加者の半分ずつ（トーナメントの半分ずつ）で分ける
        Array.Copy(orgArray,0,aArray,0,half);
        Array.Copy(orgArray,half,bArray,0,half);
	//各ブロックの最強メンバーを特定する
        var aMax = aArray.Max();
        var bMax = bArray.Max();
        if(aMax < bMax)
        {
	    //Bブロック(全メンバーの後半)の優勝ならAブロックの最強メンバーが優勝
            Console.WriteLine(Array.IndexOf(aArray,aMax)+1);
        }
        else
        {
	    //Aブロック(全メンバーの前半)の優勝ならBブロックの最強メンバーが優勝
            Console.WriteLine(Array.IndexOf(bArray,bMax)+1+half);
        }
    }
}
```
