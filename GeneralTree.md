The General Tree data structure
-------------------------------

```c#
public class GeneralTree<T> : IVisitableCollection<T>, ITree<T>
{
      // Methods
      public void Add(GeneralTree<T> child);
      public void breadthFirstTraversal(Visitor<T> visitor);
      public void DepthFirstTraversal(OrderedVisitor<T> orderedVisitor);
      public GeneralTree<T> GetChild(int index);
      public bool Remove(GeneralTree<T> child);
      public void RemoveAt(int index);
      public void Sort(ISorter<GeneralTree<GeneralTree<T>>> sorter);
      public void Sort(ISorter<GeneralTree<GeneralTree<T>>> sorter, IComparer<GeneralTree<T>> comparer);
      public void Sort(ISorter<GeneralTree<GeneralTree<T>>> sorter, Comparison<GeneralTree<T>> comparison);
      
      // ...

      // Properties
      public T Data { get; }
      public int Degree { get; }
      public int Height { get; }
      public virtual bool IsLeafNode { get; }
      public GeneralTree<T> this[int i] { get; }
      public GeneralTree<T>[] Ancestors { get; }
      public GeneralTree<T> Parent { get; }


      // ...
}
```

_General Trees_ is the most generic kind of tree data structure. It allows for any number of child nodes for a given node (including zero nodes, which makes it a leaf node). The _GeneralTree<T>_ class, like the _BinaryTree<T>_ class, allows for breadth-first traversal and depth-first traversal for _[[Visitors|IVisitor]]_.

The _GeneralTree_ is implemented with a list for keeping track of children (also of type _GeneralTree_). The _Height_ property works similar to the _binary tree_'s _Height_ property - it recursively counts the number of levels down the tree.

See [[this blog post|http://riaanhanekom.com/blog/2009/06/21/ngenerics-overview-generaltree-and-the-visitor-pattern/]] and [[Wikipedia|http://en.wikipedia.org/wiki/Tree_data_structure]] for more information on general trees.
