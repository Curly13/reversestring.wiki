
import java.util.Scanner;

  class Solution
{
  
  public static void main(String[] args)     
 { 
 int i;
   Scanner scanner =new Scanner(System.in); 
   String s=scanner.nextLine();
   System.out.println("Given String:"+s);
   char reverse[] =s.toCharArray();
   System.out.println("reverse the string:");
   for( i=reverse.length-1;i>=0;i--)
   { System.out.print(""+reverse[i]);}
  }

}
 

toCharArray() is used to make the string to array
 charAt() is used for string to represent the array 
for example :
  charAt(0): represent the first char of the string