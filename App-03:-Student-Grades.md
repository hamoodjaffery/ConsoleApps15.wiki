# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Student%20Grade%20Use%20Case%20Diagram.png" />

### UML: Class Diagram (16 Marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Student%20Grades%20Class%20Diagram.png" />

Example Screenshots(36 Marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Analyze%20grade%20screenshot.PNG" />
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20console%20screenshot.PNG" />
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Homepage%20screenshot.PNG" />



### Results of Unit Testing (44 Marks)
<img src="https://github.com/hamoodjaffery/ConsoleApps15/blob/master/ConsoleAppProject/Images/Student%20Grades%20unit%20testing.PNG" />

## Evaluation (20 Marks)


1. The app only displays the student's name along with their marks. Adding more details of the student like a unique id, date of birth will make the application more realistic.
2. Enum grade class was created as an extension.
3. Adding the feature of the current time & date when printing out the details will give the application a more user-friendly look.
4. For the Grade Profile, along with the percentage of students, adding what number of students has achieved a specific grade will make the application more realistic. 
5. The application is too short/limited in terms of providing the details. No subject/module details, number of students enrolled in a specific module, for what modules marks are given for, etc. As per the application's functionality, the tutor will input student marks and print out the stats or the grade profile, without any additional details mentioned above, which makes the app very basic. 