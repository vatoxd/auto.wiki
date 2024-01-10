#include <stdio.h>

#include <stdlib.h>

int max_2d(const int size, int array[][size]) {
	if (array == NULL) {
		return -1;
	}
	int max = array[0][0];
	for (int i = 0; i < size; i++) {
		for (int j = 0; j < size; j++) {
			if (array[i][j] > max) {
				max = array[i][j];
			}		
		}
	}
	return max;
}

//VOWELS COUNT
int vowels_count(const int rows, const int cols, char string[][cols]) {
	if (string == NULL) {
		return -1;
	}
	int count = 0;
	char vowels[] = {'a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U'};
	for (int i = 0; i < rows; i++) {
		for (int j = 0; j < cols; j++) {
			char current_char = string[i][j];
			for (int k = 0; k < sizeof(vowels) / sizeof(vowels[0]); k++) {
				if (current_char == vowels[k]) {
					count++;
					break;
				}
			}
		}
	}
return count;
}

//IS_IN_ARRAY_2D

int is_in_array_2d(const int num, const int size, int array[][size]) {
	if (array == NULL) {
		return -1;
	}
	for (int i = 0; i < size; i++) {
		for (int j = 0; j < size; j++) {
			if (array[i][j] == num) {
				return 1; // Nájdené číslo num v poli
			}
		}
	}
return 0; // Číslo num sa nenachádza v poli
}


//LARGEST LINE

int largest_line(const int size, int array[][size]) {
	if (array == NULL) {
		return -1;
	}
	int maxSum = 0; // Inicializujeme na nulu, predpokladáme, že súčet nikdy nie je negatívny
	int maxLine = 0; // Index riadku s najväčším súčtom
	for (int i = 0; i < size; i++) {
		int current = 0;
		for (int j = 0; j < size; j++) {
			current += array[i][j];
		}
		if (current > maxSum) {
			maxSum = current;
			maxLine = i;
		}
	}
	return maxLine;
}

//COUNT ZEROES

int count_zeroes_2d(const int size, int array[][size]) {
	if (array == NULL) {
		return -1;
	}
	int count = 0;
	for (int i = 0; i < size; i++) {
		for (int j = 0; j < size; j++) {
			if (array[i][j] == 0) {
				count++;
			}
		}
	}
	return count;
}


//SWAP SIGN 2D
	
void swap_sign_2d(const int size, int array[][size]) {
	if (array == NULL) {
	// Ak je vstupné pole NULL, funkcia skončí
		return;
	}
	for (int i = 0; i < size; i++) {
		for (int j = 0; j < size; j++) {
			array[i][j] = -array[i][j];
		}
	}
}

int largest_col(const int size, int array[][size]) {
    if (array == NULL) {
        return -1;
    }
    
    int max_sum = 0;
    int col = 0;
    for (int i = 0; i < size; i++) {
        int sum = 0;
        for (int j = 0; j < size; j++) {
            sum = sum + array[j][i];
        }
        if (i == 0 || sum > max_sum) {
            max_sum = sum;
            col = i;
        }
    }
    return col;
}



int main() {
	/*int array[2][2] = {{1, 2}, {0, -3}};
	printf("Max in 2D array: %d\n", max_2d(2, array));
	char strings[2][3] = {"abc", "def"};
	printf("Vowels count in 2D array of strings: %d\n", vowels_count(2, 3, strings));
	return 0;*/

	/*int array[2][2] = {{1, 0}, {0, -3}};
	// Testovanie funkcie is_in_array_2d
	printf("%d %d\n", is_in_array_2d(2, 2, array), is_in_array_2d(-3, 2, array));
	return 0;*/

	/*int array[2][2] = {{1, 0}, {0, -3}};
	printf("%d\n", largest_line(2, array));
	return 0;*/

	/*int array[2][2] = {{1, 0}, {0, -3}};
	// Testovanie funkcie count_zeroes_2d
	printf("%d\n", count_zeroes_2d(2, array));
	return 0;*/

	/*int array[2][2] = {{1, 0}, {0, -3}};
	swap_sign_2d(2, array);
	for (int i = 0; i < 2; i++) {
		for (int j = 0; j < 2; j++) {
			printf("%d ", array[i][j]);
		}
		printf("\n");
	}
	return 0;*/

	int array[2][2] = { {1,0}, {0,-3} };
	printf("%d\n", largest_col(2, array));
    
    return 0;

}
MAX_2D 

#include <stdio.h>

int max_2d(const int size, int array[][size]) {
    if (array == NULL) {
        return -1;
    }

    int max = array[0][0];

    for (int i = 0; i < size; i++) {
        for (int j = 0; j < size; j++) {
            if (array[i][j] > max) {
                max = array[i][j];
            }
        }
    }

    return max;
}


















VOWELS COUNT
int vowels_count(const int rows, const int cols, char string[][cols]) {
    if (string == NULL) {
        return -1;
    }

    int count = 0;
    char vowels[] = {'a', 'e', 'i', 'o', 'u', 'A', 'E', 'I', 'O', 'U'};

    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            char current_char = string[i][j];
            for (int k = 0; k < sizeof(vowels) / sizeof(vowels[0]); k++) {
                if (current_char == vowels[k]) {
                    count++;
                    break;
                }
            }
        }
    }

    return count;
}

int main() {
    int array[2][2] = {{1, 2}, {0, -3}};
    printf("Max in 2D array: %d\n", max_2d(2, array));

    char strings[2][3] = {"abc", "def"};
    printf("Vowels count in 2D array of strings: %d\n", vowels_count(2, 3, strings));

    return 0;
}

IS_IN_ARRAY_2D
#include <stdio.h>

int is_in_array_2d(const int num, const int size, int array[][size]) {
    if (array == NULL) {
        return -1;
    }

    for (int i = 0; i < size; i++) {
        for (int j = 0; j < size; j++) {
            if (array[i][j] == num) {
                return 1; // Nájdené číslo num v poli
            }
        }
    }

    return 0; // Číslo num sa nenachádza v poli
}

int main() {
    int array[2][2] = {{1, 0}, {0, -3}};
    
    // Testovanie funkcie is_in_array_2d
    printf("%d %d\n", is_in_array_2d(2, 2, array), is_in_array_2d(-3, 2, array));

    return 0;
}

LARGEST LINE
#include <stdio.h>

int largest_line(const int size, int array[][size]) {
    if (array == NULL) {
        return -1;
    }
    int maxSum = 0;  // Inicializujeme na nulu, predpokladáme, že súčet nikdy nie je negatívny
    int maxLine = 0; // Index riadku s najväčším súčtom

    for (int i = 0; i < size; i++) {
        int currentSum = 0;
        for (int j = 0; j < size; j++) {
            currentSum += array[i][j];
        }
        if (currentSum > maxSum) {
            maxSum = currentSum;
            maxLine = i;
        }
    }
    return maxLine;
}

int main() {
    int array[2][2] = {{1, 0}, {0, -3}};
    printf("%d\n", largest_line(2, array));

    return 0;
}

COUNT ZEROES

#include <stdio.h>

int count_zeroes_2d(const int size, int array[][size]) {
    if (array == NULL) {
        return -1;
    }

    int count = 0;

    for (int i = 0; i < size; i++) {
        for (int j = 0; j < size; j++) {
            if (array[i][j] == 0) {
                count++;
            }
        }
    }

    return count;
}

int main() {
    int array[2][2] = {{1, 0}, {0, -3}};
    
    // Testovanie funkcie count_zeroes_2d
    printf("%d\n", count_zeroes_2d(2, array));

    return 0;
}

SWAP SIGN 2D
#include <stdio.h>

void swap_sign_2d(const int size, int array[][size]) {
    if (array == NULL) {
        // Ak je vstupné pole NULL, funkcia skončí
        return;
    }

    for (int i = 0; i < size; i++) {
        for (int j = 0; j < size; j++) {
            array[i][j] = -array[i][j];
        }
    }
}

int main() {
    int array[2][2] = {{1, 0}, {0, -3}};
    
    swap_sign_2d(2, array);

        for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            printf("%d ", array[i][j]);
        }
        printf("\n");
    }
    return 0;
}








