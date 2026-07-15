import java.util.*;

public class Table {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int size;

        // Get array size
        while (true) {
            System.out.print("Enter array size (for PxP array): ");

            if (sc.hasNextInt()) {
                size = sc.nextInt();

                if (size > 0) {
                    break;
                } else {
                    System.out.println("Enter a valid size.");
                }
            } else {
                System.out.println("Invalid input.");
                sc.next();
            }
        }

        int[][] arr = new int[size][size];

        // Get array elements
        System.out.println("\nEnter " + (size * size) + " even numbers between 2 and 16:");

        for (int i = 0; i < size; i++) {
            for (int j = 0; j < size; j++) {

                while (true) {

                    if (sc.hasNextInt()) {
                        int num = sc.nextInt();

                        if (num >= 2 && num <= 16 && num % 2 == 0) {
                            arr[i][j] = num;
                            break;
                        } else {
                            System.out.print("Enter an even number between 2 and 16: ");
                        }
                    } else {
                        System.out.print("Invalid input. Enter again: ");
                        sc.next();
                    }
                }
            }
        }

        // Display table
        System.out.println("\nGenerated 2D array:");
        printTable(arr, -1);

        int highlight;

        // Get highlight number
        while (true) {
            System.out.print("\nEnter a number to highlight (even number 2-16): ");

            if (sc.hasNextInt()) {
                highlight = sc.nextInt();

                if (highlight >= 2 && highlight <= 16 && highlight % 2 == 0) {
                    break;
                } else {
                    System.out.println("Enter a valid even number.");
                }
            } else {
                System.out.println("Invalid input.");
                sc.next();
            }
        }

        System.out.println("\nArray with " + highlight + " highlighted:");

        int count = printTable(arr, highlight);

        System.out.println("\nNumber " + highlight + " appeared " + count + " time(s)");

        sc.close();
    }

    public static int printTable(int[][] arr, int highlight) {

        int n = arr.length;
        int count = 0;

        // Column headings
        System.out.print("    ");
        for (int i = 0; i < n; i++) {
            System.out.printf("%5s", String.format("%02d", i));
        }
        System.out.println();

        // Top border
        System.out.print("   +");
        for (int i = 0; i < n; i++) {
            System.out.print("----+");
        }
        System.out.println();

        // Table
        for (int i = 0; i < n; i++) {

            System.out.printf("%02d |", i);

            for (int j = 0; j < n; j++) {

                if (arr[i][j] == highlight) {
                    System.out.printf("[%2d]|", arr[i][j]);
                    count++;
                } else {
                    System.out.printf(" %2d |", arr[i][j]);
                }
            }

            System.out.println();

            System.out.print("   +");
            for (int j = 0; j < n; j++) {
                System.out.print("----+");
            }
            System.out.println();
        }

        return count;
    }
}
