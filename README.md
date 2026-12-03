# CPS-5301 Assignment 3: Design patterns for the Keanu's Candy shopping cart

Kean University, CPS-5301 Advanced Software Engineering, Fall 2026.

**The design:** [A3-DesignPatterns-Thompson.pdf](A3-DesignPatterns-Thompson.pdf)
(one page). [`a3.html`](a3.html) is the source it was printed from.

## What this assignment was

An individual **design assignment with no code**. I picked one feature of the
Keanu's Candy store and designed it with two design patterns, each solving a
different problem. For each pattern I explained why it fits, how its classes
work together, and one request traced step by step, with a class diagram. All
of it had to fit on one page.

## Why the shopping cart

I owned the shopping cart story (US-04) in our Assignment 2 plan, so designing
it here carried the same feature forward. Two separate problems show up in it:
pricing the cart lines, and keeping the page up to date when the cart changes.

## The two patterns

**Strategy: pricing each cart line.** The store prices candies in different
ways: regular price, a 3-for-2 bundle deal, and by weight for pick-and-mix. The
owners also keep adding promotions. Without Strategy, the cart would need a
growing `if/elif` chain that has to be edited and retested for every new sale.
With it, `CartItem` holds a `PricingStrategy` (`RegularPricing`,
`BundlePricing` or `WeightPricing`) and calls `price(unitPrice, qty)` without
knowing which one it has. A new promotion is just one new class.

**Observer: keeping the page in sync with the cart.** When the cart changes,
the cart icon count, the order summary and the low-stock warning all have to
update. Without Observer, the cart would call each display directly and depend
on every UI class. With it, `ShoppingCart` notifies the `CartObserver`s that
registered with it, so new displays can be added without touching the cart.

## Where it went next

In the final project ([cps5301-final-candy-store](https://github.com/thompmic/cps5301-final-candy-store))
I built the real cart, and priced the bundle deal with the **Decorator**
pattern instead (a `BundleDeal` wrapping a line price). That fit the code
better once the pricing rules stacked on top of each other.

AI assistance: I used Claude to suggest pattern options and to help me make the
wording, structure and diagram layout clearer. I made the design choices.
