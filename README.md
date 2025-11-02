update
order by
SELECT Name, InsuranceID FROM Patient;
SELECT * FROM Physician WHERE Position = 'Surgical Attending Physician';
SELECT COUNT(*) AS TotalPatients FROM Patient;
SELECT Department AS D, physiican AS P FROM Department D JOIN Affiliated_With A ON D.DepartmentID = A.DepartmentID JOIN Physician P ON A.PhysicianID = P.EmployeeID WHERE A.PrimaryAffiliation = 'Y';
SELECT PhysicianID, COUNT(PatientID) AS TotalPatientsFROM Appointment GROUP BY PhysicianID;
SELECT A.AppointmentID, P.Name AS PatientName, Ph.Name AS PhysicianName FROM Appointment A JOIN Patient P ON A.PatientID = P.PatientID JOIN Physician Ph ON A.PhysicianID = Ph.EmployeeID;
SELECT P.Name FROM Appointment A JOIN Patient P ON A.PatientID = P.PatientID GROUP BY P.Name HAVING COUNT(A.AppointmentID) > 1;
SELECT P.Name AS PatientName, M.Name AS MedicationName FROM Prescribes PR JOIN Patient P ON PR.PatientID = P.PatientID JOIN Medication M ON PR.MedCode = M.MedCode;
