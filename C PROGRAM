#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

struct clientData
{
    unsigned int acctNum;
    char firstName[15];
    char lastName[15];
    double balance;
    char bankHistory[100]; // NEW FIELD
};

void initializeFile(FILE *fPtr);
void addAccount(FILE *fPtr);
void updateAccount(FILE *fPtr);
void deleteAccount(FILE *fPtr);
void displayAccounts(FILE *fPtr);
int menu();

int main()
{
    FILE *fPtr = fopen("credit.dat", "wb+");

    if (fPtr == NULL)
    {
        printf("Error opening file!\n");
        return 1;
    }

    initializeFile(fPtr);

    int choice;

    while ((choice = menu()) != 5)
    {
        switch (choice)
        {
        case 1:
            addAccount(fPtr);
            break;
        case 2:
            updateAccount(fPtr);
            break;
        case 3:
            deleteAccount(fPtr);
            break;
        case 4:
            displayAccounts(fPtr);
            break;
        default:
            printf("Invalid choice!\n");
        }
    }

    fclose(fPtr);
    return 0;
}

// Initialize file with blank records
void initializeFile(FILE *fPtr)
{
    struct clientData blank = {0, "", "", 0.0, "No Transactions"};

    rewind(fPtr);
    for (int i = 0; i < 100; i++)
    {
        fwrite(&blank, sizeof(struct clientData), 1, fPtr);
    }
}

// Add account
void addAccount(FILE *fPtr)
{
    struct clientData client = {0, "", "", 0.0, "No Transactions"};
    int acc;

    printf("\nEnter Account Number (1-100): ");
    scanf("%d", &acc);

    fseek(fPtr, (acc - 1) * sizeof(struct clientData), SEEK_SET);
    fread(&client, sizeof(struct clientData), 1, fPtr);

    if (client.acctNum != 0)
    {
        printf("Account already exists!\n");
        return;
    }

    printf("Enter First Name: ");
    scanf("%s", client.firstName);

    printf("Enter Last Name: ");
    scanf("%s", client.lastName);

    printf("Enter Initial Balance: ");
    scanf("%lf", &client.balance);

    client.acctNum = acc;

    fseek(fPtr, (acc - 1) * sizeof(struct clientData), SEEK_SET);
    fwrite(&client, sizeof(struct clientData), 1, fPtr);

    printf("✅ Account created successfully!\n");
}

// Update account
void updateAccount(FILE *fPtr)
{
    struct clientData client;
    int acc;
    double amount;
    char place[30];

    printf("\nEnter Account Number: ");
    scanf("%d", &acc);

    fseek(fPtr, (acc - 1) * sizeof(struct clientData), SEEK_SET);
    fread(&client, sizeof(struct clientData), 1, fPtr);

    if (client.acctNum == 0)
    {
        printf("Account not found!\n");
        return;
    }

    printf("Current Balance: %.2lf\n", client.balance);

    printf("Enter amount (+deposit / -withdraw): ");
    scanf("%lf", &amount);

    printf("Enter place: ");
    scanf("%s", place);

    // Get date & time
    time_t t = time(NULL);
    struct tm tm = *localtime(&t);

    char transaction[100];

    sprintf(transaction,
            "%02d-%02d-%04d %02d:%02d | %s | %.2lf",
            tm.tm_mday,
            tm.tm_mon + 1,
            tm.tm_year + 1900,
            tm.tm_hour,
            tm.tm_min,
            place,
            amount);

    // Update balance
    client.balance += amount;

    // Append history
    if (strcmp(client.bankHistory, "No Transactions") == 0)
    {
        strcpy(client.bankHistory, transaction);
    }
    else
    {
        strcat(client.bankHistory, " ; ");
        strcat(client.bankHistory, transaction);
    }

    fseek(fPtr, (acc - 1) * sizeof(struct clientData), SEEK_SET);
    fwrite(&client, sizeof(struct clientData), 1, fPtr);

    printf("✅ Transaction recorded!\n");
}

// Delete account
void deleteAccount(FILE *fPtr)
{
    struct clientData blank = {0, "", "", 0.0, "No Transactions"};
    int acc;

    printf("\nEnter Account Number to delete: ");
    scanf("%d", &acc);

    fseek(fPtr, (acc - 1) * sizeof(struct clientData), SEEK_SET);
    fwrite(&blank, sizeof(struct clientData), 1, fPtr);

    printf("✅ Account deleted!\n");
}

// Display accounts (FIXED PROPERLY)
void displayAccounts(FILE *fPtr)
{
    struct clientData client;

    rewind(fPtr);

    printf("\n%-5s %-10s %-10s %-10s %-50s\n",
           "Acc", "First", "Last", "Balance", "Bank History");

    while (fread(&client, sizeof(struct clientData), 1, fPtr) == 1)
    {
        if (client.acctNum != 0)
        {
            printf("%-5d %-10s %-10s %-10.2lf %-50s\n",
                   client.acctNum,
                   client.firstName,
                   client.lastName,
                   client.balance,
                   client.bankHistory);
        }
    }
}

// Menu
int menu()
{
    int choice;

    printf("\n===== BANK MENU =====\n");
    printf("1. Add Account\n");
    printf("2. Update Account\n");
    printf("3. Delete Account\n");
    printf("4. Display Accounts\n");
    printf("5. Exit\n");
    printf("Enter choice: ");

    scanf("%d", &choice);

    return choice;
}
