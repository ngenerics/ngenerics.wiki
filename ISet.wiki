#summary The ISet Interface
#sidebar TableOfContents

{{{
public interface ISet
{
    // Methods
    ISet Difference(ISet set);
    ISet Intersection(ISet set);
    ISet Inverse();
    bool IsEqual(ISet set);
    bool IsProperSubsetOf(ISet set);
    bool IsProperSupersetOf(ISet set);
    bool IsSubsetOf(ISet set);
    bool IsSupersetOf(ISet set);
    ISet Union(ISet set);
}
}}}

Provides an interface for a Set type data structure.  

For more information on sets, see [http://en.wikipedia.org/wiki/Set_%28computer_science%29 Wikipedia].

Data Structures Implementing this interface :
  * [PascalSet]