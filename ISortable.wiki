#summary The ISortable Interface
#sidebar TableOfContents

{{{
public interface ISortable<T>
{
    // Methods
    void Sort(ISorter<T> sorter);
    void Sort(ISorter<T> sorter, IComparer<T> comparer);
    void Sort(ISorter<T> sorter, Comparison<T> comparison);
}
}}}

The ISortable{{{<T>}}} interface works hand in hand with the [ISorter ISorter<T>] interface, providing collections not implementing IList{{{<T>}}} to be sortable using an ISorter{{{<T>}}} instance.
 