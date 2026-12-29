#include <stdio.h>
#include <math.h>

int main()
{
    float n1, n2, result;
    char op;

  printf("please enter the first number, the operation and the second number: ");
    scanf("%f %c %f", &n1, &op, &n2);

  switch (op) {
        case '+':
            result = n1 + n2;
            printf("the result is %f\n", result);
            break;

  case '-':
            result = n1 - n2;
            printf("the result is %f\n", result);
            break;

  case '*':
            result = n1 * n2;
            printf("the result is %f\n", result);
            break;

  case '/':
            if (n2 != 0) {
                result = n1 / n2;
                printf("the result is %f\n", result);
            } else {
                printf("error: division by zero\n");
            }
            break;

  case '%':
            result = fmod(n1, n2);
            printf("the result is %f\n", result);
            break;

        default:
            printf("invalid operation, please check the operator\n");
    }

    return 0;
}
