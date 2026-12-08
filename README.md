# Social-Network-Connection-Finder
Project base on social media 

#include <stdio.h>
#include <string.h>

#define MAX 20
#define NAME_LEN 30

int graph[MAX][MAX] = {0};
char users[MAX][NAME_LEN];
int n = 0;

void addUser();
void addConnection();
void displayUsers();
void showConnections();
void findMutualFriends();

int main()
{
    int choice;

    do
    {
        printf("\n===== SOCIAL NETWORK CONNECTION FINDER =====\n");
        printf("1. Add User\n");
        printf("2. Add Connection\n");
        printf("3. Display Users\n");
        printf("4. Show Connections\n");
        printf("5. Find Mutual Friends\n");
        printf("6. Exit\n");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch(choice)
        {
            case 1:
                addUser();
                break;

            case 2:
                addConnection();
                break;

            case 3:
                displayUsers();
                break;

            case 4:
                showConnections();
                break;

            case 5:
                findMutualFriends();
                break;

            case 6:
                printf("Thank you!\n");
                break;

            default:
                printf("Invalid choice!\n");
        }

    } while(choice != 6);

    return 0;
}

// Add a new user
void addUser()
{
    if(n >= MAX)
    {
        printf("Maximum users reached!\n");
        return;
    }

    printf("Enter user name: ");
    scanf("%29s", users[n]);

    printf("User added successfully!\n");
    n++;
}

// Add friendship connection
void addConnection()
{
    int a, b;

    if(n < 2)
    {
        printf("Add at least two users first!\n");
        return;
    }

    displayUsers();

    printf("Enter first user number: ");
    scanf("%d", &a);

    printf("Enter second user number: ");
    scanf("%d", &b);

    if(a < 0 || b < 0 || a >= n || b >= n || a == b)
    {
        printf("Invalid user numbers!\n");
        return;
    }

    graph[a][b] = 1;
    graph[b][a] = 1;

    printf("Connection added successfully!\n");
}

// Display all users
void displayUsers()
{
    int i;

    printf("\n--- Registered Users ---\n");

    for(i = 0; i < n; i++)
    {
        printf("%d. %s\n", i, users[i]);
    }

    if(n == 0)
        printf("No users available!\n");
}

// Show all connections
void showConnections()
{
    int i, j, found;

    printf("\n--- User Connections ---\n");

    for(i = 0; i < n; i++)
    {
        printf("%s: ", users[i]);
        found = 0;

        for(j = 0; j < n; j++)
        {
            if(graph[i][j] == 1)
            {
                printf("%s ", users[j]);
                found = 1;
            }
        }

        if(!found)
            printf("No friends");

        printf("\n");
    }
}

// Find mutual friends
void findMutualFriends()
{
    int a, b, i, found = 0;

    if(n < 2)
    {
        printf("Add at least two users first!\n");
        return;
    }

    displayUsers();

    printf("Enter first user number: ");
    scanf("%d", &a);

    printf("Enter second user number: ");
    scanf("%d", &b);

    if(a < 0 || b < 0 || a >= n || b >= n || a == b)
    {
        printf("Invalid user numbers!\n");
        return;
    }

    printf("\nMutual Friends: ");

    for(i = 0; i < n; i++)
    {
        if(i != a && i != b &&
           graph[a][i] == 1 &&
           graph[b][i] == 1)
        {
            printf("%s ", users[i]);
            found = 1;
        }
    }

    if(!found)
        printf("No mutual friends found!");

    printf("\n");
}
