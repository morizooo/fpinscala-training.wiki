# 2.1 速習：Scala言語
省略
# 2.2 プログラムの実行
省略
# 2.3 モジュール、オブジェクト、名前空間
省略
# 2.4 高階関数
## 2.4.1 関数型のループ
* ループを関数型で記述する場合
  * 再帰関数を使用する。
```
def factorial(n: Int): Int = {
  def go(n: Int, acc: Int): Int =
   if (n <= 0) acc else go(n-1, n*acc)
   go(n, 1) }
```
* factorial 関数の本体の中で再帰ヘルパー関数を定義しています。
  * このようなヘルパー関数では、go または loop という名前を使用するのが慣例となっています。
* この種の自己再帰は、再帰呼び出しが末尾再帰である限り、whileループに対して生成されるものと同じ種類のバイトコードとしてコンパイルされます。
  * 基本的な考え方としては、再帰呼び出しから戻った後に何もすることがない場合に、この末尾呼び出しの除去という最適化が適用されます。
    * 末尾呼び出しを使ってループを記述する際には、通常は繰り返しのたびにコールスタックフレームを消費しないループとしてコンパイルされることが前提となリます。
    * 繰り返しのたびにコールスタックフレームを消費すると、入力が大きい場合に StackOverflowErrorが発生することになります。

まずは、フィボナッチ数を求める問題を解いてみましょう。
([EXERCISE 2.1](https://github.com/morizooo/fpinscala-training/blob/master/src/main/scala/Exercise2/Exercise2.scala))

フィボナッチ数を求める式は。([こちら](https://ja.wikipedia.org/wiki/%E3%83%95%E3%82%A3%E3%83%9C%E3%83%8A%E3%83%83%E3%83%81%E6%95%B0))

 * 再帰関数を記述するときにそれが通知されるようにしたい場合は、 tailrec アノテーションを使ってコンパイラに認識させることができます。
  * このようにすると、関数の末尾呼び出しを除去できない場合にコンパイルエラーが発生するようになります。

```
def factorial(n: Int): Int = { 
 @annotation.tailrec
  def go(n: Int, acc: Int): Int =
   if (n <= 0) acc
   else go(n-1, n*acc) 
   go(n, 1)
}
```
## 2.4.2 高階関数の作成
Int => Intといった形で引数に適用する関数を引数として受け取ることができる。
下記のformatResultメソッドは高階関数と言える。
```
  def formatResult(name: String, n: Int, f: Int => Int) = { 
    val msg = "The %s of %d is %d."
    msg.format(name, n, f(n))
}
```

# 小ネタ:　コールスタックとは
* 一言で言うと、コールスタック (Call Stack)は、プログラムの実行中にサブルーチンに関する情報を格納するスタックです。
* リターンアドレスの格納
  * サブルーチンが呼び出されたとき、戻るべき命令のアドレスをどこかに記憶しておく必要がある。スタックを使ったリターンアドレスの格納は他の方法にはない利点がある。
    * 第一に、各タスクは対応するスタックを持っているので、サブルーチンは再入可能（リエントラント）、つまり複数のタスクが同時に同じサブルーチンを実行することが可能となる。
    * 第二に、再帰呼び出しが可能となるという利点がある。関数自身は再帰的に呼び出されたとしても、リターンアドレスは呼び出される度に記憶しておかなければならない。スタックを使うとこの機能が自動的にサポートされる。
     * jvmだと、goto命令でコールスタックを使って呼び出しているかがわかる。
     * つまり、再帰の場合にはこのコールスタックに呼び出し元のアドレスが残って積み上がることになる。
      * このデータが積み上がりすぎると、StackOverFlowが発生する。
* もっと詳しく知りたい方はこちら。
  * [コールスタック(wikipedia)](https://ja.wikipedia.org/wiki/%E3%82%B3%E3%83%BC%E3%83%AB%E3%82%B9%E3%82%BF%E3%83%83%E3%82%AF
)

# 小ネタ:　末尾呼び出しの除去(最適化)がされているかどうか。


末尾呼び出しの除去(最適化)がされていない場合。
対象コードは以下です。
```
object Fibonacci2 {
  def main(args: Array[String]) {
    println(fib(10))
  }
  //ダメな例　
  // 末尾呼び出しではない。(関数を呼び出す以外のこと(足し算)をしている)
  // ローカルな末尾再帰関数を使用していない
  // 大きな値を与えるとスタックオーバーフローなどになる。
  // @annotation.tailrecアノテーションをつけると末尾呼び出しを省略でない場合にコンパイルエラーとなる。
  def fib(n: Int): Int = {
    if (n == 0) 0
    else if (n == 1) 1
    else fib(n - 1) + fib(n - 2)
  }
}

```
以下、scalacした後にjavap-cをした場合。
goto命令が存在し、コールスタックが消費されていることがわかる。
```
SO38-61000:scalaTest m_dake$ javap -c Fibonacci2$.class
Compiled from "Fibonacci2.scala"
public final class Fibonacci2$ {
  public static Fibonacci2$ MODULE$;

  public static {};
    Code:
       0: new           #2                  // class Fibonacci2$
       3: invokespecial #12                 // Method "<init>":()V
       6: return

  public void main(java.lang.String[]);
    Code:
       0: getstatic     #20                 // Field scala/Predef$.MODULE$:Lscala/Predef$;
       3: aload_0
       4: bipush        10
       6: invokevirtual #24                 // Method fib:(I)I
       9: invokestatic  #30                 // Method scala/runtime/BoxesRunTime.boxToInteger:(I)Ljava/lang/Integer;
      12: invokevirtual #34                 // Method scala/Predef$.println:(Ljava/lang/Object;)V
      15: return

  public int fib(int);
    Code:
       0: iload_1
       1: iconst_0
       2: if_icmpne     9
       5: iconst_0
       6: goto          33
       9: iload_1
      10: iconst_1
      11: if_icmpne     18
      14: iconst_1
      15: goto          33
      18: aload_0
      19: iload_1
      20: iconst_1
      21: isub
      22: invokevirtual #24                 // Method fib:(I)I
      25: aload_0
      26: iload_1
      27: iconst_2
      28: isub
      29: invokevirtual #24                 // Method fib:(I)I
      32: iadd
    
```

次に末尾呼び出しの除去(最適化)がされている場合。
対象コードは以下です。
```
object Fibonacci {
  def main(args: Array[String]) {
    println(fib2(10))
  }



  //ローカルな末尾再帰関数を使用すること。
  //終了条件定義からまず定める。
  //合計値を求めるなら、accumulator、
  // 今回のようにどこかの値を求めるのであれば、prev/curと定義する。
  def fib2(n: Int): Int = {
    @annotation.tailrec
    def loop(n: Int, prev: Int, cur: Int): Int = {
      if (n == 0) prev
      else loop(n - 1, cur, prev + cur)
    }
    loop(n, 0, 1)
  }
}
```

goto命令がなく、コールスタックが消費されていないことがわかる。
```
SO38-61000:scalaTest m_dake$ javap -c Fibonacci$.class
Compiled from "Fibonacci.scala"
public final class Fibonacci$ {
  public static Fibonacci$ MODULE$;

  public static {};
    Code:
       0: new           #2                  // class Fibonacci$
       3: invokespecial #12                 // Method "<init>":()V
       6: return

  public void main(java.lang.String[]);
    Code:
       0: getstatic     #20                 // Field scala/Predef$.MODULE$:Lscala/Predef$;
       3: aload_0
       4: bipush        10
       6: invokevirtual #24                 // Method fib2:(I)I
       9: invokestatic  #30                 // Method scala/runtime/BoxesRunTime.boxToInteger:(I)Ljava/lang/Integer;
      12: invokevirtual #34                 // Method scala/Predef$.println:(Ljava/lang/Object;)V
      15: return

  public int fib2(int);
    Code:
       0: aload_0
       1: iload_1
       2: iconst_0
       3: iconst_1
       4: invokespecial #41                 // Method loop$1:(III)I
       7: ireturn
}
```
jvmの命令周りで興味がある方はこちらもどうぞ。
* [class内のメソッドだと末尾再帰最適化してくれない？（objectのメソッドだとOK）](http://komamitsu.hatenablog.com/entry/20120513/1336902933)
* [lookupswitchとtableswitchの違い](http://mikamikuh.hatenablog.com/entry/2013/07/03/230712)
  * scalaはアノテーションでtableswitchにならない場合はコンパイルエラーを発生させることができる(使う機会はあまりなさそう笑)
* [Java仮想マシン]
(https://ja.wikipedia.org/wiki/Java%E4%BB%AE%E6%83%B3%E3%83%9E%E3%82%B7%E3%83%B3)

# 2.5 多層関数：型の抽象化
* 単層関数：1つの型のデータだけを操作する関数
* 多層関数：どのような型でも動作する関数

## 2.5.1 多相関数の例 
```scala
// 配列内でStringを検索する単層関数
def findFirst(ss: Array[String], key: String): Int = {
    @annotation.tailrec
    def loop(n: Int): Int =
      if (n >= ss.length) -1
      else if (ss(n) == key) n
      else loop(n + 1)
    loop(0)
}
```

```scala
// 配列内の要素を検索する多層関数
def findFirst[A](as: Array[A], p: A => Boolean): Int = {
    @annotation.tailrec
    def loop(n: Int): Int =
      if (n >= as.length) -1
      else if (p(as(n))) n
      else loop(n + 1)
    loop(0)
}
```

## 2.5.2 無名関数を使った高階関数の呼び出し
高階関数を呼び出す際に[無名関数](https://sites.google.com/site/scalajp/home/documentation/scala-by-example/chapter5/section1)を関数を使えば、一度しか使わない関数の名前を付けなくて済む、名前の衝突を考えなくて済む等便利になる


# 2.6 型に従う実装
```scala
// 部分適用による高階関数
def partial1[A, B, C](a: A, f: (A,B) => C): B => C =
    (b: B) => f(a, b)
```

## カリー化/アンカリー化/部分適用について
* カリー化：複数の引数をとる関数を、引数が「もとの関数の最初の引数」で戻り値が
「もとの関数の残りの引数を取り結果を返す関数」であるような関数にすること（あるいはその関数のこと）である

* アンカリー化：カリー化の逆で、引数が「もとの関数の最初の引数」で戻り値が
「もとの関数の残りの引数を取り結果を返す関数」であるような関数を複数の引数をとる関数にすること

* 部分適用：一部の引数を固定化して新しい関数を作り出すこと。
間違えられやすいの概念なので(部分適用をカリー化という)注意する([参考](http://kmizu.hatenablog.com/entry/20130317/1363515568))

### カリー化のメリット

* 部分適用できるようになる
* 型推論のヒントになり、無名関数で型アノテーションが不要になる
```Scala
// 配列内の要素を検索する多層関数をカリー化
def findFirst[A](as: Array[A])(p: A => Boolean): Int = {
    @annotation.tailrec
    def loop(n: Int): Int =
      if (n >= as.length) -1
      else if (p(as(n))) n
      else loop(n + 1)
    loop(0)
}
findFirst(Array(7, 9, 13))(x => x == 13) で呼べるようになる
```
* 関数合成との組み合わせが有効
([参考](http://yuroyoro.hatenablog.com/entry/20120203/1328248662))

## 関数合成
* scalaの[ソース](https://github.com/scala/scala/blob/05016d9035ab9b1c866bd9f12fdd0491f1ea0cbb/src/library/scala/Function1.scala)
```scala
val add10 = (n:Int) => n+10
val mult2 = (n:Int) => n*2
val f = add10.andThen(mult2)
val f = add10 andThen mult2
f(1) // => 22

val add10 = (n:Int) => n+10
val mult2 = (n:Int) => n*2
val f = add10.compose(mult2)
val f = add10 compose mult2
f(1) // => 12

```

# 2.7 まとめ
* 再帰を使ってループを表現する方法
* 多層関数について実装が型によって制限されること
について確認した。

# 輪読会メモ
* [ES2015での実装](https://github.com/to4iki/prefn)

## isSortedの実装
```scala
@annotation.tailrec
def isSorted[A](as: Seq[A], gt: (A, A) => Boolean): Boolean = {
  as match {
    case a :: Nil => true
    case a :: b :: Nil => gt(b, a)
    case a :: b :: tail => gt(b, a) && isSorted(tail, gt)
  }
}

// match無し版
@annotation.tailrec
def isSorted[A](as: Array[A], gt: (A, A) => Boolean): Boolean = as.length < 2 || gt(as.tail.head, as.head) && isSorted(as.tail, gt)
```
```scala
// ネタコード
as.sortWith(gt).zipWithIndex.forall(x => x._1 == as(x._2))
if(as.length < 2) true else as.sliding(2).forall(x => gt(x(0), x(1)))
```
## カリー化
swift
```swift
func curry<A, B, C>(f: (A, B) -> C) -> A -> B -> C {
    return { (a: A) -> B -> C in
        { (b: B) -> C in f(a, b) }
    }
}

let add: (Int, Int) -> Int = { $0 + $1 }
let curried = curry(add)
let add3 = curried(3)
add3(1) // 4
add3(2) // 5
```

## 関数合成
core.clojureの実装
```clojure
(defn comp
  "Takes a set of functions and returns a fn that is the composition
  of those fns.  The returned fn takes a variable number of args,
  applies the rightmost of fns to the args, the next
  fn (right-to-left) to the result, etc."
  {:added "1.0"
   :static true}
  ([] identity)
  ([f] f)
  ([f g] 
     (fn 
       ([] (f (g)))
       ([x] (f (g x)))
       ([x y] (f (g x y)))
       ([x y z] (f (g x y z)))
       ([x y z & args] (f (apply g x y z args)))))
  ([f g & fs]
     (reduce1 comp (list* f g fs))))
```

[参考になる資料](https://speakerdeck.com/yuroyoro/guan-shu-falsehua?slide=32)