#summary The IHeap Interface
#sidebar TableOfContents

{{{
public interface IHeap<T>
{
    // Methods
    void Add(T item);
    T RemoveRoot();

    // Properties
    T Root { get; }
}
}}}

The _IHeap{{{<T>}}}_ interface provides common operations for a [Heap] data structure.  In a [Heap], the minimum (Min-Heap) or the maximum (Max-Heap) item is always kept in the root.  

The _Add_ method adds a new item to the [Heap], while the _Root_ and _!RemoveRoot_ members provide access to the item currently in the root of the [Hea]p.  The _Root_ property is read-only in the sense that it does not modify the _[Heap]_ - similiar to the _Peek_ method on the _[IQueue IQueue<T>]_ interface.