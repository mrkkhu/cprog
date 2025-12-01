/******************************************************************************

                            Online C Compiler.
                Code, Compile, Run and Debug C program online.
Write your code in this editor and press "Run" button to compile and execute it.

*******************************************************************************/

#include <stdio.h>

int main()
{
    int m,n,i,j,larg_r,larg_c;
    printf("Enter value of m and n");
    scanf("%d%d",&m,&n);
  
    int arr[m][n];
    printf("Enter elements in array");
    for(i=0;i<m;i++)
    {
        for(j=0;j<n;j++)
        scanf("%d",&arr[i][j]);
    }
    
    //Largest in each row
    for(i=0;i<m;i++)
    {
        larg_r=arr[i][0];
        for(j=0;j<n;j++){
            if(larg_r<arr[i][j])
            {
                larg_r=arr[i][j];
            }
        }
        printf("Max element in this %d row  is %d\n",i+1,larg_r);
    }
       // Largest in each column
for(j = 0; j < n; j++)
{
    larg_c = arr[0][j];   // column ka first element ko starting max maan lo
    
    for(i = 0; i < m; i++)   // rows me move karenge
    {
        if(larg_c < arr[i][j])
        {
            larg_c = arr[i][j];
        }
    }
    
    printf("Max element in this %d column is %d\n", j+1, larg_c);
}


    return 0;
}
