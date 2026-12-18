---
layout: post
title: Intrinsic representation of automatic differentiation
excerpt_separator:  <!--more-->
---

One may have encountered terms like _pullback_ and _pushforward_ in `jax`'s [The autodiff cookbook: JVPs and VJPs](https://docs.jax.dev/en/latest/301/cookbook.html).
These are jargons from differential geometry which I learned in grad school from the wonderful [Alenjandro Uribe](https://lsa.umich.edu/math/people/faculty/uribe.html).
For those in UM, I strongly recommend taking MATH591 when he's teaching the course.
He's definitely one of the best teachers I've met in my many years of schooling of at least 25 years of taking classes since kindergarden.

Anyway, I did not take freshmen calculus nor gone through grueling physics/engineering courses with heavy calculus, so always found it hard to follow the standard presentation of automatic differentiation.
In particular, reverse mode AD was very difficult to comprehend and its relationship to the forward mode AD was even more obscure.
People often say AD and backprops are merely chain rules but it helped very little in writing actual codes in `jax`.

Given the use of diffgeo terms in `jax`, I wondered if there's an _intrinsic_ way to represent AD and it turns out to be very simple.
Assuming that the readers are familiar with diffgeo terms like pullback and pushforward, and the manipulations thereof, I'll explain how forward and reverse mode ADs are naturally connected.

Let's consider a loss function $L:\mathbb{R}^d \rightarrow \mathbb{R}$.
One could consider an abstract manifold $M$ instead of $\mathbb{R}^d$ and it does not complicate the logic any further except for the non-Euclidean metric and the associated musical isomorphism when converting to coordinates.
I simply chose $M=\mathbb{R}^d$ to keep our footing on the usual neural network optimization task.
Also it takes fewer latex commands to write $M$ instead of $\mathbb{R}^d$.
The usual gradient can be thought of as the coordinates of the pushforward $dL:T_pM \rightarrow \mathbb{R}$.
In other words, $dL$ holds all the information of the gradient (up to isomorphism).

In neural networks, the loss function appears as a composition of many layers
$$
L = f_n \circ \cdots \circ f_1 \circ \mathrm{id}.
$$
The pushforward is 
$$
dL = df_n \circ \cdots \circ df_1 \circ \mathrm{id}.
$$
The computation proceeds as right-to-left, or from $df_1$ to $df_n$, representing the order of forward mode AD.
One might have noticed the presence of the identity map $\mathrm{id}$.
This is to represent the initialization of the initial variables in textbook AD implementations.
The actual gradient values are the coordinates of $dL$ and those coordinates can be extracted by applying $dL$ to the basis of $TM$.
The collection of the basis in coordinate form is the identity matrix.
Hence, the initialization is the implementation corresponds to applying $dL$ to the basis vectors.

For reverse mode AD, we may write $L$ as
$$
L = \mathrm{id} \circ f_n \circ \cdots \circ f_1.
$$
We simply moved the identity to the front.
The pushforward is again
$$
dL = \mathrm{id} \circ df_n \circ \cdots \circ df_1.
$$
Now identify $\mathrm{id}$ as the covector in $\mathbb{R} = \mathbb{R}^1$.
The pullback's definition implies
$$
dL = f_1^* (\mathrm{id} \circ df_n \circ \cdots \circ df_2) = f_1^* f_2^* (\mathrm{id} \circ df_n \circ \cdots df_3) = \cdots
$$
and behold
$$
dL = f_1^* f_2^* \cdots f_n^* (\mathrm{id})
$$
which evaluates from $f_n^* $ to $f_1^* $.
This is precisely the order of reverse mode AD.
Initializing to $1$ at the beginning of reverse mode AD amounts to applying $f_1^* \cdots f_n^* $ to $\mathrm{id}$.

So it turns out that forward and reverse mode ADs are the same computation evaluated in _dual_ ways, 
something a lot of people would have expected and also has been known for a long time.
An exercise I leave it to the readers that can be helpful is writing the points on which the pushforward and pullback maps are evaluated.
This clarifies why reverse mode evaluation initially requires the forward pass.
