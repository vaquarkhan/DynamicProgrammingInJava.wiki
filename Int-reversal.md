- https://stackoverflow.com/questions/3806126/java-reverse-an-int-value-without-using-array




       public static int reverseInt(int original_number) {
         int reversed_number = 0;
            while (original_number > 0) {
               int last_digit = original_number % 10;
               original_number = original_number / 10;
               reversed_number = reversed_number * 10 + last_digit;    
            }
          return reversed_number;
      }
