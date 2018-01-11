#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <gsl/gsl_rng.h>
#include <gsl/gsl_randist.h>
int main(int argc, char *argv[])
{
int i,n;
float x,alpha;
gsl_rng *r=gsl_rng_alloc(gsl_rng_mt19937); /* initialises GSL RNG */
n=atoi(argv[1]);
alpha=atof(argv[2]);
x=0;
for (i=0;i<n;i++)
{
x=alpha*x + gsl_ran_exponential(r,1);
printf(" %2.4f \n",x);
}
return(0);
}

gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl
 ./bernoulli.out