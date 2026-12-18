# Probability
#probability theory is a formal framework for **reasoning about the likelihood of events**. It comes with a thicket of definitions, so let's pin down the vocabulary using one running example: **tossing two six-sided dice**.

## Basic Definitions
- An **experiment** is a procedure that yields one of a set of possible outcomes (tossing the two dice).
- The **sample space** $S$ is the set of all possible outcomes: $S = \{ (1,1), (1,2), \dots, (6,6) \}$. Here there are 36.
- An **event** $E$ is a subset of the outcomes. For example, "the sum is 7 or 11" (a first-roll win at craps) is $E = \{(1,6),(2,5),(3,4),(4,3),(5,2),(6,1),(5,6),(6,5)\}$.
- The **probability of an outcome** $p(s)$ must satisfy two rules:
	- $0 \le p(s) \le 1$ for every outcome $s \in S$.
	- The probabilities of all outcomes sum to one: $\sum_{s \in S} p(s) = 1$.
	
	For two fair dice, $p(s) = \frac{1}{6} \times \frac{1}{6} = \frac{1}{36}$ for every outcome.
	
- The **probability of an event** is the sum of the probabilities of its outcomes:
$$p(E) = \sum_{s \in E} p(s)$$

- The **complement** $\bar{E}$ is the case where $E$ does not occur, so $P(E) = 1 - P(\bar{E})$. This is handy because **it is often easier to analyze $P(\bar{E})$** than $P(E)$ directly.
- A #random-variable $V$ is a **numerical function on the outcomes**. "Sum the two dice", $V((a,b)) = a + b$, gives an integer from 2 to 12. This induces a probability distribution over its values: $P(V=7) = 1/6$, while $P(V=12) = 1/36$.
- The #expected-value of a random variable is its **probability-weighted average**:
$$E(V) = \sum_{s \in S} p(s) \cdot V(s)$$

All this provides the language we will use to connect between probability and #statistics.

## Compound Events
Complex events can be built from simpler events $A$ and $B$ over the same outcomes:

- **Set difference** $A-B$: outcomes in $A$ but not in $B$.
- **Intersection** $A\cap B$: outcomes belonging to both events.
- **Union** $A\cup B$: outcomes belonging to either or both events.
- **Complement** $\bar A=S-A$: outcomes not belonging to $A$.

The probability of any compound event is the sum of the probabilities of the outcomes in the resulting set.

![[dsdm-2-1.png]]
> Venn diagrams illustrating set difference (left), intersection (middle), and union (right).

For the dice example, let $A$ = "at least one die is even" and $B$ = "the sum is 7 or 11".

The set differences are
$$ \begin{aligned} A-B=\{ &(1,2),(1,4),\\ &(2,1),(2,2),(2,3),(2,4),(2,6),\\ &(3,2),(3,6),\\ &(4,1),(4,2),(4,4),(4,5),(4,6),\\ &(5,4),\\ &(6,2),(6,3),(6,4),(6,6)\} \end{aligned} $$
and $B-A=\{\}$, since every outcome in $B$ contains one odd and one even die.

The intersection is $A\cap B=B$, since every outcome in $B$ has an even die, and therefore also belongs to $A$.

The union is $A\cup B=A$, since every outcome in $B$ is also included in $A$.

The complement is $\bar A=\{(i,j):i,j\in\{1,3,5\}\}$. That is, both dice show odd numbers.

## Independence
Two events $A$ and $B$ are **independent** if the occurrence of one does not affect the probability of the other. #independence

Mathematically, this means:

$$P(A \cap B) = P(A) \times P(B)$$
An equivalent way to express independence is through conditional probability:

$$P(A|B) = \frac{P(A \cap B)}{P(B)} = \frac{P(A)P(B)}{P(B)} = P(A)$$

Knowing that $B$ occurred provides no additional information about the probability of $A$.

> [!tip] Dependence is the driving force behind predictive modeling
> Probability theory often benefits from independence because it simplifies calculations. 
> 
> However, **predictive models rely on dependence**: knowing something about previous events or observed variables should help us predict future outcomes. See [[Correlation|correlation]].

## Conditional Probability
When two events are correlated, there is a dependency between them which makes calculations more difficult. So, we use the #conditional-probability of $A$ given $B$:

$$P(A|B) = \frac{P(A \cap B)}{P(B)}$$

Back to the dice, with $A$ = "at least one die is even" and $B$ = "sum is 7 or 11". The conditional probability of $A$ given $B$ is:
$$P(A|B) = 1$$
since every roll in $B$ already contains an even die, so $A \cap B = B$.

And the conditional probability of $B$ given $A$ is:
  $$P(B|A)= \frac{P(A \cap B)}{P(A)} = \frac{P(B)}{P(A)} = \frac{8/36}{27/36} = 8/27$$

This matters because **classification problems generally reduce to computing conditional probabilities**: the likelihood of an event $A$ (this email is spam) given some evidence $B$ (the distribution of words in it).

Our primary tool to compute conditional probabilities will be #bayes-theorem,
which reverses the direction of the dependencies:
$$P(B|A) = \frac{P(A|B)\,P(B)}{P(A)}$$

Often it proves **easier to compute probabilities in one direction than another**, as in the dice problem: by Bayes theorem $P(B|A) = \frac{1 \times 8/36}{27/36} = 8/27$, exactly what we got before.

## Probability Distributions
A **random variable** assigns a numerical value to each possible outcome of a random experiment. Each value has an associated probability.

For example, the sum of two tossed dice is a random variable that can take values from 2 to 12. Each value's probability is determined by adding the probabilities of all outcomes that produce that sum.

A random variable's probability distribution can be represented by two functions: its **probability density function** (PDF) and its **cumulative distribution function** (CDF).

![[dsdm-2-2.png]]
> The PDF (left) and CDF (right) of the sum of two dice. They contain exactly the same information but look very different.

### Probability Density Function
The #pdf maps each possible value of a random variable to its probability:
$$P(X = k)$$

>[!note] Histograms vs. PDFs
>A pdf looks like a **histogram**, but they differ in nature:
>- **Histograms** are statistical: they reflect the counts of what was actually observed.
>- **PDFs** are probabilistic: they represent the underlying chance that the next observation takes value $k$.
> 
>To turn a histogram $h$ into a PDF, divide each bucket's count by the total number of observations:
>
>$$P(X = k) = \frac{h(X = k)}{\sum_x h(x)}$$
>
>This is how we **estimate probabilities from observations** in practice.

### Cumulative Distribution Function
The #cdf gives the probability that a random variable takes a value less than or equal to a given threshold. 

The CDF is defined as the running sum of the PDF:
$$C(X \le k) = \sum_{x \le k} P(X = x)$$

> [!note] PDFs vs. CDFs
> The PDF and CDF **carry the same information**, and you can move between them:
> 
> $$P(X = k) = C(X \le k) - C(X \le k - \delta)$$
> 
> where $\delta$ is the step size between consecutive possible values ($\delta = 1$ for integer distributions).
