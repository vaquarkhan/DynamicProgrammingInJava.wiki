			import java.util.Arrays;

			public class Anagram {

				public static void main(String[] args) {
					String strOne = "rail safety";
					String strTwo = "fairy tales1";

					System.out.println(isAnagram(strOne, strTwo));
				}

				private static boolean isAnagram(String str1, String str2) {
					if(null ==str1 || null==str2) {
						return false;
					}
					
					
					if (cleanString(str1).equalsIgnoreCase(cleanString(str2))) {
						return true;
					} else {
						return false;
					}
				}

				private static String cleanString(String str) {
					if (null == str) {
						return str;
					}
					char[] charArray = str.toCharArray();
					Arrays.sort(charArray);
					return new String(charArray);

				}

			}
