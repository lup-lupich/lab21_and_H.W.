# Домашнее задание к работе 21

## Условие задачи
Работа выполняется по индивидуальному варианту из работы 18.  Реализованная программа должна включать интерфейс с пользователем в виде меню, позволяющего выполнить

    загрузку данных и файла

    изменение выбранной пользователем записи

    поиск записи в массиве по одному полю, значение которого задал пользователь

    сортировка массива  по выбранному пользователем полю

    сохранение измененного массива записей в новый файл.

Для каждой операции должна быть реализована отдельная функция.

## 1. Алгоритм и блок-схема

### Алгоритм
1. **Начало**
2. Определение структуры product типа product_t с полями
   - char `name[20]`
   - char `date[20]`
   - char `best_before_date[20]`
   - float `price`
   - int `series_number`
3. Объявление прототипов функций
4. Инициализация указателя на файл FILE* ptr_file = NULL
5. Объявление и инициализация переменных 
   - char `fname[30]` - имя файла
   - int `size` = 0 - размер массива
   - int `user_choise` - выбор пользователем команды
   - int `w_or_a` - режим открытия файла
   - char `name_product[20]` - имя поля name
   - int `field` - выбор поля
   - char `s_element[20]` - строка из структуры
   - int `i_element` - число из структуры
   - float `f_element` - дробь из структуры
6. Начало цикла do-while с условием продолжения (user_choise != 0)
7. switch(`user_choise`)
8. case 1:
   - Вывод и ввод данных для `w_or_a` и `fname`
   - switch(`w_or_a`)
   - case 1: if ((`ptr_file` = fopen(`fname`, "wt")) == NULL) { printf("Ошибка открытия файла\n"); return -1; } break; - открытие файла в режиме "wt" с проверкой открытия
   - case 2: if ((`ptr_file` = fopen(`fname`, "at")) == NULL) { printf("Ошибка открытия файла\n"); return -1; } break; - открытие файла в режиме "at" с проверкой открытия
   - default: printf("Такой команды нет"); return -1;
   - Конец внутреннего switch
   - Вывод и ввод данных для `size`
   - Вызов fill_prod_array(`ptr_file`, `products`, `size`)
   - Функция заполняет структуру данными пользователя и сохраняет в файл
   - Принимает FILE* `user_file`, product_t* `prod_struct`, int `size` - указатель на файл, указатель на структуру, размер массива
   - Закрытие файла
   - `ptr_file` = NULL
9. case 2:
   - Вывод и ввод для `fname`
   - if ((`ptr_file` = fopen(`fname`, "rt")) == NULL) { printf("Ошибка открытия файла\n"); return -1; } - открытие файла в режиме "rt" с проверкой открытия
   - `size` = read_file(`ptr_file`, `products`)
   - Функция считывает файл и записывает данные в поля структуры
   - Принимает FILE* `ptr_file`, product_t* `prod_struct` - указатель на файл, указатель на структуру
   - Возвращает `count` - размер массива
   - Закрытие файла
   - `ptr_file` = NULL
10. case 3:
   - if (`size` == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; } - проверка на наличие созданного пользователем массива
   - Вывод и ввод данных для `name_product`
   - change_note(`products`, `name_product`, `size`)
   - Функция находит запись по строке и изменяет ее данными пользователя
   - Принимает product_t* `prod_struct`, char* `name`, int `size` - указатель на структуру, поле `name`, размер
   - Возвращает void
11. case 4:
   - if (`size` == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; } - проверка на наличие созданного пользователем массива
   - Вывод
   - switch(`field`)
   - case 1: ввод данных для `field`, вызов find_note_string(`products`, `field`, `s_element`, `size`)
   - case 2: ввод данных для `field`, вызов find_note_string(`products`, `field`, `s_element`, `size`)
   - case 3: ввод данных для `field`, вызов find_note_string(`products`, `field`, `s_element`, `size`)
   - case 4: ввод данных для `field`, вызов find_note_float(`products`, `field`, `f_element`, `size`)
   - case 5: ввод данных для `field`, вызов find_note_int(`products`, `field`, `i_element`, `size`)
   - default: printf("Такого поля нет\n")
   - Функция find_note_string() находит запись по заданному полю и значению и выводит ее в консоль
   - Принимает product_t* `prod_struct`, int `field`, char* `user_string`, int `size` - указатель на структуру, поле, строку пользователя, размер
   - Возвращает void
   - Функция find_note_int() находит запись по заданному полю и значению и выводит ее в консоль
   - Принимает product_t* `prod_struct`, int `field`, int `user_num`, int `size` - указатель на структуру, поле, число пользователя, размер
   - Возвращает void
   - Функция find_note_float() находит запись по заданному полю и значению и выводит ее в консоль
   - Принимает product_t* `prod_struct`, int `field`, float `user_price`, int `size` - указатель на структуру, поле, дробь пользователя, размер
   - Возвращает void
   - Конец внутреннего switch
12. case 5:
   - if (`size` == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; } - проверка на наличие созданного пользователем массива
   - Вывод и ввод для `field`
   - switch(field)
   - case 1: sort_string(products, field, size)
   - case 2: sort_string(products, field, size)
   - case 3: sort_string(products, field, size)
   - case 4: sort_int_float(products, field, size)
   - case 5: sort_int_float(products, field, size)
   - default: вывод данных
   - Функция sort_string() сортирует массив записей по возрастанию
   - Принимает product_t* `prod_struct`, int `field`, int `size` - указатель на структуру, поле, размер массива
   - Возвращает void
   - Функция sort_int_float() сортирует массив записей по возрастанию
   - Принимает product_t* `prod_struct`, int `field`, int `size` - указатель на структуру, поле, размер массива
   - Возвращает void
   - Конец внутреннего switch
   - Вывод данных
13. case 6:
   - if (`size` == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; } - проверка на наличие созданного пользователем массива
   - Вывод и ввод данных для `fname`
   - if ((ptr_file = fopen(fname, "wt")) == NULL) { printf("Ошибка открытия файла\n"); return -1; } - открытие файла в режиме "wt" с проверкой открытия
   - save_notes(ptr_file, products, size)
   - Функция записывает данные из массива записей в файл
   - Принимает FILE* `ptr_file`, product_t* `prod_struct`, int `size` - указатель на файл, указатель на структуру, размер массива
   - Возвращает void
   - ptr_file = NULL
   - Вывод данных
14. case 0: Переход на пункт 17
15. default: Вывод данных
16. Конец switch
17. **Конец**

### Блок-схема
![Блок-схема алгоритма](Images/SCHEMA_lab21.png) 

## 2. Реализация программы

```
#define _CRT_SECURE_NO_WARNINGS
#define SIZE 20
#include <stdio.h>
#include <locale.h>
#include <string.h>

typedef struct product {
	char name[20];
	char date[20];
	char best_before_date[20];
	float price;
	int series_number;
} product_t;

void fill_prod_array(FILE* user_file, product_t* prod_struct, int size);
int read_file(FILE* ptr_file, product_t* prod_struct);
void change_note(product_t* prod_struct, char* name, int size);
void find_note_string(product_t* prod_struct, int field, char* user_string, int size);
void find_note_float(product_t* prod_struct, int field, float user_price, int size);
void find_note_int(product_t* prod_struct, int field, int user_num, int size);
void sort_string(product_t* prod_struct, int field, int size);
void sort_int_float(product_t* prod_struct, int field, int size);
void save_notes(FILE* ptr_file, product_t* prod_struct, int size);


int main(void) {

	setlocale(LC_CTYPE, "RUS");
	
	FILE* ptr_file = NULL;
	char fname[30];
	product_t products[SIZE];

	int size = 0;
	int user_choise;
	int w_or_a;
	char name_product[20];
	int field;
	char s_element[20];
	int i_element;
	float f_element;

	do {
		printf("МЕНЮ\n\n");
		printf("1 - Запись в файл\n");
		printf("2 - Загрузить файл\n");
		printf("3 - Изменить выбранную запись (по имени товара)\n");
		printf("4 - Поиск записи в массиве по полю\n");
		printf("5 - Отсортировать массив по выбранному полю\n");
		printf("6 - Сохранить измененный массив в файл\n");
		printf("0 - Закрыть программу\n");
		scanf("%d", &user_choise);

		switch (user_choise) {
		case 1:	printf("1 - запись в новый файл. 2 - запись в существующий файл: ");
				scanf("%d", &w_or_a);
				printf("\nВведите имя файла: ");
				scanf("%s", fname);

				switch (w_or_a) {
				case 1: if ((ptr_file = fopen(fname, "wt")) == NULL) { printf("Ошибка открытия файла\n"); return -1; } break;
				case 2: if ((ptr_file = fopen(fname, "at")) == NULL) { printf("Ошибка открытия файла\n"); return -1; } break;
				default: printf("Такой команды нет"); return -1;
				}

				printf("\n");
				printf("Выберите количество товаров: ");
				scanf("%d", &size);
				printf("\n");

				fill_prod_array(ptr_file, products, size);

				fclose(ptr_file);

				ptr_file = NULL;

				break;

		case 2: printf("\nВведите имя файла: ");
				scanf("%s", fname);

				if ((ptr_file = fopen(fname, "rt")) == NULL) { printf("Ошибка открытия файла\n"); return -1; }

				size = read_file(ptr_file, products);

				fclose(ptr_file);

				ptr_file = NULL;

				break;

				
		case 3: if (size == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; }

				printf("Введите имя товара: ");
				scanf("%s", name_product);
				printf("\n");
				change_note(products, name_product, size);
				break;

		case 4: if (size == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; }

				printf("По какому полю поиск? (1.name, 2.date, 3.best_before_date, 4.price, 5.series_number): ");
				scanf("%d", &field);
				printf("\n");

				printf("Введите искомое значение: ");

				switch (field) {
				case 1: scanf("%s", s_element); find_note_string(products, field, s_element, size); break;
				case 2: scanf("%s", s_element); find_note_string(products, field, s_element, size); break;
				case 3: scanf("%s", s_element); find_note_string(products, field, s_element, size); break;
				case 4: scanf("%f", &f_element); find_note_float(products, field, f_element, size); break;
				case 5: scanf("%d", &i_element); find_note_int(products, field, i_element, size); break;
				default: printf("Такого поля нет\n");
				}
				
				break;

		case 5: if (size == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; }
			  printf("По какому полю сортировать? (1.name, 2.date, 3.best_before_date, 4.price, 5.series_number): ");
			  scanf("%d", &field);
			  printf("\n");

			  switch (field) {
			  case 1: sort_string(products, field, size); break;
			  case 2: sort_string(products, field, size); break;
			  case 3: sort_string(products, field, size); break;
			  case 4: sort_int_float(products, field, size); break;
			  case 5: sort_int_float(products, field, size); break;
			  default: printf("Такого поля нет\n");
			  }

			  printf("Записи отсортированы\n");

			  break;

		case 6: if (size == 0) { printf("Сначала загрузите файл или сделайте запись в файл\n"); break; }
				printf("\nВведите имя файла: ");
				scanf("%s", fname);

				if ((ptr_file = fopen(fname, "wt")) == NULL) { printf("Ошибка открытия файла\n"); return -1; }

				save_notes(ptr_file, products, size);

				fclose(ptr_file);

				ptr_file = NULL;

				printf("Файл сохранен\n");

				break;

		case 0: break;

		default: printf("Такой команды нет\n");
		}

	} while (user_choise != 0);

	return 0;
}

void fill_prod_array(FILE* user_file, product_t* prod_struct, int size) {

	for (int i = 0; i < size; i++) {

		printf("%d-ый товар\n\n", i + 1);
		printf("Введите имя товара: ");
		scanf("%s", prod_struct[i].name);
		fprintf(user_file, "%s ", prod_struct[i].name);
		printf("\nВведите дату изготовления: ");
		scanf("%s", prod_struct[i].date);
		fprintf(user_file, "%s ", prod_struct[i].date);
		printf("\nВведите срок годности: ");
		scanf("%s", prod_struct[i].best_before_date);
		fprintf(user_file, "%s ", prod_struct[i].best_before_date);
		printf("\nВведите цену: ");
		scanf("%f", &prod_struct[i].price);
		fprintf(user_file, "%f ", prod_struct[i].price);
		printf("\nВведите серийный номер: ");
		scanf("%d", &prod_struct[i].series_number);
		fprintf(user_file, "%d ", prod_struct[i].series_number);
		printf("\n\n");
		fprintf(user_file, "\n");
	}
}

int read_file(FILE* ptr_file, product_t* prod_struct) {

	int count = 0;

	for (int i = 0; i < SIZE; i++) {

		if (fscanf(ptr_file, "%s", prod_struct[i].name) == EOF) break;
		fscanf(ptr_file, "%s", prod_struct[i].date);
		fscanf(ptr_file, "%s", prod_struct[i].best_before_date);
		fscanf(ptr_file, "%f", &prod_struct[i].price);
		fscanf(ptr_file, "%d", &prod_struct[i].series_number);
		count += 1;
	}

	return count;
}

void change_note(product_t* prod_struct, char* name, int size) {

	int flag = 0;

	for (int i = 0; i < size; i++) {

		if (strcmp(prod_struct[i].name, name) == 0) {

			flag = 1;
			printf("Введите новое имя товара: ");
			scanf("%s", prod_struct[i].name);
			printf("\nВведите новую дату изготовления: ");
			scanf("%s", prod_struct[i].date);
			printf("\nВведите новый срок годности: ");
			scanf("%s", prod_struct[i].best_before_date);
			printf("\nВведите новую цену: ");
			scanf("%f", &prod_struct[i].price);
			printf("\nВведите новый серийный номер: ");
			scanf("%d", &prod_struct[i].series_number);
			printf("\n");
			break;
		}
	}

	if (flag == 0) printf("Товар не найден");
}

void find_note_string(product_t* prod_struct, int field, char* user_string, int size) {

	switch (field) {
	case 1: for (int i = 0; i < size; i++) {

			if (strcmp(prod_struct[i].name, user_string) == 0) { 
				printf("Запись: {%s, %s, %s, %f, %d}\n", prod_struct[i].name, 
					prod_struct[i].date, prod_struct[i].best_before_date, prod_struct[i].price, prod_struct[i].series_number); break; }
			}
			
			break;
	case 2: for (int i = 0; i < size; i++) {

			if (strcmp(prod_struct[i].date, user_string) == 0) {
				printf("Запись: {%s, %s, %s, %f, %d}\n", prod_struct[i].name,
					prod_struct[i].date, prod_struct[i].best_before_date, prod_struct[i].price, prod_struct[i].series_number); break; }
			}
			break;
	case 3: for (int i = 0; i < size; i++) {

			if (strcmp(prod_struct[i].best_before_date, user_string) == 0) {
				printf("Запись: {%s, %s, %s, %f, %d}\n", prod_struct[i].name,
					prod_struct[i].date, prod_struct[i].best_before_date, prod_struct[i].price, prod_struct[i].series_number); break; }
			}
			break;
	}
	
}

void find_note_float(product_t* prod_struct, int field, float user_price, int size) {

	for (int i = 0; i < size; i++) {

		if (prod_struct[i].price == user_price) {
			printf("Запись: {%s, %s, %s, %f, %d}\n", prod_struct[i].name,
				prod_struct[i].date, prod_struct[i].best_before_date, prod_struct[i].price, prod_struct[i].series_number); break;
		}
	}
}

void find_note_int(product_t* prod_struct, int field, int user_num, int size) {

	for (int i = 0; i < size; i++) {

		if (prod_struct[i].series_number == user_num) {
			printf("Запись: {%s, %s, %s, %f, %d}\n", prod_struct[i].name,
				prod_struct[i].date, prod_struct[i].best_before_date, prod_struct[i].price, prod_struct[i].series_number); break;
		}
	}
}

void sort_string(product_t* prod_struct, int field, int size) {

	switch (field) {
	case 1: for (int i = 0; i < size; i++) {

				for (int k = 0; k < size - 1; k++) {

					if (strcmp(prod_struct[k].name, prod_struct[k + 1].name) > 0) {

						product_t temp = prod_struct[k];
						prod_struct[k] = prod_struct[k + 1];
						prod_struct[k + 1] = temp;
					}
				}
			}
			break;
	case 2: for (int i = 0; i < size; i++) {

				for (int k = 0; k < size - 1; k++) {

					if (strcmp(prod_struct[k].date, prod_struct[k + 1].date) > 0) {

						product_t temp = prod_struct[k];
						prod_struct[k] = prod_struct[k + 1];
						prod_struct[k + 1] = temp;
					}
				}
			}
			break;
	case 3: for (int i = 0; i < size; i++) {

				for (int k = 0; k < size - 1; k++) {

					if (strcmp(prod_struct[k].best_before_date, prod_struct[k + 1].best_before_date) > 0) {

						product_t temp = prod_struct[k];
						prod_struct[k] = prod_struct[k + 1];
						prod_struct[k + 1] = temp;
					}
				}
			}
			break;
	}
}

void sort_int_float(product_t* prod_struct, int field, int size) {

	switch (field) {
	case 4:	for (int i = 0; i < size; i++) {

				for (int k = 0; k < size - 1; k++) {

					if (prod_struct[k].price > prod_struct[k + 1].price) {

						product_t temp = prod_struct[k];
						prod_struct[k] = prod_struct[k + 1];
						prod_struct[k + 1] = temp;
					}
				}
			}
			break;
	case 5:	for (int i = 0; i < size; i++) {

				for (int k = 0; k < size - 1; k++) {

					if (prod_struct[k].series_number > prod_struct[k + 1].series_number) {

						product_t temp = prod_struct[k];
						prod_struct[k] = prod_struct[k + 1];
						prod_struct[k + 1] = temp;
					}
				}
			}
			break;
	}
}

void save_notes(FILE* ptr_file, product_t* prod_struct, int size) {

	for (int i = 0; i < size; i++) {

		fprintf(ptr_file, "%s %s %s %f %d\n", prod_struct[i].name, prod_struct[i].date, prod_struct[i].best_before_date, prod_struct[i].price, prod_struct[i].series_number);
	}
}
```

## 3. Результаты работы программы

```
МЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
2

Введите имя файла: prod.txt
МЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
3
Введите имя товара: Mi

Товар не найденМЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
3
Введите имя товара: Milk

Введите новое имя товара: Fish

Введите новую дату изготовления: 12.12.26

Введите новый срок годности: 30.12.26

Введите новую цену: 777.77

Введите новый серийный номер: 10

МЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
4
По какому полю поиск? (1.name, 2.date, 3.best_before_date, 4.price, 5.series_number): 5

Введите искомое значение: 108
Запись: {Cottage_cheese, 2024-01-06, 2024-01-20, 180.000000, 108}
МЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
5
По какому полю сортировать? (1.name, 2.date, 3.best_before_date, 4.price, 5.series_number): 1

Записи отсортированы
МЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
6

Введите имя файла: new.prod.txt
Файл сохранен
МЕНЮ

1 - Запись в файл
2 - Загрузить файл
3 - Изменить выбранную запись (по имени товара)
4 - Поиск записи в массиве по полю
5 - Отсортировать массив по выбранному полю
6 - Сохранить измененный массив в файл
0 - Закрыть программу
0
```
### Исходный файл
![Скриншот файла prod.txt](Images/prod.txt.png)

### Новый файл
![Скриншот файла new_prod.txt](Images/new_prod.txt..png) 

## 4. Информация о разработчике

Лупачев Сергей бТИИ-262
