#include <stdio.h>
#include <gsl/gsl_randist.h>
int main (void)
{
int i,n=5;
double p = 0.6;
float sum=0;
/* prints probability distribution table*/
printf("random variable|||probability |||cumulative prob.\n");
printf("-------------------------------------------------------\n");
for (i = 0; i <= n; i++)
{
float k = gsl_ran_binomial_pdf (i,p,n);
sum=sum+k;
printf("%d\t\t%f\t\t%f\n",i,k,sum);
}
printf("\n");
return 0;
}

gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl ./bernoulli.out