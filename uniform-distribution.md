#include <stdio.h>
#include <gsl/gsl_randist.h>
int
main (void)
{
double x;
int a,b ;
printf("enter vaue for x ,a,b \n");
scanf("%f",&x);
scanf("%d",&a);
scanf("%d",&b);
float sum=0;
/* prints probability distribution table*/
printf("random variable|||probability \n");
printf("-------------------------------------------------------\n");
float k = (float)gsl_ran_flat_pdf (x,a,b);
printf("%f\t\t%f\n",x,k);
return 0;}

gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl ./bernoulli.out