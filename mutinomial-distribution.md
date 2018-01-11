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

The following formula gives the probability of obtaining a specific set of
outcomes when there are three possible outcomes for each event:



Where

p is the probability,
n is the total number of events
n1 is the number of times Outcome 1 occurs,
n2 is the number of times Outcome 2 occurs,
n3 is the number of times Outcome 3 occurs,
p1 is the probability of Outcome 1
p2 is the probability of Outcome 2, and
p3 is the probability of Outcome 3.
For the chess example,
n = 12 (12 games are played),
n1 = 7 (number won by Player A),
n2 = 2 (number won by Player B),
n3 = 3 (the number drawn),
p1 = 0.40 (probability Player A wins)
p2 = 0.35(probability Player B wins)
p3 = 0.25(probability of a draw




The formula for k outcomes is




gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl ./bernoulli.out