# Quantum Portfolio Optimization with QAOA

I built this to teach myself how quantum optimization actually works on a real problem instead of just reading about it. It takes the classic Markowitz portfolio problem, rewrites it in a form a quantum computer can handle, and solves it with QAOA on real FTSE 100 data. Then it checks, honestly, whether the quantum approach was worth it.

Short answer: at the sizes I could simulate, no. The project is mostly about understanding *why*, which turned out to be the interesting part.

## The problem

Picking a portfolio is really a yes/no problem. Out of a list of stocks, which handful do you actually hold? You want high return and low risk, and those two pull against each other. Markowitz turns this into minimising

``` 
q · xᵀΣx  −  μᵀx
 
```

where `x` is a vector of 0/1 choices (hold the stock or not), `μ` is each stock's expected return, `Σ` is the covariance matrix (each stock's own risk on the diagonal, how stocks move together off it), and `q` sets how much you care about risk versus return. Add a rule that you pick exactly `B` stocks and you get a QUBO, which happens to be exactly the shape QAOA expects.

## How it works

1. Pull a year of daily FTSE 100 prices with `yfinance`, convert to returns, and compute `μ` and `Σ`.
2. Build the QUBO, folding the "pick exactly B" rule in as a penalty term.
3. Solve it two ways: an exact classical solver for the ground truth, and QAOA, so I can grade QAOA against the answer I already know is correct.

One thing that caught me out early: `yfinance` gives the columns back alphabetically, not in the order I typed the tickers, so for a while I was reading the results off the wrong stocks. Pulling `names = list(returns.columns)` straight from the data fixes it. Small bug, but a good reminder that a numpy array carries an order, not labels.

## What I found

### 1. On 5 stocks, QAOA lands on the exact answer

| Method | Picks | Objective |
|--------|-------|-----------|
| Exact  | HSBA + RIO | −0.16572 |
| QAOA   | HSBA + RIO | −0.16572 |

With 5 stocks there are only 10 possible two-stock portfolios, so this is easy. Even a single QAOA layer gets it right, which says more about the problem than about the algorithm. So I made it harder.

### 2. On 8 stocks, more layers buys reliability, not accuracy

Here the exact best portfolio is GSK + HSBA + SHEL. QAOA starts from random angles, so a single run is basically one sample. I ran each depth five times:

| Layers (reps) | mean gap to optimum | how often it found the optimum |
|:---:|:---:|:---:|
| 1 | 0.0222 | 60% |
| 2 | 0.0053 | 80% |
| 3 | 0.0000 | 100% |

![reliability vs depth](reps_reliability.png)

This one surprised me. Extra layers don't make the *best* run any better, the best run already hits the optimum at every depth. What they change is how *often* QAOA gets there. One layer only found the right portfolio 60% of the time; three layers found it every time. You'd never see this from a single run, it would just look lucky or broken depending on the seed. Running it multiple times is what turns a QAOA execution into an actual measurement.

### 3. Simulating this on a normal computer falls apart fast

To simulate `n` qubits you have to hold `2ⁿ` complex numbers in memory. I timed one simulation as the problem grew:

![the exponential wall](exponential_wall.png)

Below about 10 qubits the time is nearly flat, because the real work is tiny and you're mostly measuring Python's fixed overhead. Past that the `2ⁿ` term takes over and the curve climbs in a straight line on a log axis, which is what exponential growth looks like.

Pushing the numbers further: 30 stocks needs roughly 17 GB of RAM for a single state, so my 64 GB laptop runs out somewhere around 31 to 32 qubits. 40 stocks would need about 17 TB. That isn't the laptop being weak, it's the `2ⁿ` scaling, and it's the exact wall that real quantum hardware is meant to get past.

## So was it useful?

Not at this scale, and I think being straight about that matters more than pretending otherwise. The classical solver answers instantly and is guaranteed correct. QAOA just reproduces that same answer while doing a lot more work. QAOA would only start to pay off on problems too big for classical methods, but those are also too big to simulate QAOA on. That tension, where the regime QAOA is good for is exactly the one you can't reach on a laptop, is the main thing I took from the project.

Two other things worth flagging. `μ` and `Σ` are just last year's realised numbers, so they describe what happened, not what will happen, which is the usual weak spot of mean-variance. And none of this is investment advice, it's a learning project.

## Running it

```bash
python -m venv .venv
# Windows:      .venv\Scripts\Activate
# macOS/Linux:  source .venv/bin/activate
pip install qiskit qiskit-optimization qiskit-algorithms yfinance numpy matplotlib
```

Then open `experiment.ipynb` and run the cells top to bottom. The 8-stock reliability sweep is the slow part (it's fifteen QAOA runs), everything else is quick.

Built with Python, Qiskit, qiskit-optimization, qiskit-algorithms, yfinance, NumPy and Matplotlib.
