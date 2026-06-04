*KOMNUM CODE*

```c
#include <stdio.h>
#include <stdlib.h>

#define NUM_SEGMENTS 24
#define NUM_POINTS (NUM_SEGMENTS + 1)

// Function Prototypes
void inputDataset(double data[]);
double singleTrapezoidalRule(double data[], double total_span);
double multipleTrapezoidalRule(double data[], double h);
double simpsonOneThirdRule(double data[], double h);
double simpsonThreeEighthRule(double data[], double h);

int main() {
    double energy_readings[NUM_POINTS];
    double h = 1.0; // Step size is 1 hour
    
    double total_span = NUM_SEGMENTS * h; // (b - a) = 24 hours total
    int choice;

    printf("=========================================================\n");
    printf("     Power to Energy Integration Toolkit (24 Segments)   \n");
    printf("=========================================================\n");

    printf("First, let's load your 25 data points (Hour 00:00 to Next Day 00:00).\n");
    inputDataset(energy_readings);

    do {
        printf("\n=========================================================\n");
        printf(" Select the Numerical Integration Method:\n");
        printf(" 1. Single Trapezoidal Rule (Calculates using end-points only)\n");
        printf(" 2. Multiple-Segment Trapezoidal Rule\n");
        printf(" 3. Multiple Simpson's 1/3 Rule\n");
        printf(" 4. Composite Simpson's 3/8 Rule\n");
        printf(" 5. Input a New Dataset\n");
        printf(" 6. Exit\n");
        printf("---------------------------------------------------------\n");
        printf("Enter your choice (1-6): ");
        
        while (scanf("%d", &choice) != 1) {
            printf("Invalid choice. Please enter a number between 1 and 6: ");
            while (getchar() != '\n');
        }

        printf("---------------------------------------------------------\n");

        switch (choice) {
            case 1:
                // Corrected to reflect the single-interval (b-a) logic from your slide
                printf("Result (Single Trapezoidal): %.4lf MWh\n", singleTrapezoidalRule(energy_readings, total_span));
                break;
            case 2:
                printf("Result (Multiple Trapezoidal): %.4lf MWh\n", multipleTrapezoidalRule(energy_readings, h));
                break;
            case 3:
                printf("Result (Simpson's 1/3): %.4lf MWh\n", simpsonOneThirdRule(energy_readings, h));
                break;
            case 4:
                printf("Result (Simpson's 3/8): %.4lf MWh\n", simpsonThreeEighthRule(energy_readings, h));
                break;
            case 5:
                inputDataset(energy_readings);
                break;
            case 6:
                printf("Exiting program. Good luck with your analysis report!\n");
                break;
            default:
                printf("Invalid choice! Please select an option from 1 to 6.\n");
        }
    } while (choice != 6);

    return 0;
}

void inputDataset(double data[]) {
    printf("\nPlease enter the power readings (in MW) for each hour:\n");
    for (int i = 0; i < NUM_POINTS; i++) {
        if (i == 24) {
            printf(" Hour 24 (00:00 Next Day): ");
        } else {
            printf(" Hour %02d (00:00 + %d hr): ", i, i);
        }
        
        while (scanf("%lf", &data[i]) != 1) {
            printf(" Invalid input. Please enter a numerical value: ");
            while (getchar() != '\n');
        }
    }
    printf("\n>>> Dataset successfully loaded! <<<\n");
}

// 1. FIXED: Single Trapezoidal Rule using slide formula: Area = (b - a) * [f(a) + f(b)] / 2
double singleTrapezoidalRule(double data[], double total_span) {
    double f_a = data[0];              // Hour 00:00
    double f_b = data[NUM_POINTS - 1]; // Hour 24:00 (Next day)
    return total_span * ((f_a + f_b) / 2.0);
}

// 2. Multiple-Segment Trapezoidal Rule
double multipleTrapezoidalRule(double data[], double h) {
    double sum = data[0] + data[NUM_POINTS - 1];
    for (int i = 1; i < NUM_POINTS - 1; i++) {
        sum += 2.0 * data[i];
    }
    return (h / 2.0) * sum;
}

// 3. Multiple Simpson's 1/3 Rule
double simpsonOneThirdRule(double data[], double h) {
    double sum = data[0] + data[NUM_POINTS - 1];
    for (int i = 1; i < NUM_POINTS - 1; i++) {
        if (i % 2 == 0) {
            sum += 2.0 * data[i]; 
        } else {
            sum += 4.0 * data[i]; 
        }
    }
    return (h / 3.0) * sum;
}

// 4. Composite Simpson's 3/8 Rule
double simpsonThreeEighthRule(double data[], double h) {
    double sum = data[0] + data[NUM_POINTS - 1];
    for (int i = 1; i < NUM_POINTS - 1; i++) {
        if (i % 3 == 0) {
            sum += 2.0 * data[i]; 
        } else {
            sum += 3.0 * data[i]; 
        }
    }
    return (3.0 * h / 8.0) * sum;
}
```
