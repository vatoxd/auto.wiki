
https://yourchoice.6f.sk/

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
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

//1
int is_white(const char c){
	if ( c== ' ' || c =='\t' || c == '\n')
	{
		return 1;
	}
	return 0;
}

//2
void change_whites(char string[]){
	for (int i = 0; i < strlen(string); i++)
	{
		if (string[i] == ' ' || string[i] == '\n'){
			string[i] = '.';
		}
	}

}
//3
int guess_eval(const int guess, const int my_number){
	if (guess == my_number){
		return 1;
	}
	if (guess < my_number){
		return 2;
	}
	else{
		return 0;
	}
}
//4

//5
int count_positives(const int size, const int array[]){
	int result = 0;
	if (array == NULL){
		return -1;
	}
	for (int i = 0; i < size; i++){
		if (array[i]>0){
			result = result+1;
		}
	}
	return result;
}
//6 
int count_whites(const char string[]){
	int result = 0;
	if (string == NULL)
	{
		return -1;
	}
	for (int i = 0; i < strlen(string); i++){
		if (string[i] == ' '|| string[i] == '\t' || string[i] == '\n' )
		{
			result = result +1;
		}
	}
	return result;
}

//7
int direction_correstion(const int degree){
	int result = degree;
	if (degree < 0 || degree %90 != 0){
		return -1;
	}
	while(result >= 360){
		result = result -360;
	}
	return result;
}

//8
int all_pisitives(const int size, const int array[]){
	int result = 0;
	if (array == NULL){
		return -1;
	}
	for (int i = 0; i < size; i++){
		if (array[i] > 0){
			result = 1;
		}
		else{
			return 0;
		}
	}
	return result;
}

//9

int last_positive(const int size, const int array[]){
	int result = -1;

	for (int i = 0; i < size; i++){
		if (array[i] > 0){
			result = array[i];
		}
	}
	return result;
}

//10

int binary_num(const int num){
	//int result = 0;
	if (num > -1000 && num < 1000){
		if (num == 0 || num == 1){
		return 1;
		}
		else{
			return 0;
		}
	}
	return -1;
}
//11
void swap_sign(const int size, int array[]){
	if (array == NULL){
		return;
	}
	for (int i = 0; i < size; ++i)
	{
		array[i] = array[i] * (-1);
	}
}


//12
int div_by_3(const int num){
	if (num %3 == 0){
		return 1;
	}
	return 0;
}

// 13
int same_case(const char a, const char b){
	int cisloa = (int) a;
	int cislob = (int) b;
	if (cisloa >= 65 && cisloa <=90 && cislob >= 65 && cislob <=90){
		return 1;
	}
	if (cisloa >= 97 && cisloa <=122 && cislob >= 97 && cislob <=122){
		return 1;
	}
	else if (((cisloa >= 65 && cisloa <=90) && (cislob >= 97 && cislob <=122)) || ((cisloa >= 97 && cisloa <=122) && (cislob >= 65 && cislob <=90))){
		return 0;
	}
	else{
		return -1;
	}
}

//14
int find_first_A(const char string[]){
	if (string == NULL){
		return -1;
	}
	for (int i = 0; i < strlen(string); i++){
		if (string[i] == 'a' || string[i]== 'A'){
			return i;
		}
	}
	return -1;
}
//15
void string_to_upper(char string[]){
	if (string == NULL){
		return;
	}
	for (int i = 0; i < strlen(string); i++){
		string[i] = toupper(string[i]);
	}
}

int main(){
	//printf("%d %d\n",is_white('#'), is_white(' ') );
	//char str[] = "Hello world!";
	//change_whites(str);
	//printf("%s\n",str );
	//printf("%d %d %d\n",guess_eval(34,22), guess_eval(22,34), guess_eval(34,34));
	//const int array1[] = {1,2,0,3,4,0};
	//printf("%d\n", count_positives(6, array1));
	//const char string[] = "Hello, how are you?";
	//printf("%d\n", count_whites(string));
	//printf("%d %d\n", direction_correstion(-90), direction_correstion(540));
	//const int array1[] = {1,2,0,3,4,0};
	//const int array2[] = {1,3,6,3,4,7};
	//const int array3[] = {1,2,-1,3,4,-2};
	//printf("%d %d %d\n",all_pisitives(6, array1), all_pisitives(6,array2), all_pisitives(6,array3));
	//const int array[] = {0,1,0};
	//printf("%d\n",last_positive(3, array));
	//printf("%d %d %d\n",binary_num(-1001), binary_num(3), binary_num(1));
	//int array[] = {1,2,0,-3,4,0};
	//swap_sign(6, array);
	//for(int i = 0; i < 6; i++){
	//	printf("%d ",array[i]);
	//}
	//printf("\n");
	//printf("%d %d %d\n",div_by_3(-3), div_by_3(6), div_by_3(8));
	//printf("%d %d %d\n",same_case('a','f'), same_case('L','g'), same_case('#','P'));
	//printf("%d\n",find_first_A("Tomorrow afternoom"));
	char str[] = "ahoj svet!";
	string_to_upper(str);
	printf("%s\n",str);
return 0;
}








