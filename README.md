public class Palindrome {
    public static void main(String[] args) {

        int num = 121, reverse = 0, remainder;
        int original = num;

        while (num != 0) {
            remainder = num % 10;
            reverse = reverse * 10 + remainder;
            num = num / 10;
        }

        if (original == reverse)
            System.out.println("Palindrome number");
        else
            System.out.println("Not a palindrome");
    }
}
