
#include <iostream>
#include <vector>
#include <iomanip>

using namespace std;

double getGradePoint(const string& grade)
 {
    if (grade == "A" || grade == "a") 
	{
        return 4.0;
    } 
    else if (grade == "B" || grade == "b") 
	{
        return 3.0;
    } 
    else if (grade == "C" || grade == "c") 
	{
        return 2.0;
    } 
    else if (grade == "D" || grade == "d") 
	{
        return 1.0;
    } 
    else if (grade == "F" || grade == "f") 
	{
        return 0.0;
    } 
    else 
	{
        return -1.0;
    }
}

int main() 
{
    int numCourses;

    cout << "Enter number of courses: ";
    cin >> numCourses;

    vector<string> grades(numCourses);
    vector<int> credits(numCourses);

    double totalCredits = 0.0;
    double totalGradePoints = 0.0;

    for (int i = 0; i < numCourses; i++) 
	{
        cout << "\nCourse " << i + 1 << ":\n";

        cout << "Enter grade (A/B/C/D/F): ";
        cin >> grades[i];

        cout << "Enter credit hours: ";
        cin >> credits[i];

        double gradePoint = getGradePoint(grades[i]);

        if (gradePoint == -1.0) 
		{
            cout << "Invalid grade entered! Please restart.\n";
            return 1;
        }

        totalCredits += credits[i];
        totalGradePoints += gradePoint * credits[i];
    }

    double cgpa;

    if (totalCredits == 0) 
	{
        cgpa = 0;
    } 
    else 
	{
        cgpa = totalGradePoints / totalCredits;
    }

    cout << "\n--- Course Summary ---\n";

    for (int i = 0; i < numCourses; i++) 
	{
        cout << "Course " << i + 1
             << " | Grade: " << grades[i]
             << " | Credits: " << credits[i] << endl;
    }

    cout << "\nTotal Credits: " << totalCredits << endl;

    cout << fixed << setprecision(2);
    cout << "Final CGPA: " << cgpa << endl;

    return 0;
}
