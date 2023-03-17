 __________________________
|      Grade Calculator     |
|__________________________|
        | Use Case |
        |----------|
        |   Enter student marks |
        |   Calculate statistics |
        |   Calculate grade profile |


 ___________________________
|         GradeCalculator           |
|__________________________________|
| - students: List<Student> |
|__________________________________|
| + GradeCalculator() |
| + EnterStudentMarks(): void |
| + CalculateStatistics(): void |
| + CalculateGradeProfile(): void |
| - GetGrade(mark: int): string |
|__________________________________|

 __________________________________
|               Student                  |
|___________________________________|
| - id: int |
| - mark: int |
| - grade: string |
|___________________________________|
| + Student(id: int, mark: int) |
| + Id: int |
| + Mark: int |
| + Grade: string |
|___________________________________|
