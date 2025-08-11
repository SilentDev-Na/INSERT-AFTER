# Trigger: trg_AfterUpdateStudent

هذا التريجر يعمل على جدول `Students` بعد عملية تحديث (AFTER UPDATE).

## وظيفة التريجر

- يتحقق إذا تم تحديث عمود `Grade`.
- إذا تغير `Grade`، يسجل التغييرات في جدول `StudentUpdateLog`.
- يحفظ معرف الطالب (`StudentID`)، الدرجة القديمة (`OldGrade`)، والدرجة الجديدة (`NewGrade`).

## كود التريجر

```sql
CREATE TRIGGER trg_AfterUpdateStudent ON Students
AFTER UPDATE
AS
BEGIN
    IF (UPDATE(Grade))
    BEGIN
        INSERT INTO StudentUpdateLog(StudentID, OldGrade, NewGrade)
        SELECT i.StudentID, d.Grade AS OldGrade, i.Grade AS NewGrade
        FROM inserted i
        INNER JOIN deleted d ON i.StudentID = d.StudentID
    END
END
