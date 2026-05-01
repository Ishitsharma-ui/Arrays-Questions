# Arrays Questions 

import java.util.Scanner;

public class ArraysQuestion1 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Take size of array
        int size = sc.nextInt();
        int numbers[] = new int[size];

        // Input elements
        for (int i=0; i<size; i++) {
            numbers[i] = sc.nextInt();
        }

        // Assume first element is max and min
        int max = numbers[0];
        int min = numbers[0];

        // Traverse array
        for(int i=0; i<size; i++) {
            if (numbers[i] > max) {
                max = numbers [i];
                }
            if (numbers[i] < min) {
                min = numbers [i];
            }
            }
        

        // Output
        System.out.println("Maximum: " + max);
        System.out.println("Minimum: " + min);
}
}
