#include <stdio.h>
#include <gsl/gsl_randist.h>
int main (void)
{
int k=3;
const double p[]={0.2,0.4,0.4};
const unsigned int n[]={2,3,4};
/* prints probability */
printf("random variable|||probability \n");
printf("-------------------------------------------------------\n");
double pmf =gsl_ran_multinomial_pdf(k,p,n);
printf("%3.9f\n",pmf);
return 0;
}

gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl ./bernoulli.out