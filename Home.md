Welcome to the scala-tutorial wiki!

Monads: (Most of this part of the tutorial is here http://scabl.blogspot.com.br/2013/02/monads-in-scala-1.html)

### Definition of Monad:
A monad is defined in the [wikibook](http://en.wikibooks.org/wiki/Haskell/Understanding_monads#Definition), and in Wikipedia, as having three parts:
 * A type constructor
 * A unit function, commonly called return in Haskell
 * A binding operation, commonly called >>= in Haskell

How do these elements translate into Scala? Let's examine them one by one.

```    
sealed trait Maybe[+A] {

  def flatMap[B](f: A => Maybe[B]): Maybe[B]

}

case object MaybeNot extends Maybe[Nothing] {

  override def flatMap[B](f: Nothing => Maybe[B]) = MaybeNot
}


case class Just[+A](a: A) extends Maybe[A] {

  override def flatMap[B](f: A => Maybe[B]) = f(a)

}
``` 


**Type Constructor**

In Scala, a type constructor is just the definition of a type that has a type parameter. In our case, the type definition is trait Maybe[+A]. The A is the underlying data type. The + indicates covariance, which means that if an A is a B, then a Maybe[A] is also a Maybe[B]. This is the typical type variance for a container where, once constructed, we can read out what is contained inside, but we cannot write in to the container. In other words, an immutable container.

Because MaybeNot is an empty container, we can use the same MaybeNot instance for all maybes, regardless of the type parameter. To achieve this, we make the type parameter the special Scala type Nothing, which is a sub-type of every other type. Thanks to the covariance of A in Maybe[+A], the type parameter of MaybeNot matches regardless of what is chosen for A.

We use MaybeNot here where the Haskell example uses Nothing, to avoid confusion with Scala's Nothing.
