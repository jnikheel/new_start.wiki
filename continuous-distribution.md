#include <stdio.h>
#include <math.h>
#include <gsl/gsl_rng.h>
#include <gsl/gsl_randist.h>
#include <gsl/gsl_cdf.h>
void normal();
void beta();
void gamma1();
void exponential();
void lognormal();
int main()
{
int choice;
printf("continous distributions\n");
printf("-----------------------\n");
printf("1:Normal distribution\n");
printf("2:Gamma distribution\n");
printf("3:Exponential distribution\n");
printf("4:Beta distribution\n");
printf("5:Lognormal distribution\n");
printf("enter your choice\n");
scanf("%d",&choice);
switch(choice)
{
case 1:
normal();
break;
case 2:
gamma1();
break;
case 3:
exponential();
break;
case 4:
beta();
break;
case 5:
lognormal();
break;
default:
printf("wrong choice\n");
}
return 0;
}
void normal()
{
double P, Q;
double x = 10;
double sigma=5;
double pdf;
printf("Normal distribution :x=%f sigma=%f\n",x,sigma);
pdf = gsl_ran_gaussian_pdf (x,sigma);
printf ("prob(x = %f) = %f\n", x, pdf);
P = gsl_cdf_gaussian_P (x,sigma);
printf ("prob(x < %f) = %f\n", x, P);
Q = gsl_cdf_gaussian_Q (x,sigma);
printf ("prob(x > %f) = %f\n", x, Q);
x = gsl_cdf_gaussian_Pinv (P,sigma);
printf ("Pinv(%f) = %f\n", P, x);
x = gsl_cdf_gaussian_Qinv (Q,sigma);
printf ("Qinv(%f) = %f\n", Q, x);
}
void gamma1()
{
double P, Q;
double x = 1.5;
double a=1;
double b=2;
double pdf;
printf("Gamma distribution :x=%f a=%f b=%f\n",x,a,b);
pdf = gsl_ran_gamma_pdf (x,a,b);
printf ("prob(x = %f) = %f\n", x, pdf);
P = gsl_cdf_gamma_P (x,a,b);
printf ("prob(x < %f) = %f\n", x, P);
Q = gsl_cdf_gamma_Q (x,a,b);
printf ("prob(x > %f) = %f\n", x, Q);
x = gsl_cdf_gamma_Pinv (P,a,b);
printf ("Pinv(%f) = %f\n", P, x);
x = gsl_cdf_gamma_Qinv (Q,a,b);
printf ("Qinv(%f) = %f\n", Q, x);
}
void exponential()
{
double P, Q;
double x = 0.05;
double lambda=2;
double pdf;
printf("Exponential distribution :x=%f lambda=%f\n",x,lambda);
pdf = gsl_ran_exponential_pdf (x,lambda);
printf ("prob(x = %f) = %f\n", x, pdf);
P = gsl_cdf_exponential_P (x,lambda);
printf ("prob(x < %f) = %f\n", x, P);
Q = gsl_cdf_exponential_Q (x,lambda);
printf ("prob(x > %f) = %f\n", x, Q);
x = gsl_cdf_exponential_Pinv (P,lambda);
printf ("Pinv(%f) = %f\n", P, x);
x = gsl_cdf_exponential_Qinv (Q,lambda);
printf ("Qinv(%f) = %f\n", Q, x);
}
void beta()
{
double P, Q;
double x = 0.8;
double a=0.5;
double b=0.5;
double pdf;
printf("Beta distribution :x=%f a=%f b=%f\n",x,a,b);
pdf = gsl_ran_beta_pdf (x,a,b);
printf ("prob(x = %f) = %f\n", x, pdf);
P = gsl_cdf_beta_P (x,a,b);
printf ("prob(x < %f) = %f\n", x, P);
Q = gsl_cdf_beta_Q (x,a,b);
printf ("prob(x > %f) = %f\n", x, Q);
x = gsl_cdf_beta_Pinv (P,a,b);
printf ("Pinv(%f) = %f\n", P, x);
x = gsl_cdf_beta_Qinv (Q,a,b);
printf ("Qinv(%f) = %f\n", Q, x);
}
void lognormal()
{
double P, Q;
double x = 4;
double zeta=2;
double sigma=1.5;
double pdf;
printf("Lognormal distribution :x=%f zeta=%f sigma=%f\n",x,zeta,sigma);
pdf = gsl_ran_lognormal_pdf (x,zeta,sigma);
printf ("prob(x = %f) = %f\n", x, pdf);
P = gsl_cdf_lognormal_P (x,zeta,sigma);
printf ("prob(x < %f) = %f\n", x, P);
Q = gsl_cdf_lognormal_Q (x,zeta,sigma);
printf ("prob(x > %f) = %f\n", x, Q);
x = gsl_cdf_lognormal_Pinv (P,zeta,sigma);
printf ("Pinv(%f) = %f\n", P, x);
x = gsl_cdf_lognormal_Qinv (Q,zeta,sigma);
printf ("Qinv(%f) = %f\n", Q, x);
}


gcc -std=gnu99 bernoulli.c -o bernoulli.out -lgsl ./bernoulli.out