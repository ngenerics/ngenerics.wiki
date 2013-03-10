The Binary Tree data structure
------------------------------

```c#
public class BinaryTree<T> : IVisitableCollection<T>, ITree<T>
{
      // Methods
      public void Add(BinaryTree<T> subtree);
      public virtual void breadthFirstTraversal(IVisitor<T> visitor);
      public virtual void 
             DepthFirstTraversal(OrderedVisitor<T> orderedVisitor);
      public BinaryTree<T> GetChild(int index);
      public bool Remove(BinaryTree<T> child);
      public virtual void RemoveLeft();
      public virtual void RemoveRight();

      // ...

      // Properties
      public virtual T Data { get; set; }
      public int Degree { get; }
      public virtual int Height { get; }
      public virtual bool IsLeafNode { get; }
      public BinaryTree<T> this[int i] { get; }
      public virtual BinaryTree<T> Left { get; set; }
      public virtual BinaryTree<T> Right { get; set; }
      
      // ...
}
```

A binary tree is a special kind of tree where each node in the tree has a maximum of two child nodes. The _BinaryTree<T>_ class contains pointers to a maximum of two child nodes. The _BreadthFirstTraversal_ and _DepthFirstTraversal_ methods provide the specified access to given Visitors. Depth-first traversal can be done in three ways: in-order, post-order, or pre-order, where in-order is only applicable to binary trees.

The _Height_ property works by recursively counting the number of levels in this binary tree and below. Since each child of a _BinaryTree_ is a _BinaryTree_ itself, each child has its own height. 

See [[this blog post|http://riaanhanekom.com/blog/2009/06/30/ngenerics-overview-binary-trees-and-binary-search-trees/]] and [[Wikipedia|http://en.wikipedia.org/wiki/Binary_Tree]] for more information on binary trees.