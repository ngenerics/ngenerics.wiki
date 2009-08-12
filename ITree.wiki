#summary The ITree Interface
#sidebar TableOfContents

{{{
public interface ITree<T>
{
    // Methods
    void Add(ITree<T> child);
    ITree<T> FindNode(Predicate<T> condition);
    ITree<T> GetChild(int index);
    bool Remove(ITree<T> child);

    // Properties
    T Data { get; }
    int Degree { get; }
    int Height { get; }
    bool IsLeafNode { get; }
}
}}}

A recursive definition for a tree-like data structure.  Note that some tree-like data structures (like the [RedBlackTree]) do not implement this interface since the tree structure should be hidden from the developer as to not be manipulated externally.

Data Structures implementing this interface :
  * [BinaryTree]
  * [GeneralTree]