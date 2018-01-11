#include <stdio.h>
#include <gsl/gsl_randist.h>
int main (void)
{
int x,s,f,n;
n=6;
x=2;//random variable
s=13;//success
f=39;//failure
/* prints probability */
printf("random variable|||probability \n");
printf("-----------------------------------\n");
double pmf =gsl_ran_hypergeometric_pdf(x,s,f,n);
printf("%d %3.6f\n",x,pmf);
return 0;
}

gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl ./bernoulli.out
