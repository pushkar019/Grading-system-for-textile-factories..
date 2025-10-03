# Grading-system-for-textile-factories..
#include <stdio.h>
int main() {
    float purity;
//for providing right quality of cloth//
    printf("Enter the purity percentage of the cloth: ");
    scanf("%f", &purity);

    if (purity >= 80) {
        printf("Grade: A+ \ncan move for manufacturing\n");
    } else if (purity >=50)
    {
        printf("Grade: A\nmove to repurification \n");
    } else {
        printf("Grade: C\nreject for manufacturing\n");
    }
      return 0;
}

