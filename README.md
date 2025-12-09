#include<iostream>
using namespace std;
int main ()
{
int a =10, b =20, c =30;
cout<<"value of a="<<a<<endl;
cout<<"value of b="<<b<<endl;
cout<<"value of c="<<c<<endl;
return 0;
}
#include <stdio.h>
Using namespace std;
int main ()
{
    Printf ("C language is a powerful language.");
    return 0;
}
#include <iostream>
using namespace std;

int main ()
{
    int a = 5;   
    int b = 10;  
    cout << "Before swapping: a = " << a << ", b = " << b << endl;
    int temp = a;
    a = b;
    b = temp;
    cout << "After swapping: a = " << a << ", b = " << b << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main()
{
    int year = 2;          
    int months = year * 12;   
    cout << "Years = " << year << endl;
    cout << "Number of months = " << months << endl;
    return 0;
}
#include<iostream>
using namespace std;
int main()
{
    int num1, num2, sum, product;
    cout << "Enter first number: ";
    cin >> num1;
   cout << "Enter second number: ";
    cin >> num2;
   sum = num1 + num2;
    product = num1 * num2;
   cout << "Sum of the numbers = " << sum << endl;
  cout << "Product of the numbers = " << product << endl;
 return 0;
}
#include <iostream>
using namespace std;
int main()
{
    int ageYears, ageMonths;
   cout << "Enter age in years: ";
    cin >> ageYears;
   ageMonths = ageYears * 12;   
   cout << "Age in months = " << ageMonths << endl;
   return 0;
}
#include <iostream>
using namespace std;
int main()
{
    int rollNo;
    int pf, ic, cg;
    int total;
    float average;
    cout << "Enter Roll No: ";
    cin >> rollNo;
    cout << "Enter marks in Programming Fundamentals>>cin >> pf; 
   cout << "Enter marks in Introduction to Computing : ";
    cin >> ic;
   cout << "Enter marks in computing graphics: ";
    cin >> cg;
   total = pf + ic + cg;
    average = total / 3.0;   
    cout << "Roll No: " << rollNo << endl;
    cout << "Total Marks = " << total << endl;
    cout << "Average Marks = " << average << endl;
    return 0;
}
#include <iostream>
using namespace std;
        int main()
{
    float f, c;
        cout << "Enter temperature in Fahrenheit: ";
    cin >> f;
        c = (5.0 / 9.0) * (f - 32);   
        cout << "Temperature in Celsius = " << c << endl;
        return 0;
}
#include <iostream>
using namespace std;
int main()
{
    int a, b, c, d, max;
   cout << "Enter four numbers: ";
    cin >> a >> b >> c >> d;
   max = a;          
    if (b > max)
        max = b;
    if (c > max)
        max = c;
    if (d > max)
        max = d;
    cout << "Maximum number = " << max << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main()
{
    float miles = 2.5;
    float kilometers;
    kilometers = miles * 1.609;   
    cout << "Miles = " << miles << endl;
    cout << "Kilometers = " << kilometers << endl;
     return 0;
}
#include<iostream>
using namespace std;
int main()
{
    int a = 10;   
    int b = 20;   
    int average = (a + b) / 2;  
    cout << "The average is: " << average;
    return 0;
}
#include <iostream>
using namespace std;
int main()
{
    const float PI = 3.14159;   
    float r, h, volume;
    cout << "Enter radius of cylinder: ";
    cin >> r;
    cout << "Enter height of cylinder: ";
    cin >> h;
    volume = PI * r * r * h;
    cout << "Volume of the cylinder = " << volume;
    return 0;
}
#include <iostream>
using namespace std;
#definePI 3.14159 
int main ()
{
    float r, area;
    cout << "Enter radius of the circle: ";
    cin >> r;
    area = PI * r * r;   
    cout << "Area of the circle = " << area;
    return 0;
}
#include <iostream>
using namespace std;
int main ()
{
    float mm, inches;
    cout << "Enter length in millimeters: ";
    cin >> mm;
    inches = mm / 25.4;   
    cout << "Length in inches = " << inches;
    return 0;
}
#include <iostream>
using namespace std;
int main () {
    int a, b, temp;
    cout << "Enter value for a: ";
    cin >> a;
    cout << "Enter value for b: ";
    cin >> b;
    cout << "Before swapping:" << endl;
    cout << " a = " << a << endl;
    cout << " b = " << b << endl;
    temp = a;
    a = b;
    b = temp;
    cout << "After swapping:" << endl;
    cout << " a = " << a << endl;
    cout << " b = " << b << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main ()
{
    int a, b, c;
    a = b = c = 3;  
    int product = a * b * c;
    cout << "Product = " << product;
    return 0;
}
#include <iostream>
using namespace std;
int main ()
{
    float num = 15.58971;
    int integral = num;            
    float fractional = num - integral;  
    cout << "Integral part = " << integral << endl;
    cout << "Fractional part = " << fractional << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main ()
{
    int vi = 10;   
    int t = 5;     
    int s = vi * t;   
    cout << "The value of s = " << s;
    return 0;
}
#include <iostream>
using namespace std;
int main ()
{
    int age = 18;   
    int months = age * 12;        
    int days = age * 365;         
    cout << "Age in years = " << age << endl;
    cout << "Age in months = " << months << endl;
    cout << "Age in days = " << days << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main ()
{
    cout << "C:\\Windows>" << endl;        
    cout << "'P' 'A' 'K'" << endl;      
    cout << "\"Pakistan" << endl;         
    return 0;
}
#include <stdio.h>
int main ()
{
    printf("XXXXX\nXXXX\nXXX\nXX\nX\n");
    return 0;
}
#include<iostream>
using namespace std;
int main () {
   string name;
    int age;
    int height;
    string gender;
    cout<<"enter the name"<<endl;
    cin>>name;
    cout<<"enter the age"<<endl;
    cin>>age;
    cout<<"enter the height"<<endl;
    cin>>height;
    cout<<"enter the gender"<<endl;
    cin>>gender;
    return 0;
}
#include <iostream>
using namespace std;
int main() {
    float r, area, circumference;
    const float pi = 3.14159;   
    cout << "Enter the radius of the circle: ";
    cin >> r;
    area = pi * r * r;              
    circumference = 2 * pi * r;     
    cout << "Area of the circle = " << area << endl;
    cout << "Circumference of the circle = " << circumference << endl;
    return 0;
}
#include <iostream>
using namespace std;

int main() {
    int s1, s2, s3, s4, s5;
    float total, average;
    cout << "Enter marks of subject 1:"<<endl;
    cin >> s1;
    cout << "Enter marks of subject 2:"<<endl;
    cin >> s2;
    cout << "Enter marks of subject 3:"<<endl;
    cin >> s3;
    cout << "Enter marks of subject 4:"<<endl;
    cin >> s4;
    cout << "Enter marks of subject 5:"endl;
    cin >> s5;
    total = s1 + s2 + s3 + s4 + s5;   
    average = total / 5;              
    cout << "Total marks = " << total << endl;
    cout << "Average marks = " << average << endl;
    return 0;
}
#include <iostream>
#include <cmath>     
using namespace std;
int main () {
    float a, b, c, S, area;
    cout << "Enter side a: ";
    cin >> a;
    cout << "Enter side b: ";
    cin >> b;
    cout << "Enter side c: ";
    cin >> c;
    S = (a + b + c) / 2;
    area = sqrt (S * (S - a) * (S - b) * (S - c) );
    cout << "Area of the triangle = " << area << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main () {
    int rupees = 12000;
    int dollarrate = 60;
    int dollars;
    dollars = rupees / dollarrate;
    cout << "Amount in rupees = " << rupees << endl;
    cout << " Amount in dollars = " << dollars << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main () {
    int hours, minutes, seconds;
    int totalseconds;
    cout << "Enter hours: ";
    cin >> hours;
    cout << "Enter minutes: ";
    cin >> minutes;
    cout << "Enter seconds: ";
    cin >> seconds;
    totalseconds = hours * 3600 + minutes * 60 + seconds;
    cout << "Total time in seconds = " << totalseconds << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main() {
    float a, b, c, disc;
    cout << "Enter value of a: ";
    cin >> a;
    cout << "Enter value of b: ";
    cin >> b;
    cout << "Enter value of c: ";
    cin >> c;
    disc = (b * b) - (4 * a * c);   
    cout << "The value of discriminant = " << disc << endl;
    return 0;
}
#include <iostream>
using namespace std;
int main () {
    int n;
    cout << "Enter a number: ";
    cin >> n;
    if (n > 100) {
        cout << "The value of n is greater than 100." << endl;
    }
    return 0;
}
#include <iostream>
using namespace std;
int main () {
    int num;
    cout << "Enter an integer: ";
    cin >> num;
    if (num % 2 == 0) {
        cout << "The number is even." << endl;
    }
    if (num % 2! = 0) {
        cout << "The number is odd." << endl;
    }
    return 0;
}

