#summary The IVisitable Interface
#sidebar TableOfContents

{{{
public interface IVisitable<T>
{
      // Methods
      void Accept(IVisitor<T> visitor);
}
}}}

The Visitor pattern is probably one of the most used (and many say overrated) patterns in Computer Science. The _IVisitable{{{<T>}}}_ interface provides an interface for any collection to accept visitors - thus keeping the action performed on objects separate from the implementation of the specific data structure. For more information on Visitors, see the [IVisitor IVisitor<T>] interface.

When the Accept method is called, the collection must enumerate though all the objects contained in it and call the Visit method of the visitor on each of those. 