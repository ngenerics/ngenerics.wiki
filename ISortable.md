 The ISortable Interface
#sidebar TableOfContents

```c#
public interface ISortable<T>
{
    // Methods
    void Sort(ISorter<T> sorter);
    void Sort(ISorter<T> sorter, IComparer<T> comparer);
    void Sort(ISorter<T> sorter, Comparison<T> comparison);
}
```

The ISortable```c#<T>``` interface works hand in hand with the [ISorter ISorter<T>] interface, providing collections not implementing IList```c#<T>``` to be sortable using an ISorter```c#<T>``` instance.
 