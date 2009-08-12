#summary The Bag data structure
#sidebar TableOfContents

{{{
public class Bag<T> : IVisitableCollection<T>, IBag<T>
{
      // Methods      
      public void Accept(IVisitor<KeyValuePair<T, int>> visitor);      
      public void Add(T item, int amount);      
      public Bag<T> Difference(Bag<T> bag);
      public IEnumerator<KeyValuePair<T, int>> GetCountEnumerator();
      public IEnumerator<T> GetEnumerator();
      public Bag<T> Intersection(Bag<T> bag);
      public bool IsEqual(Bag<T> bag);
      public static Bag<T> operator +(Bag<T> b1, Bag<T> b2);
      public static Bag<T> operator *(Bag<T> b1, Bag<T> b2);
      public static Bag<T> operator -(Bag<T> b1, Bag<T> b2);      
      public bool Remove(T item, int max);            
      public Bag<T> Union(Bag<T> bag);
      // ...


      // Properties      
      public int this[T item] { get; }
      // ....     
} 
}}}

A _Bag_ is a data structure containing any amount of elements. It differs from a set in that it allows multiple instances of items to be contained in the collection, and is thus more geared towards "counting" items. The _Bag_ data structure contained in this library is implemented by using a _Dictionary{<T, int>_ data structure, keeping a reference to the number of items contained in the _Bag_.

The _Bag_ class is implemented using a _Dictionary<!KeyType, int>_ object where the object gets hashed with a counter representing the amount of specific items contained in the Bag. The standard operations are implemented:

  * _Intersection_ - Returns a _Bag_ containing items contained in both Bags.
  * _Union_ - Returns a _Bag_ with all the items in both Bags.
  * _Difference_ - "Subtract" one _Bag_ from another. This operation subtracts the number of items contained in the other _Bag_ on the applied _Bag_.