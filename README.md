*KOMNUM W14 CODE*
```c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>

#define NUM_SEGMENTS 24
#define NUM_POINTS (NUM_SEGMENTS + 1)

// Function Prototypes
void inputDataset(double data[]);
double riemannSum(double data[], double h, int type); // type: 1 = Left, 2 = Right
double gaussTwoPointRule(double data[], double h);
double multipleTrapezoidalRule(double data[], double h);
double simpsonThreeEighthRule(double data[], double h);

int main() {
    double energy_readings[NUM_POINTS];
    double h = 1.0; // Step size is 1 hour
    int choice;

    printf("=========================================================\n");
    printf("    Power to Energy Integration Toolkit (W14 Edition)   \n");
    printf("=========================================================\n");

    printf("First, let's load your 25 data points (Hour 00:00 to Next Day 00:00).\n");
    inputDataset(energy_readings);

    do {
        printf("\n=========================================================\n");
        printf(" Select the Numerical Integration Method:\n");
        printf(" 1. Riemann Sum (Left)\n");
        printf(" 2. Riemann Sum (Right)\n");
        printf(" 3. Gauss Quadrature (2-Points, Composite Piecewise)\n");
        printf(" 4. Multiple-Segment Trapezoidal Rule\n");
        printf(" 5. Composite Simpson's 3/8 Rule\n");
        printf(" 6. Input a New Dataset\n");
        printf(" 7. Exit\n");
        printf("---------------------------------------------------------\n");
        printf("Enter your choice (1-7): ");
        
        while (scanf("%d", &choice) != 1) {
            printf("Invalid choice. Please enter a number between 1 and 7: ");
            while (getchar() != '\n');
        }

        printf("---------------------------------------------------------\n");

        switch (choice) {
            case 1:
                printf("Result (Riemann Left): %.4lf MWh\n", riemannSum(energy_readings, h, 1));
                break;
            case 2:
                printf("Result (Riemann Right): %.4lf MWh\n", riemannSum(energy_readings, h, 2));
                break;
            case 3:
                printf("Result (Gauss 2-Points): %.4lf MWh\n", gaussTwoPointRule(energy_readings, h));
                break;
            case 4:
                printf("Result (Multiple Trapezoidal): %.4lf MWh\n", multipleTrapezoidalRule(energy_readings, h));
                break;
            case 5:
                printf("Result (Simpson's 3/8): %.4lf MWh\n", simpsonThreeEighthRule(energy_readings, h));
                break;
            case 6:
                inputDataset(energy_readings);
                break;
            case 7:
                printf("Exiting program. Good luck with your W14 analysis report!\n");
                break;
            default:
                printf("Invalid choice! Please select an option from 1 to 7.\n");
        }
    } while (choice != 7);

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

// 1 & 2. Riemann Sum (Left and Right)
double riemannSum(double data[], double h, int type) {
    double sum = 0.0;
    if (type == 1) { // Left Riemann Sum (uses points 0 to 23)
        for (int i = 0; i < NUM_SEGMENTS; i++) {
            sum += data[i];
        }
    } else { // Right Riemann Sum (uses points 1 to 24)
        for (int i = 1; i < NUM_POINTS; i++) {
            sum += data[i];
        }
    }
    return h * sum;
}

// 3. Gauss Quadrature 2-Point Rule (Composite Piecewise)
// Melakukan transformasi integral tiap segmen [x_i, x_{i+1}] ke domain [-1, 1]
// Titik evaluasi Gauss: t1 = -1/sqrt(3), t2 = 1/sqrt(3) dengan bobot w1 = 1, w2 = 1
double gaussTwoPointRule(double data[], double h) {
    double total_integral = 0.0;
    double t1 = -1.0 / sqrt(3.0);
    double t2 = 1.0 / sqrt(3.0);
    
    for (int i = 0; i < NUM_SEGMENTS; i++) {
        double y0 = data[i];
        double y1 = data[i+1];
        
        // Menggunakan interpolasi linear lokal untuk memprediksi nilai f(t) di dalam sub-interval
        // Karena data bersifat diskret, f(t) dihitung dengan pendekatan garis lurus antar jam
        double f_t1 = y0 + (t1 + 1.0) * (y1 - y0) / 2.0;
        double f_t2 = y0 + (t2 + 1.0) * (y1 - y0) / 2.0;
        
        // Bobot w1 = 1 dan w2 = 1, dikali dengan Jacobian (dx/dt = h/2)
        double segment_integral = (h / 2.0) * (1.0 * f_t1 + 1.0 * f_t2);
        total_integral += segment_integral;
    }
    return total_integral;
}

// 4. Multiple-Segment Trapezoidal Rule
double multipleTrapezoidalRule(double data[], double h) {
    double sum = data[0] + data[NUM_POINTS - 1];
    for (int i = 1; i < NUM_POINTS - 1; i++) {
        sum += 2.0 * data[i];
    }
    return (h / 2.0) * sum;
}

// 5. Composite Simpson's 3/8 Rule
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

*KOMNUM W13 CODE*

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
