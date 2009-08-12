#summary The IQueue Interface
#sidebar TableOfContents

{{{
public interface IQueue<T>
{
    // Methods
    T Dequeue();
    void Enqueue(T item);
    T Peek();
}
}}}

The _IQueue{{{<T>}}}_ interface provides the main operations possible on Queues.

The _Dequeue_ operation removes an item from the front of the _queue_, while the _Enqueue_ operation adds an item to the back of the _queue_.  

The _Peek_ operation is read only and returns the item (if any) in the front of the _queue_, without removing it from the _queue_.