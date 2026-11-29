---
title: "過去問トライアル AtCoder Beginner Contest 166"
date: 2020-07-16
slug: atcoder-abc166
categories:
  - 勉強
tags:
  - AtCoder
---
ABC166のABC問題に、制限時間なしで挑戦してみました。時間はかかりましたがABCすべてにACすることができました。ABC3問を復習します。

## A - A?C
> AtCoder社は、毎週土曜日にコンテストを開催しています。コンテストにはABCとARCの2つの種類があり、毎週どちらか一方が開催されます。  
> ABCが開催された次の週にはARCが開催され、ARCが行われた次の週にはABCが開催されます。  
> 先週開催されたコンテストを表す文字列$S$が与えられるので、今週開催されるコンテストを表す文字列を出力してください。
>
> **制約**
>
> - $S$はABCまたはARC
>
> [https://atcoder.jp/contests/abc166/tasks/abc166\_a](https://atcoder.jp/contests/abc166/tasks/abc166_a)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
public class Hello
{
    public static void Main()
    {
        //入力を保持する
        var S = Console.ReadLine();
        
        if (S.Equals("ABC"))
        {
            Console.WriteLine("ARC");
            return;
        }
        if (S.Equals("ARC"))
        {
            Console.WriteLine("ABC");
            return;
        }
    }
}
```

## B - Trick or Treat
> ある街に、$N$人のすぬけ君(すぬけ君$1$、すぬけ君$2$、$\ldots$、すぬけ君$N$)が住んでいます。  
> この街には、$K$種類のお菓子(お菓子$1$、お菓子$2$、$\ldots$、お菓子$K$)が売られています。  
> お菓子$i$を持っているのは、すぬけ君$A_{i,1}, A_{i,2}, \cdots, A_{i,d_i}$の計$d_i$人です。  
> 高橋君は今からこの街を回り、お菓子を1つも持っていないすぬけ君にいたずらをします。このとき、何人のすぬけ君がいたずらを受けるでしょうか。
>
> **制約**
>
> - 入力は全て整数
> - $1 \le N \le 100$
> - $1 \le K \le 100$
> - $1 \le d_i \le N$
> - $1 \le A_{i,1} < \cdots < A_{i,d_i} \le N$
>
> [https://atcoder.jp/contests/abc166/tasks/abc166\_b](https://atcoder.jp/contests/abc166/tasks/abc166_b)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
public class Hello
{
    public static void Main()
    {
        //入力を保持する
        var NK = Console.ReadLine().Split().Select(e => int.Parse(e)).ToArray();
        //すぬけ君の数
        var N = NK[0];
        //お菓子の種類
        var K = NK[1];
        var candyFlgs = new bool[N + 1];
        //K種のお菓子分入力を受ける
        for(var n = 0;n < K; n++)
        {
            //お菓子を持っている人数分ループを実施する
            var loop = int.Parse(Console.ReadLine());
            //お菓子を持っている個人の配列を保持する
            var people = Console.ReadLine().Split().Select(e => int.Parse(e)).ToArray();
            for( var l = 0; l < loop; l++)
            {
                //お菓子を持っているすぬけ君をtrueとする
                candyFlgs[people[l]] = true;
            }
        }
        var ans =0;
        //お菓子を持っていないすぬけ君の数を数える
        for(var indx = 1;indx < candyFlgs.Length;indx++)
        {
            if(candyFlgs[indx] == false)
            {
                ans++;
            }
        }
        Console.WriteLine(ans);
    }
}
```

## C - Peaks
> AtCoder丘陵には$N$個の展望台があり、展望台$i$の標高は$H_i$です。また、異なる展望台どうしを結ぶ$M$本の道があり、道$j$は展望台$A_j$と展望台$B_j$を結んでいます。  
> 展望台$i$が良い展望台であるとは、展望台$i$から一本の道を使って辿り着けるどの展望台よりも展望台$i$の方が標高が高いことをいいます。  
> 展望台$i$から一本の道を使って辿り着ける展望台が存在しない場合も、展望台$i$は良い展望台であるといいます。  
> 良い展望台がいくつあるか求めてください。
>
> **制約**
>
> - $2 \le N \le 10^5$
> - $1 \le M \le 10^5$
> - $1 \le H_i \le 10^9$
> - $1 \le A_i, B_i \le N$
> - $A_i \neq B_i$
> - 同じ展望台の組を結ぶ道が複数あることもある。
> - 入力中の値はすべて整数である。
>
> [https://atcoder.jp/contests/abc166/tasks/abc166\_c](https://atcoder.jp/contests/abc166/tasks/abc166_c)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
public class Hello
{
    public static void Main()
    {
        
        var NM = Console.ReadLine().Split().Select(e => int.Parse(e)).ToArray();
        //展望台の数
        var N = NM[0];
        //道の数
        var M = NM[1];
        //高さを高さ配列に保持する
        var height = Console.ReadLine().Split().Select(e => int.Parse(e)).ToArray();
        var conn = new Dictionary<int,List<int>>();
        //pathをもたない展望台を記録するための配列
        var havePath = new bool[N];
        for(int num = 0;num < M;num++)
        {
            //pathの入力
            var path = Console.ReadLine().Split().Select(e => int.Parse(e)).ToArray();
            var A = path[0];
            var B = path[1];
            //起点となる展望台がすでに存在すれば行き先を追加
            // 存在しなければ生成する
            if(!conn.ContainsKey(A))
            {
                conn[A] = new List<int>();
                conn[A].Add(B);
            }
            else
            {
                conn[A].Add(B);
            }
            if(!conn.ContainsKey(B))
            {
                conn[B] = new List<int>();
                conn[B].Add(A);
            }
            else
            {
                conn[B].Add(A);
            }
            //行き先をもつ展望台を記録する
            havePath[A-1]=true;
            havePath[B-1]=true;
        }
        var ans = 0;
        //生成したDictionaryをすべてループする
        foreach(var c in conn)
        {
            //Keyとなる展望台の標高を保持する
            var heightNow = height[c.Key-1];
            var flg = true;
            foreach(var val in c.Value)
            {
                //標高が他の展望台以下であるなら回答になりえない
                if(heightNow <= height[val-1])
                {
                    flg =false;
                    break;
                }
            }
            if(flg)
            {
                ans++;
            }
        }
        Console.WriteLine(ans + havePath.Count(e => e == false));
    }
}
```
