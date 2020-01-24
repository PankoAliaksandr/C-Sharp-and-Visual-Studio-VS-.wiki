# Motivation
C# delegates are powerful way to use function-type parameter. This allows you to make the algorithm much more flexible.
The example below shows, how comparison condition (greater, smaller, alphabetical order....) can be passed as a parameter into Bubble sort algorithm


```C#
using System;
class DelegateSample
{

  public delegate bool ComparisonHandler(int first, int second);

  public static void BubbleSort(
      int[] items, ComparisonHandler comparisonMethod)
  {
      int i;
      int j;
      int temp;

      for (i = items.Length - 1; i >= 0; i--)
      {
          for (j = 1; j <= i; j++)
          {
              if (comparisonMethod(items[j - 1], items[j]))
              {
                  temp = items[j - 1];
                  items[j - 1] = items[j];
                  items[j] = temp;
              }
          }
      }
  }

  public static bool GreaterThan(int first, int second)
  {
      return first > second;
  }

  public static bool AlphabeticalGreaterThan(                     
      int first, int second)                                      
  {                                                               
      int comparison;                                             
      comparison = (first.ToString().CompareTo(                   
          second.ToString()));                                    
                                                                  
                                                                  
      return comparison > 0;                                      
  }                                                               


  
  static void Main(string[] args)
  {

      int i;
      int[] items = new int[5];

      for (i=0; i<items.Length; i++)
      {
          Console.Write("Enter an integer: ");
          items[i] = int.Parse(Console.ReadLine());
      }

        BubbleSort(items, AlphabeticalGreaterThan);                

      
   for (i = 0; i < items.Length; i++)
      {
          Console.WriteLine(items[i]);
      }
  }
}
```
# Explanations:
```C# public delegate bool ComparisonHandler(int first, int second); ```
* Now **DelegateSample.ComparisonHandler** is a new type. Now we know that every object of this type(method with parameters **(1)** (int first, int second) and which returns "bool") can be used instead where parameter of type "ComparisonHandler" is placed.

```C# public static void BubbleSort(int[] items, ComparisonHandler comparisonMethod)```

* This line indicates that the algorithm needs 2 parameters: 
1. items to sort (array of type int)
2. sorting method (method with has 2 params of type **(1)** and returns "bool")

