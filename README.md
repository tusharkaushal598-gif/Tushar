# Tushar
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

// Forward declarations
double parseExpression(const char **expr);
double parseTerm(const char **expr);
double parseFactor(const char **expr);

// Skip whitespace
void skipSpaces(const char **expr) {
    while (isspace((unsigned char)**expr)) (*expr)++;
}

// Parse numbers or parentheses
double parseFactor(const char **expr) {
    skipSpaces(expr);
    double value = 0;

    if (**expr == '(') {
        (*expr)++;  // skip '('
        value = parseExpression(expr);
        skipSpaces(expr);
        if (**expr == ')') (*expr)++;  // skip ')'
        else {
            printf("Error: Missing closing parenthesis.\n");
            exit(1);
        }
    } else if (isdigit(**expr) || **expr == '.') {
        char *end;
        value = strtod(*expr, &end);
        *expr = end;
    } else {
        printf("Error: Invalid character '%c'\n", **expr);
        exit(1);
    }

    return value;
}

// Parse * and /
double parseTerm(const char **expr) {
    double value = parseFactor(expr);
    skipSpaces(expr);

    while (*expr == '' || **expr == '/') {
        char op = **expr;
        (*expr)++;
        double nextValue = parseFactor(expr);

        if (op == '*')
            value *= nextValue;
        else {
            if (nextValue == 0) {
                printf("Error: Division by zero.\n");
                exit(1);
            }
            value /= nextValue;
        }

        skipSpaces(expr);
    }

    return value;
}

// Parse + and -
double parseExpression(const char **expr) {
    double value = parseTerm(expr);
    skipSpaces(expr);

    while (**expr == '+' || **expr == '-') {
        char op = **expr;
        (*expr)++;
        double nextValue = parseTerm(expr);

        if (op == '+')
            value += nextValue;
        else
            value -= nextValue;

        skipSpaces(expr);
    }

    return value;
}

int main() {
    char input[256];
    printf("=== Advanced C Calculator (BODMAS) ===\n");
    printf("Enter an expression (example: (5+2)*3-8/4+6):\n");
    printf(">>> ");

    if (fgets(input, sizeof(input), stdin) == NULL) {
        printf("Input error!\n");
        return 1;
    }

    const char *expr = input;
    double result = parseExpression(&expr);

    skipSpaces(&expr);
    if (*expr != '\0' && *expr != '\n') {
        printf("Error: Unexpected character '%c'\n", *expr);
        return 1;
    }

    printf("Result = %.2f\n", result);
    return 0;
}
