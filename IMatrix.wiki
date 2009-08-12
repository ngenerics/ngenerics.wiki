#summary The IMatrix Interface
#sidebar TableOfContents

{{{
public interface IMatrix<T>
{
    // Methods
    void AddColumn();
    void AddColumn(params T[] values);
    void AddColumns(int columnCount);
    void AddRow();
    void AddRow(params T[] values);
    void AddRows(int rowCount);
    T[] GetColumn(int columnIndex);
    T[] GetRow(int rowIndex);
    IMatrix<T> GetSubMatrix(int rowStart, int columnStart, int rowCount, int columnCount);
    void InterchangeColumns(int firstColumn, int secondColumn);
    void InterchangeRows(int firstRow, int secondRow);
    void Resize(int newNumberOfRows, int newNumberOfColumns);

    // Properties
    int Columns { get; }
    bool IsSquare { get; }
    T this[int i, int j] { get; set; }
    int Rows { get; }
}
}}}

Provides common operations for a matrix (2-D) type data structure.

 

 