# Mathematical Model of `RaffleService::executeDraw`

## Model type

`executeDraw` is a finite, randomized state transition, so a stochastic function is a more faithful model than a differential equation. The model below describes both its repeat-request behavior and its winner-selection algorithm.

## 1. Repeat requests and serialization

Let `r` be a raffle, `status(r)` its current status, and `W_r` the winners already recorded for its associated draw. After taking a database row lock, the method follows this rule:

\[
D(r) =
\begin{cases}
\text{return } W_r, & \text{if } status(r)=\text{DRAW\_COMPLETED} \text{ or } W_r\ne\varnothing,\\
\text{perform a new draw}, & \text{otherwise.}
\end{cases}
\]

If winners exist but the raffle is not marked complete, the method repairs the status and returns those winners without drawing again. The row lock serializes concurrent requests for the same raffle; the draw and its database writes are performed in a transaction.

## 2. Winning-option selection

Let the raffle's parsed option list be \(\mathcal O_r = \{o_1,\ldots,o_m\}\). If it is nonempty, one option is selected uniformly:

\[
O^* \sim \operatorname{Uniform}(\mathcal O_r),
\qquad
\Pr(O^*=o_j)=\frac{1}{m}.
\]

The selection is independent of ticket counts. If there are no valid options, no winning option ID is available and winner selection is skipped.

## 3. Eligible ticket bundles

Let \(\mathcal T_r\) be the tickets for raffle \(r\) whose payment status is `SUCCESS`. For a ticket \(t\), let \(a_t\) be its selected option value and \(q_t\) its stored quantity. Given a selected option with ID \(\operatorname{id}(O^*)\), the eligible bundles are:

\[
\mathcal E_r = \{t\in\mathcal T_r : a_t=\operatorname{id}(O^*)\}.
\]

Each eligible bundle receives a positive draw weight:

\[
w(t)=\max(1,q_t).
\]

Thus a non-positive or missing quantity counts as one entry.

## 4. Entrant grouping and draw size

Eligible bundles are grouped by customer ID. A bundle without a customer ID is treated as its own entrant, keyed by that ticket's ID. For each entrant \(i\), let \(B_i\) be their eligible bundles and define:

\[
W_i=\sum_{t\in B_i}w(t),
\qquad
W=\sum_i W_i,
\qquad
n=\text{number of entrant groups}.
\]

If the raffle's configured maximum number of winners is \(M\), the number of winner slots is:

\[
K=\max\bigl(0,\min(n,M)\bigr).
\]

## 5. Winner selection

Entrants are selected sequentially, weighted by their total entries, without replacement. Let \(R_j\) be the set of entrants remaining before winner slot \(j\). Then:

\[
\Pr(I_j=i\mid R_j)=\frac{W_i}{\sum_{h\in R_j}W_h},
\qquad i\in R_j,
\]

and after selection \(I_j\) is removed from \(R_j\). Equivalently, for any distinct ordered sequence \((i_1,\ldots,i_K)\):

\[
\Pr(I_1=i_1,\ldots,I_K=i_K)
=\prod_{j=1}^{K}
\frac{W_{i_j}}{W-\sum_{h=1}^{j-1}W_{i_h}}.
\]

This is a size-biased ordering: an entrant with more eligible tickets is more likely to be selected, but cannot win more than once in the draw.

After entrant \(I_j=i\) is selected, the specific bundle credited with the win is also chosen by weight:

\[
\Pr(T_j=t\mid I_j=i)=\frac{w(t)}{W_i},
\qquad t\in B_i.
\]

## 6. Prize assignment and state update

For winner rank \(j\), the prize description is `prizeConfig[j - 1].prizeName` when that tier exists; otherwise it is an empty string. The saved winner record includes the selected option ID and label, ticket/customer details, and `PENDING_PAYOUT` status. The response also includes:

- `customerEntries` = \(W_i\), the selected entrant's total weight;
- `totalDrawEntries` = \(W\), the original total eligible weight;
- `ticketQuantity` = the credited bundle's stored quantity (not the fallback weight).

After a normal draw attempt, the raffle status is set to `DRAW_COMPLETED`, and the selected option's name and ID are saved on the raffle. If an option was selected but no paid tickets chose it, the winning option is still saved and the winner list is empty. If no valid option was selected, winner selection is skipped and the option fields are empty.

## Compact function form

Combining the steps, for an unfinished raffle:

\[
\operatorname{executeDraw}(r)=
\left(
O^*,
\operatorname{PPSWOR}_{K}(\{(i,W_i)\}),
\{T_j\}_{j=1}^{K},
\text{status}'=\text{DRAW\_COMPLETED}
\right),
\]

where `PPSWOR` denotes sequential probability-proportional-to-weight sampling without replacement, and each \(T_j\) is selected from the chosen entrant's bundles using the same ticket weights. If \(K=0\), or no valid winning option/eligible bundles exist, the winner sequence is empty.

## Example

Suppose the winning option has two eligible entrants: A has bundles of quantities 3 and 2, and B has a bundle of quantity 3. Then \(W_A=5\), \(W_B=3\), and \(W=8\). The first pick selects A with probability \(5/8\) and B with probability \(3/8\). If both are winner slots, the second pick is the entrant not selected first. If A wins, its credited bundle is selected with probabilities \(3/5\) and \(2/5\).
