
public class Palindrome {

	public static void main(String args[]) {
		System.out.println("" + isPalindrome1("Bitiba"));
		System.out.println("" + isPalindrome2("BitiB"));

	}

	private static boolean isPalindrome1(String word) {
		String str = "";
		for (int i = word.length() - 1; i >= 0; i--) {
			str = str + word.charAt(i);
		}
		if (str.equalsIgnoreCase(word)) {
			return true;
		} else {
			return false;
		}
	}

	private static boolean isPalindrome2(String str) {
		int n = str.length();
		for (int i = 0; i < n / 2; i++)
			if (str.charAt(i) != str.charAt(n - i - 1))
				return false;
		return true;
	}

}
