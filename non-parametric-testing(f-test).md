apop_data* apop_f_test ( apop_model * est,
      apop_data * contrast
       )
Runs an F-test specified by q and c. Your best bet is to see the chapter on hypothesis testing in Modeling With Data, p 309. It will tell you that:


and that's what this function is based on.


Parameters:
Est:  an apop_model that you have already calculated. (No default)
Contrast: The matrix and the vector , where each row represents  a  hypothesis. (Defaults: if matrix is NULL, it is set to the identity
matrix with the top row missing. If the vector is NULL, it is set to a  zero matrix of length equal to the height of the contrast
matrix. Thus, if the entire apop_data set is NULL or omitted, we are testing the hypothesis that all but are zero.)

Returns:

An apop_data set with a few variants on the confidence with which we can reject the joint hypothesis.

Todo:
There should be a way to get OLS and GLS to store . In fact, if you
did GLS, this is invalid, because you need , and I didn't ask for ∑ .

There are two approaches to an -test: the ANOVA approach, which is typically built around the claim that all effects but the mean are zero; and the more general regression form, which allows for any set of linear claims about the data. If you send a NULL contrast set, I will generate the set of linear contrasts that are equivalent to the ANOVA-type approach.
Readers of {Modeling with Data}, note that there's a bug in the book that claims that the traditional ANOVA approach also checks that the coefficient for the constant term is also zero; this is not the custom and doesn't produce the equivalence presented in that and other textbooks.

Exceptions:

out->error='a' Allocation error.
out->error='d' dimension-matching error.
out->error='i' matrix inversion error.
out->error='m' GSL math error.

#include "eigenbox.h"

int main()
{
double line[] = {0, 0, 0, 1};
apop_data *constr = apop_line_to_data(line, 1, 1, 3);
apop_data *d = query_data();
apop_model *est = apop_estimate(d, apop_ols);
apop_model_show(est);
apop_data_show(apop_f_test(est, constr));
}
