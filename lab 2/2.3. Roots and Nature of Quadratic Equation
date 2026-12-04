// Type Content here...
#include <stdio.h>
#include <math.h>

int main() {
    float a, b, c;
    float D, root1, root2;
    float real, imag;

    printf("Enter coefficients a, b and c: ");
    scanf("%f %f %f", &a, &b, &c);

    D = b * b - 4 * a * c;

    if (D > 0) {
        root1 = (-b + sqrt(D)) / (2 * a);
        root2 = (-b - sqrt(D)) / (2 * a);

        printf("root1 = %.2f and root2 = %.2f", root1, root2);
    }
    else if (D == 0) {
        root1 = -b / (2 * a);

        printf("root1 = root2 = %.2f", root1);
    }
    else {
        real = -b / (2 * a);
        imag = sqrt(-D) / (2 * a);

        if (imag < 0)
            imag = -imag;

        printf("root1 = %.2f+%.2fi and root2 = %.2f-%.2fi",
               real, imag, real, imag);
    }

    return 0;
}



