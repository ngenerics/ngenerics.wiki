The IMathematicalMatrix Interface
---------------------------------

*IMathematicalMatrix*

```c#
public interface IMathematicalMatrix : IMatrix<double>
{
    // Methods
    IMathematicalMatrix Add(IMathematicalMatrix matrix);
    IMathematicalMatrix Adjoint();
    IMathematicalMatrix Concatenate(IMathematicalMatrix rightMatrix);
    double Determinant();
    IMathematicalMatrix Inverse();
    IMathematicalMatrix Minor(int row, int column);
    IMathematicalMatrix Multiply(IMathematicalMatrix matrix);
    IMathematicalMatrix Multiply(double number);
    void MultiplyColumn(int column, double number);
    void MultiplyRow(int row, double number);
    IMathematicalMatrix Negate();
    IMathematicalMatrix Subtract(IMathematicalMatrix matrix);
    IMathematicalMatrix Transpose();

    // Properties
    bool IsSingular { get; }
    bool IsSymmetric { get; }
}
```

The IMathematicalMatrix provides an interface for a [[Linear Algebra|http://en.wikipedia.org/wiki/Linear_algebra]] matrix.

The members should provide the following functionality :
  * Adjoint: Calculate the adjoint of the matrix.
  * Concatenate: Concatenate two matrices horizontally.
  * Determinant: Calculate the determinant of the matrix.
  * Inverse: Calculate the inverse of the matrix.
  * Negate: Invert the matrix by multiplying it with -1.
  * Minus: Subtract one matrix from another.
  * Plus: Add one matrix to another.
  * Times: Multiply a matrix either with a constant, or with another matrix.
  * Transpose: Obtain the [[transpose|http://en.wikipedia.org/wiki/Transpose]] of a matrix.
  * !IsSymmetric : Test whether a [[is symmetric|http://en.wikipedia.org/wiki/Symmetric_matrix matrix]], or not.

