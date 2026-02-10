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

int odd(int a,int b){
   return a+b;
}
int odd(int a,int b, int c){
   return a+b+c;
}
int updateScore(int &score){
   return score+=100;
}

int main(){
   system("cls");
   cout << odd(5,10) << endl;
   cout << odd(5,10,15) << endl;

   int myScore=50;
   cout << updateScore(myScore) << endl;
   cout << "My score = " << myScore;

   return 0;
}
