- https://stackoverflow.com/questions/3806126/java-reverse-an-int-value-without-using-array




       public static  int reverseInt(int input) {
	    long reversedNum = 0;
	    long input_long = input;

	    while (input_long != 0) {
	        reversedNum = reversedNum * 10 + input_long % 10;
	        input_long = input_long / 10;
	    }

	    if (reversedNum > Integer.MAX_VALUE || reversedNum < Integer.MIN_VALUE) {
	        throw new IllegalArgumentException();
	    }
	    return (int) reversedNum;
	}
