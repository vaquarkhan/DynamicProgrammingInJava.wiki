Below is the example of the code snippet which needs the help

Example:

			[1,2,3,4,5]
			
if the chunk size is 1, 
            
                [1,2,3,4,5]
if the chunk size is 2, 
        
               [1,2] and [3,4] and [5]

if the chunk size is 3, 
      
              [1,2,3] and [4,5]

if the chunk size is 4,

             [1,2,3,4] and [5]


- https://www.codechef.com/DI15R080/problems/MINMAXTF


-------------------------------


             import java.util.Arrays;

                    public class ArrayChunk {

                        	public static void main(String[] args) {
                 		int [] orignal ={1,2,3,4,5};
		                splitArray(1,orignal);
		                //
		               System.out.println("======================");
		               splitArray(2,orignal);
		               //
		              System.out.println("======================");
		              splitArray(3,orignal);
		              //
		             System.out.println("======================");
		             splitArray(4,orignal);
                         }

	             private static void splitArray(int chunk,int [] inputArray) {
		                   for (int i = 0; i < inputArray.length; i += chunk) {
			                  System.out.println(Arrays.toString(Arrays.copyOfRange(inputArray, i, Math.min(inputArray.length, i + chunk))));
		                      }
	                }
            }

