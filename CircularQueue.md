The Circular Queue data structure
---------------------------------

```c#
[Serializable]
public class CircularQueue<T> : IVisitableCollection<T>, IQueue<T>
{    
    // Methods
    public CircularQueue(int capacity);    
    public T Dequeue();
    public void Enqueue(T item);    
    public T Peek();
    public bool Remove(T item);

    // Properties
    public int Capacity { get; }
    public int Count { get; }    
}
```

A circular queue is a queue with a finite capacity.  When the number of items in the circular queue is less than the capacity, it behaves as a normal queue.  However, when the queue is full (count == capacity), new items added to the queue overwrite the older items.

For more information, see [[Wikipedia|http://en.wikipedia.org/wiki/Circular_buffer]].