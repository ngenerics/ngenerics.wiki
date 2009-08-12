#summary The IBag Interface
#sidebar TableOfContents

{{{
public interface IBag<T>
{
    // Methods
    void Add(T item, int amount);
    IBag<T> Difference(IBag<T> bag);
    IBag<T> Intersection(IBag<T> bag);
    bool IsEqual(IBag<T> bag);
    bool Remove(T item, int max);
    IBag<T> Union(IBag<T> bag);

    // Properties
    int this[T item] { get; }
}
}}}

An interface used by the Bag data structure.  A bag is a collection of items, where multiples can occur.  It corresponds to the mathematical notation of a bag, and supports the mathematical operations _Difference_, _Intersection_ and _Union_.

The indexer provides a count of the number of items that matches _item_ (the number of occurrences of _item_ in the bag).
 