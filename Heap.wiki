#summary The Heap data structure
#sidebar TableOfContents

{{{
[Serializable]
public class Heap<T> : IVisitableCollection<T>, IHeap<T>
{
    // Methods
    public T RemoveRoot();
    public void Add(T item);	
    // ...
    
    // Properties
    public int Count { get; }    
    public T Root { get; }
    public HeapType Type { get; }
    // ...    
}
}}}

The _Heap_ data structure is a tree structure with a special property: either the smallest item (a _Min-Heap_) or the largest item (a _Max-Heap_) is contained in the root of the tree. The _Heap_ implemented in this library can either be a _Min-Heap_ or a _Max-Heap_, and is set on the constructor. For a _Max-Heap_, the _IComparer{{{<T>}}}_ instance used is wrapped in a _{{{ReverseComparer<IComparer<T>>}}}_ instance, thus reversing the comparison decision and sorting in the opposite order.

[http://en.wikipedia.org/wiki/Heap_%28data_structure%29 More information on Heaps]