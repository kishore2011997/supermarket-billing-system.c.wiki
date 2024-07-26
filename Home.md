**Introduction**:
1. Customer Billing System Project is a basic console application created to show the actual use of the C programming language and its capabilities as well as to develop an application that can be used to charge customers in any department store, shop, café, etc.

2. You may use this program to keep track of your frequent customers' information such as name, address, phone number, paid amount, due amount, payment date, and so on. You may also add and update accounts at any moment if you have a new client.
**Features**:
1. It can host an unlimited number of accounts, and new accounts may be added at any moment.
2. Simple calculations, such as the computation of due amount, balance, and so on, have been programmed into the project code.
3. The Customer Billing System project in C allows you to search for an account using one of two methods: the customer's name or the customer's number.
4. The amount that has to be paid is shown as a negative balance.
5. You may quit the software immediately from the main menu if you don't need it.
**Final Words**
    The project may be utilized in a variety of ways. For starters, the created application file can be used. Second, the C source code for the Customer Billing System project may be used to learn about C programming and its many features, such as user defined functions, structures, and so on. It is strongly discouraged to submit this C project as your college/school C project without making any changes.
**PROGRAM**:
#include<stdio.h>
int main()
{
    char name[50];
    int customerphonenumber;
    int customerid;
    int customername;
    int bodysoap;
    int haircream;
    int bodyspary;
    int sugar;
    int tea;
    int coffee;
    int total;
    int cosmetics;
    int grocery;
    int cosmeticstotal;
    int grocerytotal;
    printf("  Baky super market\n");
    printf("88/3,crosscut road");
    printf("  coimbatore ");
    printf("Tamilnadu-641208.");
    printf("----------------------\n");
    printf("Billing system\n");
    printf("customerid\n");
 printf("customername\n");
    scanf("%c",&customername);
    printf("customer phone number\n");
    scanf("%d",&customerphonenumber);
    printf("customerid\n");
    scanf("%d",&customerid);
    printf("----------------------\n");
    printf("cosmetics\n\n");
    printf("bodysoap(Rs 10)\n");
    scanf("%d",&bodysoap);
    printf("haircream(Rs 110)\n");
    scanf("%d",&haircream);
    printf("bodyspary(Rs 80)\n");
    scanf("%d",&bodyspary);
    printf("-----------------------\n");
    printf("grocery\n\n");
    printf("sugar(Rs 100)\n");
    scanf("%d",&sugar);
    printf("tea(Rs 20)\n");
    scanf("%d",&tea);
    printf("coffee(Rs 20)\n");
    scanf("%d",&coffee);
    int boso;
    int hc;
    int bs;
    boso=10*bodysoap;





