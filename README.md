# Financial Calculators

Two calculators built in **JavaScript**, both handling invalid input properly instead of
producing `NaN` on screen.

## Calculator 1 — basic operations

A standard calculator with a display and the four operations. The result comes from
evaluating the expression string, guarded by error handling:

```javascript
try {
  let resultado = eval(display.value);
  if (isNaN(resultado) || !isFinite(resultado)) {
    display.value = "Erro";
  } else {
    display.value = resultado;
  }
} catch (error) {
  display.value = "Erro";
}
```

`eval` is convenient here but is not acceptable in production — it executes whatever
string it is given. The correct approach is a small parser, or a library such as
`math.js`. This exercise used `eval` to focus on the interface and the error handling.

## Calculator 2 — savings goal

The more interesting one. Given an initial amount, a monthly deposit and a monthly
interest rate, it simulates how many months it takes to reach a savings goal:

```javascript
while (saldoAtual < objetivo && meses < maxMeses) {
  saldoAtual = saldoAtual * (1 + jurosMensal);  // interest on the current balance
  saldoAtual += depositoMensal;                 // monthly contribution
  meses++;
}
```

It then reports the final balance, the number of months, the total contributed and the
total earned in interest, so the user sees how much of the result came from saving and
how much from interest.

## Validation

Every field is checked before the calculation runs:

| Rule | Behaviour |
|---|---|
| Empty field | Alert naming the field |
| Not a number | Alert asking for a valid number |
| Zero or negative | Alert requiring a positive value |
| Goal already reached | Reports it directly, without running the loop |

Any negative value typed into a field is reset to zero on input, so the invalid state
never reaches the calculation.

**The loop is bounded.** `maxMeses = 1200` (100 years) stops the simulation when the goal
is unreachable — with a zero interest rate and a deposit too small, the loop would
otherwise never end. When the limit is hit, the program says so instead of hanging.

## How to view

```bash
git clone https://github.com/MariahBork/calculadora_univali.git
cd calculadora_univali/"Aula 4 - Atividade"
```

- `casa/calculadora_financeira.html` — the savings calculator
- `sala/calculadora_financeira.html` — the basic calculator

Open either in the browser; there is no build step.

## Structure

```
Aula 4 - Atividade/
├── casa/
│   ├── calculadora_financeira.html
│   ├── calculadora_financeira.css
│   └── calculadora_financeira.js      savings goal simulation
└── sala/
    ├── index.html
    ├── calculadora.js                 display and operations
    ├── funcoes.js
    └── aula4.js                       fuel cost exercise (Node)
```

## A bug that was fixed here

`aula4.js` — a fuel cost exercise that runs in Node — used `kmPorLitro` while declaring
the variable as `precoPorLitro`. The script threw `ReferenceError: kmPorLitro is not
defined` on every run and never printed a result. It now reads the value the variable
actually holds.

## What I would do differently

- **Replace `eval`** with an explicit expression parser: safer, and it rejects malformed
  input instead of evaluating it.
- **Show results in the page**, not with `alert()`. The savings calculator reports its
  breakdown in a popup, which is easy to miss.
- **Handle interest as a decimal rate** from the start, instead of dividing by 100 in the
  middle of the calculation.
- **Test the loop with edge cases** — zero interest, deposit lower than the goal, goal
  already reached — each of which is a separate branch today.

---

**Author:** Mariah Bork · Computer Science, Univali
