# Chapter 3 · Describing Variables

## 3.1 Descriptions of Variables

It turns out that empirical research questions really come down entirely to describing the density distributions of statistical variables.

In order to make any sense of data we have to know how to take some observations and describe them. The way we do that is by describing the types of variables we have and the distributions they take. Part of that description will be in the form of describing how different variables interact with each other. That will be Chapter 4.

A **variable**, in the context of empirical research, is a bunch of observations of the same measurement - the monthly incomes of 433 South Africans, the number of business mergers in France in each year from 1984 to 2014, the psychological “neuroticism” score from interviews with 744 children, the color of 532 flowers, the top headline from 2,348 consecutive days of The Washington Post. Successfully **describing a variable** means being able to take those observations and clearly explain what was observed without making someone look through all 744 neuroticism scores themselves.

## 3.2 Types of Variables

**1. Continuous Variables:** Continuous variables are variables that could take any value (perhaps within some range). For example, the monthly income of a South African would be a continuous variable. It could be 20,000 ZAR, or it could be 34,123.32 ZAR, or anything in between, or from 0 to infinity.

**2. Count Variables:** Count variables are those that, well, count something. Perhaps how many times something happened or how many of something there are. The number of business mergers in France in a given year is an example of a count variable. Sometimes, if a count variable takes many different values, then it acts a lot like a continuous variable, and so researchers often treat them as continuous.

**3. Ordinal Variables:**. Ordinal variables are variables where some values are “more” and others are “less,” but there’s not necessarily a rule as to how much more “more” is. A “neuroticism” score with the options “low levels of neuroticism,” “medium levels of neuroticism,” and “high levels of neuroticism” would be an example of an ordinal variable.
Another example of an ordinal variable that might make this clear is “final completed level of schooling” with options like “elementary school,” “middle school,” “high school,” and “college.” Sure, completing high school means you got more schooling than people who completed middle school. But how much more? Is that… two more school?

A special version of categorical variables is **binary variables**, which are categorical variables that only take two values. Often, these values are “yes” and “no.” For example, “Were you ever in the military?” Yes or no. “Was this animal given the medicine?” Yes or no. Binary variables are handy because they’re a little easier to deal with than categorical variables, since they’re useful in asking about the effects of treatments (Did you get the treatment? Yes or no), and also because categorical variables can be turned into a series of binary variables. Instead of our religious affiliation variable being categorical with options for “Christian,” “Jewish,” “Muslim,” etc., we could have a bunch of binary variables - “Are you Christian?” Yes or no.

**4. Qualitative Variables** Qualitative variables are a sort of catch-all category for everything else. They aren’t numeric in nature, but also they’re not categorical. The text of a Washington Post headline is an example of a qualitative variable. These can be very tricky to work with and describe, as these kinds of variables tend to contain a lot of detail that resists boiling-down-and-summarizing. Often, in order to summarize these variables, they first get turned into one of the other variable types above. For example, instead of trying to describe the Washington Post headlines as a whole, perhaps asking “how many times is a president referred to in this headline?” - a count variable - and summarizing that instead. Or, since we live in the future now, we can ask a large language model (AI) to read the text for us and tag whether a given topic is present or score it on some characteristic.


## 3.3 The Distribution

A variable’s distribution is a description of how often different values occur. For example, the distribution of “the number of limbs a person has” is that it will be 4 most often, and each of 0, 1, 2, 3, and 5+ will occur less often.

When it comes to **categorical or ordinal variables**, the variable’s distribution can be described by simply giving the percentage of observations that are in each category or value.

_Table 3.1: Distribution of Kinds of Degrees US Colleges Award_

| Variable | N | Percent |
| --- | ---: | ---: |
| Primary Degree Type Awarded | 7424 | |
| … Less than Two-Year Degree | 3495 | 47% |
| … Two-Year Degree | 1647 | 22% |
| … Four-Year or More | 2282 | 31% |

Continuous variables are a little trickier. We can’t just do a frequency table for continuous variables since it’s unlikely that more than one observation takes any specific value. Sure, one person’s 24,201 ZAR income is very close to someone else’s 24,202 ZAR. But they’re not the same and so wouldn’t take the same spot on a frequency table or bar chart.

For continuous variables, distributions are described not by the probability that the variable takes a given value, but by the probability that the variable takes a value close to that one.

One common way of expressing the distribution of a continuous variable is with a **histogram**. A histogram carves up the potential range of the data into bins, and shows the proportion of observations that fall into each bin.

For example, Figure 3.2 shows the distribution of the earnings of college graduates a few years after they graduate, with one observation per college per graduating class (“cohorts”). We can see that there are over 20,000 college cohorts whose graduates make between $20,000 and $40,000 per year. There are a smaller number - about 4,000 - making on average $10,000 to $20,000. 

_Figure 3.2: Distribution of Average Earnings across US College Cohorts_
![alt text](image.png)

WITH A CONTINUOUS VARIABLE, WE CAN GO ONE STEP FURTHER than a histogram all the way to a density. A density shows what would happen to a histogram if the bins got narrower and narrower, as you can see in Figure 3.3

_Figure 3.3: Distribution of Average Earnings across US College Cohorts_
![alt text](image-1.png)

When we have a density plot, we can describe the probability of being in a given range of the variable by seeing how large the area underneath the distribution is. For example, Figure 3.4 shows the distribution of earnings and has shaded the area between $40,000 and $50,000. That area, relative to the size of the area under the entire distribution curve, is the probability of being between $40,000 and $50,000. That particular shaded area makes up about 16% of the area underneath the curve, and so 16% of all cohorts have average earnings between $40,000 and $50,000

_Figure 3.4: Shaded Distribution of Earnings across US College Cohorts_
![alt text](image-2.png)

## 3.4 Summarizing the Distribution

Once we have the variable’s distribution, we can turn our attention to summarizing that variable. The whole distribution might be a bit too much information for us to make any use of, especially for continuous variables. 

The **mean** is what you get if you add up all the observations you have and then divide by the number of observations. Mean is $\frac{2+5+5+6}{4}=\frac{18}{4}=4.5$.

The mean is supposed to represent a central tendency of the data - it’s in the middle of what you might get. More specifically, it tries to produce a representative value. If the variable is “how many dollars this slot machine pays out” with a mean of $4.50, and it costs $4.50 to play, then if you played the slot machine a bunch of times you’d break even exactly.

Sometimes it pays to be more direct. **Percentiles** are a fairly direct way of describing a distribution.

The **Xth percentile** of a variable’s distribution is the value for which X% of the observations are less. So, for example, if you lined up 100 people by height, if the person in line with 5 people in front of them is 5 foot 4 inches tall, then 5 foot 4 inches tall is the 5th percentile.

Figure 3.5 shows our distribution of college cohort earnings from before. We started shading in the left part of the distribution and kept going until we’d shaded in 5% of the area underneath the curve. The point on the 
-axis where we stopped, $16,400, is the 5th percentile.

_Figure 3.5: Distribution of Average Earnings across US College Cohorts_
![alt text](image-3.png)

There are a few percentiles that deserve special mention.

The first is the **median**, or the **50th percentile**.  Like the mean, the median is measuring a central tendency of the data.   Instead of trying to produce a **representative value**, like the mean does, the median gives a **representative observation**.

For example, say you’re looking at the wealth of 10,000 people, one of whom is Amazon founder Jeff Bezos. The mean says “hmm… sure, most people don’t have much wealth, but once in a while you’re Jeff Bezos and that makes up for it. The mean is very high.” But the median says “Jeff Bezos isn’t very representative of the rest of the people. He’s going to count exactly the same as everyone else. The median is relatively low.”

For this reason, the median is generally used over the mean when you want to describe what a typical observation looks like, or when you have a variable that is highly skewed, with a few really big observations.

The other two percentiles to focus on are the **minimum**, or the **0th percentile**, and the **maximum**, or the **100th percentile**. These are the lowest and highest values the variable takes. They’re handy because they show you the kinds of values that the variable produces.

The **range** is the maximum minus the minimum. It measures how far apart the two extremes are, so even one unusually high or low value can make the range large.

Some variables vary a little, others vary a lot.

**Variation** describes how a variable changes in value from one observation to another.

For example, the number of children a person has can range from zero to ten or more, so it varies quite a bit. The number of eyes varies very little, since almost everyone has two. These variables can have similar means and medians but very different variation. We therefore need measures of variation in addition to central tendency and percentiles to describe a distribution.

Variation appears in a distribution graph through its **width**, as Figure 3.6 shows. On the same scale, a **tall, narrow distribution** indicates low variation: most area is concentrated near the mean, so most observations are close to it.

A **flat, wide distribution** indicates high variation: more area lies in the **tails** on either side, meaning more observations are far from the mean.

_Figure 3.6: Four Variables with Different Levels of Variation_
![alt text](image-4.png)

**Variance** measures variation around the mean using **squared deviations**.

For the values $2, 5, 5, 6$, calculate the **sample variance** as follows:

1. Find the mean: $\frac{2+5+5+6}{4}=4.5$.
2. Subtract the mean from each value: $-2.5, 0.5, 0.5, 1.5$.
3. Square each deviation: $6.25, 0.25, 0.25, 2.25$.
4. Add the squared deviations: $6.25+0.25+0.25+2.25=9$.
5. Divide by the number of observations minus one: $\frac{9}{4-1}=3$.

The bigger the variance is, the more variation there is in that variable. Squaring gives more weight to large deviations, so observations far from the mean contribute more heavily to the variance.

Variance is difficult to interpret because it is measured in **squared units**. For example, a college earnings variance of $153{,}287{,}962$ dollars squared is hard to understand as an amount of money.

We therefore use the **standard deviation**, the square root of the variance: $\sqrt{153{,}287{,}962}\approx12{,}380.95$ dollars. This expresses the spread in the **same units as earnings**, making it easier to interpret and compare with actual values.

If the mean is \$33,348.62, a cohort earning \$38,000 is \$4,651.38 above the mean. Dividing this difference by the standard deviation gives $\frac{4{,}651.38}{12{,}380.95}\approx0.376$, or **37.6% of one standard deviation above the mean**. This shows how large the difference is relative to the variation in earnings.

## 3.5 Theoretical Distributions

[PDF pp. 34–40](../../Textbook/The%20Effect%20-%20Complete%20Book.pdf#page=34)

### Verbatim extract

### Explanation

### Summary
