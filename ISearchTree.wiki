#summary The ISearchTree Interface
#sidebar TableOfContents

{{{
public interface ISearchTree<TKey, TValue> : IVisitableDictionary<TKey, TValue>
{
    // Properties
    KeyValuePair<TKey, TValue> Maximum { get; }
    KeyValuePair<TKey, TValue> Minimum { get; }
}
}}}

Provides common operations for search trees.

Data Structures Implementing this interface :

  * [BinarySearchTree]
  * [RedBlackTree]
  * [SplayTree]

 

 