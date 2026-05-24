---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults
title: "COMP1511 Notes"
layout: home
---

## **Basic Datatypes**
<u>int</u>: uses around 32 bit \
range: -2<sup>31</sup> to 2<sup>31</sup> - 1

<u>char</u>: can also be represented as an integer \
holds an ASCII value (ints 0-127) \
e.g 'A' is 65, 'a' is 97

<u>double</u>: usually 64 bits or 8 bytes

<br>

---
<br>

# **Commands/Lines To Remember**
## **Printing To Terminal**
```c
// Printing
int number = 13;
double pi = 3.141;
printf("My number is %d, pi is %lf\n", number, pi);

char letter = 'A';
printf("The letter %c has the ASCII value %d\n", letter, letter);
```

## **Reading From Terminal**
```c
// Reading
int input;
double input_two;
char input_three;
printf("Please type in a number: ");
scanf("%d", &input);
scanf("%lf", &input_two);
scanf("%c", &input_three);

// To ignore all preceeding whitespace
scanf(" %c", &input_three);
```

## **Structs & Enums**
```c
// Structs
struct student {
    char first_initial;
    char last_initial;
    int age;
    double lab_mark;
}

// Enums
enum enum_name {STATE_0, STATE_1, STATE, 2, ...};

int main(void) {
    enum weekdays day;
    day = SAT;
}
```


<br>

---
<br>

## **Strings**
### **<u>Printing</u>**
```c
// Printing
char word[] = "hello";

// Method 1
int i = 0;
while (word[i] != '\0') {
    printf("%c", word[i]);
    i++;
}

// Method 2
printf("%s", word);

// Method 3
fputs(array, stream);
```

### **<u>Reading</u>**
With reading cannot use scanf("%s", ...) because of *buffer overflow* (overwrite other memory). \
Use fgets. Will read until \
- size - 1 chars read in
- newline char read in
- EOF

```c
/**
array
size: fgets will read and store max size - 1 chars
stream: where string coming from (stdin by default)
**/
fgets(array, size, stream);
```

### **<u>string.h functions</u>**
```c
strlen(string) // give len exclude '\0'
strcpy(array, "") // ensure array big enough
strcmp(string1, string2) // ret 0 when equal
strcat() // concatenate
strchr() // finds 1st occurrance of char in string
```


<br>

---
<br>

## **Command Line Arguments(CLA)**
```c
// argc: counter for CLA, includes program name
// char *argv[]: array of strings of CLA
int  main(int argc, char *argv[]) {
}
```

### **String to Integer**
Use `atoi()` in `#include <stdlib.h>`



<br>

---
<br>


# **Pointers**
Variable that stores memory address of another variable.
```c
int number = 2;
int *ptr = &number;

// So now
number = 2; 
ptr = 0xFF40; // for e.g on memory stack
*ptr = 2; // dereferences going to memory address of ptr, finds out value
```

## **Memory**
High address: stack
- where functions called, variables created
- at compile time, allocate stack memory
- problem with pointers to stack memory:
    - function cannot return ptr of stack variable

```c
int *ptr = (int*) malloc(5 * sizeof(int));
int *ptr2 = (int*) calloc(5, sizeof(int)); // zero initialised
int *ptr = (int*) realloc(ptr, 10 * sizeof(int)); // resizes memory
free(ptr)
```
For accessing struct pointers
```c
struct dog {
    char name[MAX];
    int age;
}

int main(void) {
    struct dog jax;
    struct dog *jax_ptr = &jax;
    (*jax_ptr).age = 6;
    jax_ptr->age = 6; // equiv to line above
}
```

<br>

---
<br>
# **Multi-File Projects**
we have header files (.h) and implementation files (.c). 
<br>
In .h files we have 
- function prototypes with comments
- #defines
- no running code
- basically def'n file

```c
#include "maths.h"
```

<br>

---
<br>
# **Linked Lists**

```c
struct node {
    int data;
    struct node *next;
}

// Create a new node
struct node* createNode(int data) {
    struct node* newNode = (struct node*)malloc(sizeof(struct node));
    newNode->data = data;
    newNode->next = NULL;
    return newNode;
}
```

## Insertion at beginning, end, any node
```c
void insertAtBegin(struct node** head, int data) {
    struct node* newNode = createNode(data);
    if (*head == NULL) {
        *head = newNode;
        return;
    }
    newNode->next = (*head)->next;
    (*head)->next = newNode;
}

void insertAtEnd(struct node** head, int data) {
    struct node* newNode = createNode(data);
    if (*head == NULL) {
        *head = newNode;
        return;
    }
    struct node* temp = *head;
    while (temp->next != NULL) temp = temp->next;
    temp->next = newNode;
}
```

## Deleting node 
```c
// Method 1
void deleteNode(struct node** head, int key) {
    struct node *temp = *head
    struct node *prev = NULL;
    if (temp != NULL && temp->data == key) {
        *head = temp->next;
        free(temp);
        return;
    }
    while (temp != NULL && temp->data != key) {
        prev = temp;
        temp = temp->next;
    }
    if (temp == NULL) return; // Key not found
    prev->next = temp->next;
    free(temp);
}
```

## Reversing linked list
```c
void reverse(struct node** head) {
    struct node *prev = NULL;
    struct node *current = *head;
    struct node *next = NULL;
    while (current != NULL) {
        next = current->next;    // Save next node
        current->next = prev;    // Reverse current node's pointer
        prev = current;          // Move pointers forward
        current = next;
    }
    *head = prev; // Update head to new first node
}
```
