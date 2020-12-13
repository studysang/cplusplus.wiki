Powerful! Beautiful!

1.simple iteration
for(auto const &t: temp) it will no copy and just read on stack memory.

2.Some aware of bug 
double x1 = 0.3;
        double x2 = 0.1 + 0.1 + 0.1;
        cout<<"comparison operator for float type of round off (0.3==0.1+0.1+0.1) :"<<boolalpha;
        cout<<(x1==x2)<<"\n";
OUTPUT: float type of round off (0.3==0.1+0.1+0.1) :false
 warning: comparing floating point with == or != is unsafe [-Wfloat-equal]
  cout<<(x1==x2)<<"\n";

3.Basic method
#include <iostream> to use cout or cin
std:: for standard c++ library

using namespace; it is good for reducing code noise but recommended for name confliction

4.Compiler
clang
gcc
g++
Compiler Name, which version of library, Warning All, Warning for extra, Warning for float comparison, file name
g++ -std=c++11 -Wall -Wextra -Wfloat-equal test.cpp

5.what caution could be considered at declaring and initialization
a{} it will initialize 0 as default
a{2} vs (2)? if it is list type,
a{2} ==> it will set a to 2
a(2) ==> it will set a[0] = 2,  a[1] = 2; it would be garbage

don't use curl brace for list type a{} it because there is a bug with c+11

6.Some of Object orientation programming 
Abstractions
member data and operation

7.Useful tool
CMAKE for multiple files to compile and script language for building.