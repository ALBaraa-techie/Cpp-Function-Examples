# Cpp-Function-Examples
Simple C++ examples including: functions, function overloading, and pass-by-reference variables.
# CppFunctionExamples

## الوصف / Description
أمثلة بسيطة على C++ تشمل: الدوال، التحميل الزائد (Function Overloading)، وتمرير المتغيرات بالمرجع (Pass by Reference).  
Simple C++ examples including: functions, function overloading, and pass-by-reference variables.

## الكود / Code
```cpp
#include <iostream>
using namespace std;
 
int sum(int a, int b){
   return a+b;
}
int sum(int a,int b, int c){
   return a+b+c;
}
int UpdateScore(int &score){
   return score+=150;
}

int main(){
  int A,B,C;
  cout<<"Enter 3 numbers "<<endl;
  cin>>A>>B>>C;
  cout<<"The sum 1 = "<<sum(A,B)<<endl;
  cout<<"The sum 2 = "<<sum(A,B,C)<<endl;
  
  int TheNewScore=50;
  cout<<"pass by refrence = "<<UpdateScore(TheNewScore);
  cout<<" \n";
  cout<<"The new score = "<<TheNewScore<<endl;

   return 0;
}
