# clabcodes
#1 infix to postfix 


#include <stdio.h>
#include <ctype.h>

#define MAX 100

struct stack {
    char items[MAX];
    int top;
};

/* Initialize stack */
void initialize(struct stack *s) {
    s->top = -1;
}

/* PUSH operation */
void push(struct stack *s, char ch) {
    if (s->top == MAX - 1) {
        printf("Stack Overflow\n");
    }
    else {
        s->items[++s->top] = ch;
    }
}

/* POP operation */
char pop(struct stack *s) {
    if (s->top == -1) {
        return '\0';
    }
    return s->items[s->top--];
}

/* PEEK operation */
char peek(struct stack *s) {
    if (s->top == -1) {
        printf("Stack is empty\n");
    }
    else {
        return s->items[s->top];
    }
    return '\0';
}

/* Find operator precedence */
int precedence(char ch) {
    switch (ch) {
        case '^':
            return 3;

        case '*':
        case '/':
        case '%':
            return 2;

        case '+':
        case '-':
            return 1;

        default:
            return 0;
    }
}

/* Infix to Postfix conversion */
void infixtopostfix(char infix[], char postfix[]) {
    struct stack s;
    int i = 0, j = 0;
    char ch;

    initialize(&s);

    while (infix[i] != '\0') {
        ch = infix[i];

        if (isalnum(ch)) {
            postfix[j++] = ch;
        }

        else if (ch == '(') {
            push(&s, ch);
        }

        else if (ch == ')') {
            while (peek(&s) != '(' && s.top != -1) {
                postfix[j++] = pop(&s);
            }

            if (s.top != -1) {
                pop(&s);
            }
        }

        else {
            while (s.top != -1 &&
                   peek(&s) != '(' &&
                   precedence(peek(&s)) >= precedence(ch)) {

                postfix[j++] = pop(&s);
            }

            push(&s, ch);
        }

        i++;
    }

    /* Pop remaining operators */
    while (s.top != -1) {
        postfix[j++] = pop(&s);
    }

    postfix[j] = '\0';
}

/* Main function */
int main() {
    char infix[MAX];
    char postfix[MAX];

    printf("Enter an infix expression: ");
    scanf("%99s", infix);

    infixtopostfix(infix, postfix);

    printf("Infix expression: %s\n", infix);
    printf("Postfix expression: %s\n", postfix);

    return 0;
}


#2 Evaluation 
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>
#include <math.h>
#include <string.h>
#define SIZE 20
struct stack
{
int top;
float data[SIZE];
};
typedef struct stack STACK;
void push(STACK *s,float item)
{
s->data[++(s->top)]=item;
}
float pop(STACK *s)
{
return s->data[(s->top)--];
}
float operate(float op1,float op2,char symbol)
{
switch(symbol)
{
case '+':return op1+op2;
case '-':return op1-op2;
case '*':return op1*op2;
case '/':return op1/op2;
case '^':return pow(op1,op2);
}
}
float eval(STACK *s,char prefix[SIZE])
{
int i;
char symbol;
float res,op1,op2;
for(i=strlen(prefix)-1;i>=0;i--)
{
symbol=prefix[i];
if(isdigit(symbol))
push(s,symbol-'0');
else
{
op1=pop(s);
op2=pop(s);
res=operate(op1,op2,symbol);
push(s,res);
 }
}
return pop(s);
}
int main()
{
char prefix[SIZE];
STACK s;
float ans;
s.top=-1;
printf("\n Read prefix expr\n");
scanf("%s",prefix);
ans=eval(&s,prefix);
printf("\n The final answer is %f\n",ans);
return 0;
}


#3 Message Queueing
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define SIZE 5

struct queue
{
    int front, rear;
    char data[SIZE][20];
};

typedef struct queue *QUEUE;

// Function to insert a message into the queue
void send(QUEUE q, char item[20])
{
    if (q->front == (q->rear + 1) % SIZE)
    {
        printf("\nQueue Full");
    }
    else
    {
        q->rear = (q->rear + 1) % SIZE;

        strcpy(q->data[q->rear], item);

        if (q->front == -1)
            q->front = 0;
    }
}

// Function to delete a message from the queue
char *receive(QUEUE q)
{
    char *del;

    if (q->front == -1)
    {
        printf("\nQueue Empty");
        return NULL;
    }
    else
    {
        del = q->data[q->front];

        if (q->front == q->rear)
        {
            q->front = -1;
            q->rear = -1;
        }
        else
        {
            q->front = (q->front + 1) % SIZE;
        }

        return del;
    }
}

// Function to display the queue contents
void display(QUEUE q)
{
    int i;

    if (q->front == -1)
    {
        printf("\nQueue Empty");
    }
    else
    {
        printf("\nQueue contents are:\n");

        for (i = q->front; i != q->rear; i = (i + 1) % SIZE)
        {
            printf("%s\n", q->data[i]);
        }

        printf("%s\n", q->data[i]);
    }
}

// Main function
int main()
{
    int ch;
    char *del;
    char item[20];

    QUEUE q;

    q = (QUEUE)malloc(sizeof(struct queue));

    if (q == NULL)
    {
        printf("Memory allocation failed");
        return 1;
    }

    q->front = -1;
    q->rear = -1;

    for (;;)
    {
        printf("\n\n1. Send");
        printf("\n2. Receive");
        printf("\n3. Display");
        printf("\n4. Exit");

        printf("\nRead choice: ");
        scanf("%d", &ch);

        switch (ch)
        {
            case 1:
                printf("\nRead message to send: ");
                scanf(" %19[^\n]", item);

                send(q, item);
                break;

            case 2:
                del = receive(q);

                if (del != NULL)
                    printf("\nElement received is %s\n", del);

                break;

            case 3:
                display(q);
                break;

            case 4:
                free(q);
                exit(0);

            default:
                printf("\nInvalid choice");
        }
    }

    return 0;
}

#4 Polynomial Mul 

#include <stdio.h>
#include <stdlib.h>

typedef struct node
{
    int co;
    int po;
    struct node *next;
} *NODE;

// Function to insert a term at the end
NODE insertend(NODE start, int co, int po)
{
    NODE temp, cur;

    temp = (NODE)malloc(sizeof(struct node));

    temp->co = co;
    temp->po = po;
    temp->next = NULL;

    if (start == NULL)
        return temp;

    cur = start;

    while (cur->next != NULL)
    {
        cur = cur->next;
    }

    cur->next = temp;

    return start;
}

// Function to display the polynomial
void display(NODE start)
{
    NODE temp;

    if (start == NULL)
    {
        printf("Polynomial is empty\n");
        return;
    }

    temp = start;

    while (temp->next != NULL)
    {
        printf("%dx^%d + ", temp->co, temp->po);
        temp = temp->next;
    }

    printf("%dx^%d\n", temp->co, temp->po);
}

// Function to add a term to the result polynomial
NODE addition(NODE res, int co, int po)
{
    NODE cur;

    if (co == 0)
        return res;

    cur = res;

    while (cur != NULL)
    {
        if (cur->po == po)
        {
            cur->co = cur->co + co;
            return res;
        }

        cur = cur->next;
    }

    res = insertend(res, co, po);

    return res;
}

// Function to multiply two polynomials
NODE multiply(NODE poly1, NODE poly2)
{
    NODE p1, p2, res = NULL;

    for (p1 = poly1; p1 != NULL; p1 = p1->next)
    {
        for (p2 = poly2; p2 != NULL; p2 = p2->next)
        {
            res = addition(res,
                           p1->co * p2->co,
                           p1->po + p2->po);
        }
    }

    return res;
}

// Main function
int main()
{
    NODE poly1 = NULL, poly2 = NULL, poly = NULL;

    int co, po, i, n, m;

    printf("Enter number of terms of first polynomial: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
    {
        printf("Enter coefficient and power of %d term: ", i);
        scanf("%d%d", &co, &po);

        poly1 = insertend(poly1, co, po);
    }

    printf("Enter number of terms of second polynomial: ");
    scanf("%d", &m);

    for (i = 1; i <= m; i++)
    {
        printf("Enter coefficient and power of %d term: ", i);
        scanf("%d%d", &co, &po);

        poly2 = insertend(poly2, co, po);
    }

    printf("\nPolynomial 1 = ");
    display(poly1);

    printf("Polynomial 2 = ");
    display(poly2);

    poly = multiply(poly1, poly2);

    printf("\nResultant polynomial = ");
    display(poly);

    return 0;
}

#5 Circular Q 

#include <stdio.h>
#include <stdlib.h>

struct node;
typedef struct node *node;

struct node
{
    int val;
    node next;
};

node enq(node last, int val)
{
    node temp = (node)malloc(sizeof(struct node));

    temp->val = val;

    if (!last)
    {
        temp->next = temp;
        last = temp;
    }
    else
    {
        temp->next = last->next;
        last->next = temp;
        last = temp;
    }

    return last;
}

node deq(node last)
{
    node curr;

    if (!last)
    {
        printf("Queue is Empty!\n");
        return NULL;
    }

    curr = last->next;

    printf("Dequeued: %d\n", curr->val);

    if (curr == last)
    {
        last = NULL;
    }
    else
    {
        last->next = curr->next;
    }

    free(curr);

    return last;
}

void display(node last)
{
    node curr;

    if (!last)
    {
        printf("Queue is Empty!\n");
        return;
    }

    curr = last->next;

    printf("Queue elements: ");

    while (curr != last)
    {
        printf("%d ", curr->val);
        curr = curr->next;
    }

    printf("%d\n", curr->val);
}

int main()
{
    int c, val;
    node last = NULL;

    printf("\n1. Enqueue  2. Dequeue  3. Display  4. Exit\n");

    while (1)
    {
        printf("\nEnter your choice: ");
        scanf("%d", &c);

        switch (c)
        {
            case 1:
                printf("Enter element to enqueue: ");
                scanf("%d", &val);
                last = enq(last, val);
                break;

            case 2:
                last = deq(last);
                break;

            case 3:
                display(last);
                break;

            case 4:
                return 0;

            default:
                printf("Invalid choice!\n");
        }
    }

    return 0;
}

#6 D Hashing

#include <stdio.h>

#define TABLE_SIZE 10
#define PRIME 7

int hash[TABLE_SIZE];

// First hash function
int hash1(int key)
{
    return key % TABLE_SIZE;
}

// Second hash function
int hash2(int key)
{
    return PRIME - (key % PRIME);
}

// Initialize hash table
void initHash()
{
    for (int i = 0; i < TABLE_SIZE; i++)
        hash[i] = -1;
}

// Insert a key
void insert(int key)
{
    int idx = hash1(key);
    int step = hash2(key);
    int i, new_index;

    for (i = 0; i < TABLE_SIZE; i++)
    {
        new_index = (idx + i * step) % TABLE_SIZE;

        if (hash[new_index] == -1)
        {
            hash[new_index] = key;
            printf("Inserted successfully\n");
            return;
        }
    }

    printf("Table Full!\n");
}

// Search for a key
int search(int key)
{
    int idx = hash1(key);
    int step = hash2(key);
    int i, new_index;

    for (i = 0; i < TABLE_SIZE; i++)
    {
        new_index = (idx + i * step) % TABLE_SIZE;

        if (hash[new_index] == -1)
            break;

        if (hash[new_index] == key)
            return new_index;
    }

    return -1;
}

// Delete a key
void delete(int key)
{
    int i = search(key);

    if (i == -1)
        printf("Not found\n");
    else
    {
        hash[i] = -1;
        printf("Deleted successfully\n");
    }
}

// Display hash table
void printhash()
{
    int i;

    for (i = 0; i < TABLE_SIZE; i++)
    {
        if (hash[i] == -1)
            printf("Empty at index %d\n", i);
        else
            printf("%d at index %d\n", hash[i], i);
    }
}

// Main function
int main()
{
    int choice, key;

    initHash();

    while (1)
    {
        printf("\n1. Insert\n");
        printf("2. Search\n");
        printf("3. Delete\n");
        printf("4. Display\n");
        printf("5. Exit\n");

        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                printf("Enter key: ");
                scanf("%d", &key);
                insert(key);
                break;

            case 2:
                printf("Enter key: ");
                scanf("%d", &key);

                key = search(key);

                if (key == -1)
                    printf("Not found\n");
                else
                    printf("Found at index %d\n", key);
                break;

            case 3:
                printf("Enter key: ");
                scanf("%d", &key);
                delete(key);
                break;

            case 4:
                printhash();
                break;

            case 5:
                return 0;

            default:
                printf("Invalid choice!\n");
        }
    }

    return 0;
}

#7 Priority Q 

#include <stdio.h>
#include <stdlib.h>

void heapify(int a[10], int n)
{
    int i, k, v, j, flag = 0;

    for (i = n / 2; i >= 1; i--)
    {
        k = i;
        v = a[k];

        while (!flag && 2 * k <= n)
        {
            j = 2 * k;

            if (j < n)
            {
                if (a[j] < a[j + 1])
                    j = j + 1;
            }

            if (v >= a[j])
                flag = 1;
            else
            {
                a[k] = a[j];
                k = j;
            }
        }

        a[k] = v;
        flag = 0;
    }
}

int main()
{
    int n = 0, i, a[10], ch;

    for (;;)
    {
        printf("\n1. Create Heap");
        printf("\n2. Extract Max");
        printf("\n3. Exit");
        printf("\nRead Choice: ");
        scanf("%d", &ch);

        switch (ch)
        {
            case 1:
                printf("\nRead no of elements: ");
                scanf("%d", &n);

                if (n < 1 || n > 9)
                {
                    printf("\nInvalid size");
                    n = 0;
                    break;
                }

                printf("\nRead Elements:\n");

                for (i = 1; i <= n; i++)
                    scanf("%d", &a[i]);

                heapify(a, n);

                printf("\nElements after heap:\n");

                for (i = 1; i <= n; i++)
                    printf("%d\t", a[i]);

                break;

            case 2:
                if (n >= 1)
                {
                    printf("\nElement deleted is %d\n", a[1]);

                    a[1] = a[n];
                    n--;

                    heapify(a, n);

                    if (n != 0)
                    {
                        printf("\nElements after reconstructing heap:\n");

                        for (i = 1; i <= n; i++)
                            printf("%d\t", a[i]);
                    }
                }
                else
                    printf("\nNo element to delete");

                break;

            case 3:
                exit(0);

            default:
                printf("\nInvalid choice");
        }
    }

    return 0;
}


#8 Expression Tree

#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

struct node
{
    char data;
    struct node *left;
    struct node *right;
};

typedef struct node *NODE;

struct stack
{
    int top;
    NODE data[100];
};

typedef struct stack STACK;

// Push operation
void push(STACK *s, NODE item)
{
    s->data[++(s->top)] = item;
}

// Pop operation
NODE pop(STACK *s)
{
    return s->data[(s->top)--];
}

// Operator precedence
int preced(char symbol)
{
    switch (symbol)
    {
        case '$': return 5;

        case '*':
        case '/': return 3;

        case '+':
        case '-': return 1;

        default: return 0;
    }
}

// Create a new node
NODE createnode(char item)
{
    NODE temp;

    temp = (NODE)malloc(sizeof(struct node));

    if (temp == NULL)
    {
        printf("Memory allocation failed\n");
        exit(1);
    }

    temp->data = item;
    temp->left = NULL;
    temp->right = NULL;

    return temp;
}

// Preorder traversal
void preorder(NODE root)
{
    if (root != NULL)
    {
        printf("%c", root->data);
        preorder(root->left);
        preorder(root->right);
    }
}

// Inorder traversal
void inorder(NODE root)
{
    if (root != NULL)
    {
        inorder(root->left);
        printf("%c", root->data);
        inorder(root->right);
    }
}

// Postorder traversal
void postorder(NODE root)
{
    if (root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%c", root->data);
    }
}

// Create expression tree
NODE create_expr_tree(NODE root, char infix[])
{
    STACK TS, OS;

    TS.top = -1;
    OS.top = -1;

    int i;
    char symbol;

    NODE temp, t;

    for (i = 0; infix[i] != '\0'; i++)
    {
        symbol = infix[i];

        temp = createnode(symbol);

        // If operand, push into tree stack
        if (isalnum((unsigned char)symbol))
        {
            push(&TS, temp);
        }
        else
        {
            if (OS.top == -1)
            {
                push(&OS, temp);
            }
            else
            {
                while (OS.top != -1 &&
                       preced(OS.data[OS.top]->data) >= preced(symbol))
                {
                    t = pop(&OS);

                    t->right = pop(&TS);
                    t->left = pop(&TS);

                    push(&TS, t);
                }

                push(&OS, temp);
            }
        }
    }

    // Process remaining operators
    while (OS.top != -1)
    {
        t = pop(&OS);

        t->right = pop(&TS);
        t->left = pop(&TS);

        push(&TS, t);
    }

    return pop(&TS);
}

int main()
{
    char infix[100];

    NODE root = NULL;

    printf("Read the infix expression: ");
    scanf("%99s", infix);

    root = create_expr_tree(root, infix);

    printf("\nThe preorder traversal is:\n");
    preorder(root);

    printf("\n\nThe inorder traversal is:\n");
    inorder(root);

    printf("\n\nThe postorder traversal is:\n");
    postorder(root);

    printf("\n");

    return 0;
}


#9 Binary Tree operations 

#include <stdio.h>
#include <stdlib.h>

struct node
{
    int data;
    struct node *left;
    struct node *right;
};

typedef struct node *NODE;

// Create a new node
NODE create_node(int item)
{
    NODE temp;

    temp = (NODE)malloc(sizeof(struct node));

    temp->data = item;
    temp->left = NULL;
    temp->right = NULL;

    return temp;
}

// Insert a left child
NODE insertleft(NODE root, int item)
{
    root->left = create_node(item);
    return root->left;
}

// Insert a right child
NODE insertright(NODE root, int item)
{
    root->right = create_node(item);
    return root->right;
}

// Display the tree using inorder traversal
void display(NODE root)
{
    if (root != NULL)
    {
        display(root->left);
        printf("%d\t", root->data);
        display(root->right);
    }
}

// Count total number of nodes
int count_nodes(NODE root)
{
    if (root == NULL)
        return 0;
    else
        return (count_nodes(root->left) +
                count_nodes(root->right) + 1);
}

// Find maximum of two numbers
int max(int a, int b)
{
    if (a > b)
        return a;
    else
        return b;
}

// Find height of the tree
int height(NODE root)
{
    if (root == NULL)
        return -1;
    else
        return 1 + max(height(root->left),
                       height(root->right));
}

// Count leaf nodes
int leaf_nodes(NODE root)
{
    if (root == NULL)
        return 0;

    else if (root->left == NULL &&
             root->right == NULL)
        return 1;

    else
        return leaf_nodes(root->left) +
               leaf_nodes(root->right);
}

// Count non-leaf nodes
int nonleaf_nodes(NODE root)
{
    if (root == NULL ||
        (root->left == NULL && root->right == NULL))
        return 0;

    else
        return nonleaf_nodes(root->left) +
               nonleaf_nodes(root->right) + 1;
}

// Search an element in the binary tree
int searchBinaryTree(NODE root, int target)
{
    // Base case: Tree is empty
    if (root == NULL)
    {
        return 0;
    }

    // Check current node
    if (root->data == target)
    {
        return 1;
    }

    // Search left subtree
    int foundInLeft =
        searchBinaryTree(root->left, target);

    if (foundInLeft)
        return 1;

    // Search right subtree
    return searchBinaryTree(root->right, target);
}

// Main function
int main()
{
    NODE root = NULL;
    int key;

    root = create_node(45);

    insertleft(root, 39);

    insertright(root, 78);

    insertleft(root->right, 54);

    insertright(root->right, 79);

    insertright(root->right->left, 55);

    insertright(root->right->right, 80);

    printf("\nThe tree (inorder) is\n");
    display(root);

    printf("\n\nHeight of tree is %d\n", height(root));

    printf("\nThe total number of nodes is %d\n",
           count_nodes(root));

    printf("\nThe total number of leaf nodes is %d\n",
           leaf_nodes(root));

    printf("\nThe total number of non-leaf nodes is %d\n",
           nonleaf_nodes(root));

    printf("\nEnter search element ");
    scanf("%d", &key);

    if (searchBinaryTree(root, key))
        printf("\nSearch element %d is present\n", key);
    else
        printf("\nSearch element %d is not present\n", key);

    return 0;
}

#10 BST OP

#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int val;
    struct Node *left;
    struct Node *right;
};

typedef struct Node *node;

// Create a new node
node createNode(int val)
{
    node temp = (node)malloc(sizeof(struct Node));

    temp->val = val;
    temp->left = NULL;
    temp->right = NULL;

    return temp;
}

// Insert an element
node insert(node root, int val)
{
    if (root == NULL)
    {
        return createNode(val);
    }
    else if (root->val > val)
    {
        root->left = insert(root->left, val);
    }
    else
    {
        root->right = insert(root->right, val);
    }

    return root;
}

// Preorder traversal
void preorder(node root)
{
    if (root != NULL)
    {
        printf("%d ", root->val);
        preorder(root->left);
        preorder(root->right);
    }
}

// Inorder traversal
void inorder(node root)
{
    if (root != NULL)
    {
        inorder(root->left);
        printf("%d ", root->val);
        inorder(root->right);
    }
}

// Postorder traversal
void postorder(node root)
{
    if (root != NULL)
    {
        postorder(root->left);
        postorder(root->right);
        printf("%d ", root->val);
    }
}

// Find inorder successor
node inorderSuccessor(node root)
{
    node temp = root;

    while (temp->left != NULL)
    {
        temp = temp->left;
    }

    return temp;
}

// Delete an element
node delete(node root, int val)
{
    node temp;

    if (root == NULL)
    {
        return NULL;
    }

    if (val < root->val)
    {
        root->left = delete(root->left, val);
    }

    if (val > root->val)
    {
        root->right = delete(root->right, val);
    }

    if (val == root->val)
    {
        // Case 1: No left child
        if (root->left == NULL)
        {
            temp = root->right;
            free(root);
            return temp;
        }

        // Case 2: No right child
        if (root->right == NULL)
        {
            temp = root->left;
            free(root);
            return temp;
        }

        // Case 3: Two children
        temp = inorderSuccessor(root->right);

        root->val = temp->val;

        root->right = delete(root->right, temp->val);
    }

    return root;
}

// Main function
int main()
{
    int choice, val;
    node root = NULL;

    printf("\n1. Insert");
    printf("\n2. Delete");
    printf("\n3. Preorder");
    printf("\n4. Inorder");
    printf("\n5. Postorder");
    printf("\n6. Exit");

    while (1)
    {
        printf("\n\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                printf("Enter element to insert: ");
                scanf("%d", &val);

                root = insert(root, val);
                break;

            case 2:
                printf("Enter element to delete: ");
                scanf("%d", &val);

                root = delete(root, val);
                break;

            case 3:
                preorder(root);
                printf("\n");
                break;

            case 4:
                inorder(root);
                printf("\n");
                break;

            case 5:
                postorder(root);
                printf("\n");
                break;

            case 6:
                exit(0);

            default:
                printf("Invalid choice!");
        }
    }

    return 0;
}
