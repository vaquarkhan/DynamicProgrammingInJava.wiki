
			public class StringCapitalization {
				// Input : vaquar khan is good developer
				// outPut: Vaquar Khan Is Good Developer
				public static void main(String[] args) {
					String input = "vaquar khan is good developer";
					System.out.println("Input="+input);
					System.out.println("Output="+capitalization(input));
				}

				public static String capitalization(String str) {
					if (null == str)
						return str;
					//
					StringBuilder capitalizedString = new StringBuilder();
					
					String[] splited = str.trim().split("\\s+");
					//
					for (String string : splited) {
						String s1 = string.substring(0, 1).toUpperCase();
						String nameCapitalized = s1 + string.substring(1);
						//
						capitalizedString.append(nameCapitalized);
						capitalizedString.append(" ");
					}
					return capitalizedString.toString().trim();
				}

			}


--------------------

 - \\\s - matches single whitespace character
 - \\\s+ - matches sequence of one or more whitespace characters.
