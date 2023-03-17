              +---------------------+
              |      GradeBook       |
              +---------------------+
              | -students: List<Student> |
              +---------------------+
              | +GradeBook()          |
              | +AddStudent()         |
              | +CalculateGrades()    |
              | +GetMean()            |
              | +GetMin()             |
              | +GetMax()             |
              +---------------------+
                          |
                          |
           +--------------+--------------+
           |                             |
  +---------------------+    +------------------+
  |       Student       |    |       Grade       |
  +---------------------+    +------------------+
  | -id: int            |    | -value: int      |
  | -mark: int          |    | -grade: string   |
  | -grade: string      |    +------------------+
  +---------------------+
  | +Student()          |
  | +GetMark()          |
  | +GetGrade()         |
  +---------------------+
              |
              |
              |
    +---------+---------+
    |                   |
+----------------+  +----------------+
|   ConsoleUI    |  |   FileIO        |
+----------------+  +----------------+
| -gradeBook: GradeBook  | -filePath: string |
+----------------+  +----------------+
| +DisplayMenu() |  | +SaveToFile()   |
| +DisplayGrades()|  | +LoadFromFile() |
| +DisplayStats() |  +----------------+
| +Run()         |
+----------------+
