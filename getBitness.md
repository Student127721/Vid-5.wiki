Функция вычисления разрядности ******getBitness()****** принимает на
вход два аргумента: длину исходного алфавита (srcAlphabet) и длину
кодового алфавита (codeAlphabet).
``` haxe
int getBitness(int srcAlphabet, int codeAlphabet)
{
 double bit = log(srcAlphabet) / log(codeAlphabet);
 if (bit - (int)bit != 0)
 return (int)bit + 1;
 else
 return bit;
}