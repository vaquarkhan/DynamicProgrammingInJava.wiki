			import java.util.stream.Collectors;
                        import java.util.stream.Stream;

                        /**
			 * Given a string ,return a new string with the reversed order of characters
			 * revere('apple')==='elppa' 
			 * reverse('hello')=== 'olleh'
			 *  reverse('Greetings' === '!sgniteerG'
			 * 
			 * @author vaquar khan
			 *
			 */
			public class StringReversal {

				public static void main(String[] args) {
					// Method 1
					System.out.println("================Method 1=======================");
					System.out.println(method1("apple"));
					System.out.println(method1("hello"));
					System.out.println(method1("Greetings"));
					// Mehod 2
					System.out.println("================Method 2=======================");
					System.out.println(method2("apple"));
					System.out.println(method2("hello"));
					System.out.println(method2("Greetings"));
					// Mehod 3
					System.out.println("================Method 3=======================");
					System.out.println(method3("apple"));
					System.out.println(method3("hello"));
					System.out.println(method3("Greetings"));
					// Mehod 4
					System.out.println("================Method 4=======================");
					System.out.println(method4("apple"));
					System.out.println(method4("hello"));
					System.out.println(method4("Greetings"));

				}

				private static String method1(String str) {
					if (null == str) {
						return str;
					}
					StringBuilder sb = new StringBuilder(str);
					return sb.reverse().toString();
				}

				private static String method2(String str) {
					if (null == str) {
						return str;
					}

					char[] chr = str.toCharArray();
					String str1 = "";
					for (int i = chr.length - 1; i >= 0; i--) {
						str1 += chr[i];

					}

					return str1;
				}

				private static String method3(String orig) {
					char[] s = orig.toCharArray();
					int n = s.length;
					int halfLength = n / 2;
					for (int i = 0; i < halfLength; i++) {
						char temp = s[i];
						s[i] = s[n - 1 - i];
						s[n - 1 - i] = temp;
					}
					return new String(s);
				}

				private  static String method4(String str) {
					char[] c = str.toCharArray();
					char[] r = new char[c.length];
					int end = c.length - 1;

					for (int n = 0; n <= end; n++) {
						r[n] = c[end - n];
					}

					return new String(r);
				}
                               private static String method5(String str) {
		                  return Stream.of(str)
                                         .map(word -> new StringBuilder(word)
                                         .reverse())
                                         .collect(Collectors.joining(" "));
	}
     }
