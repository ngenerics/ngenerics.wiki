#summary The IVisitor Interface
#sidebar TableOfContents

*IVisitor{{{<T>}}}*

{{{
public interface IVisitor<T>
{
      // Methods
      void Visit(T obj);

      // Properties
      bool HasCompleted { get; }
}
}}}

Visitors implementing [IVisitor IVisitor<T>] can be used to visit all kinds of collections, being indifferent from the internal structure of the data structure visiting. It provides two methods:

  * _Visit_ performs some action on an object. For a simple example, think of a counting visitor applied to a data structure of integers and doing a += operation in the Visit method.
  * The _!HasCompleted_ property indicates whether the _Visitor_ wants to continue visiting the rest of the objects contained in the collection. This is useful for searching visitors for example, where it can stop visiting when it has found the object it's looking for. 

[http://en.wikipedia.org/wiki/Visitor_pattern More information on the Visitor pattern]