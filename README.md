# Library-management-system

#include <stdio.h>
#include <string.h>

struct Book {
    int id;
    char name[50];
    char author[50];
    int quantity;
    int issued;
};

struct Book books[100];
int count = 0;

// Add Book
void addBook() {
    int i, id;

    printf("\nEnter Book ID: ");
    scanf("%d", &id);

    for (i = 0; i < count; i++) {
        if (books[i].id == id) {
            printf("Book ID already exists!\n");
            return;
        }
    }

    books[count].id = id;

    printf("Enter Book Name: ");
    scanf(" %49[^\n]", books[count].name);

    printf("Enter Author Name: ");
    scanf(" %49[^\n]", books[count].author);

    printf("Enter Quantity: ");
    scanf("%d", &books[count].quantity);

    if (books[count].quantity <= 0) {
        printf("Invalid quantity!\n");
        return;
    }

    books[count].issued = 0;
    count++;

    printf("\nBook Added Successfully!\n");
}

// Display Books
void displayBooks() {
    int i;

    if (count == 0) {
        printf("\nNo Books Available!\n");
        return;
    }

    printf("\n--------- BOOK DETAILS ---------\n");

    for (i = 0; i < count; i++) {
        printf("\nBook ID: %d", books[i].id);
        printf("\nBook Name: %s", books[i].name);
        printf("\nAuthor: %s", books[i].author);
        printf("\nAvailable: %d",
               books[i].quantity - books[i].issued);
        printf("\nIssued: %d\n", books[i].issued);
    }
}

// Search Book
void searchBook() {
    int id, i;

    printf("\nEnter Book ID to Search: ");
    scanf("%d", &id);

    for (i = 0; i < count; i++) {
        if (books[i].id == id) {
            printf("\nBook Found!");
            printf("\nName: %s", books[i].name);
            printf("\nAuthor: %s", books[i].author);
            printf("\nQuantity: %d",
                   books[i].quantity);
            printf("\nAvailable: %d\n",
                   books[i].quantity - books[i].issued);
            return;
        }
    }

    printf("\nBook Not Found!\n");
}

// Issue Book
void issueBook() {
    int id, i;

    printf("\nEnter Book ID to Issue: ");
    scanf("%d", &id);

    for (i = 0; i < count; i++) {
        if (books[i].id == id) {
            if (books[i].issued < books[i].quantity) {
                books[i].issued++;
                printf("\nBook Issued Successfully!\n");
            } else {
                printf("\nBook Not Available!\n");
            }
            return;
        }
    }

    printf("\nBook Not Found!\n");
}

// Return Book
void returnBook() {
    int id, i;

    printf("\nEnter Book ID to Return: ");
    scanf("%d", &id);

    for (i = 0; i < count; i++) {
        if (books[i].id == id) {
            if (books[i].issued > 0) {
                books[i].issued--;
                printf("\nBook Returned Successfully!\n");
            } else {
                printf("\nNo Issued Book to Return!\n");
            }
            return;
        }
    }

    printf("\nBook Not Found!\n");
}

// Main Function
int main() {
    int choice;

    do {
        printf("\n\n================================");
        printf("\n     LIBRARY MANAGEMENT SYSTEM");
        printf("\n================================");
        printf("\n1. Add Book");
        printf("\n2. Display Books");
        printf("\n3. Search Book");
        printf("\n4. Issue Book");
        printf("\n5. Return Book");
        printf("\n6. Exit");

        printf("\n\nEnter Your Choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addBook();
                break;

            case 2:
                displayBooks();
                break;

            case 3:
                searchBook();
                break;

            case 4:
                issueBook();
                break;

            case 5:
                returnBook();
                break;

            case 6:
                printf("\nThank You!\n");
                break;

            default:
                printf("\nInvalid Choice! Try Again.\n");
        }

    } while (choice != 6);

    return 0;
}
