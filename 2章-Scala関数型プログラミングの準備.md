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