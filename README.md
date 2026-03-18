# Bank-Costumer-Data-Management
A c program that keeps customers data and can be retrieved whenever whose needed

#include <stdio.h>
struct customer
{
 int Accountno;
 char name[15];
 int balance;
 };
int main()
{
  int n;
  printf("Enter No. of customer : ");
  scanf("%d",&n);
  struct customer c[n];
  for(int i=0;i<n;i++)
  {
    printf("\nEnter Customer%d details : ",i+1);
    printf("\nAccount Number : ");
    scanf("%d",&c[i].Accountno);
    printf("Name : ");
    scanf("%s",&c[i].name);
    printf("Balance : ");
    scanf("%d",&c[i].balance);
  }

  while(1)
  {
      int a;
  printf("\n\nEnter choice 1 or 2\n");  
  printf("1. Wants data of customer\n");
  printf("2. Exit\n\n");
  scanf("%d",&a);
  if(a==2)
  {
      printf("Thank You!😊");
  break;
   }
  else if(a==1)
  {
  int a;
  printf("\nEnter customer number whose data you want : ");
  scanf("%d",&a);
  printf("Customer Number : %d\n",a);
  printf("Customer Name : %s\n",c[a-1].name);
  printf("Account Number : %d\n",c[a-1].Accountno);
  printf("Bank Balance : %d\n",c[a-1].balance);
}
else
{
    printf("Invalid choice!");
}
}
  return 0;    
  }
