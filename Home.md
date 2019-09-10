Welcome to the questrade-reconcile wiki!

The QuestradeReconcile macro is python code that uses the Questrade application programming interface (API) to fetch account, position, balance, equity, 30 day activity, and dividend data into a LibreOffice spreadsheet file.

This script is meant to be run infrequently to help provide a dashboard view when, for example, re-balancing a portfolio. It is not meant to track real time market conditions.

![Run Questrade Reconcile Macro](https://github.com/kerouac01850/questrade-reconcile/blob/master/Documentation/RunQuestradeMacro.png)

# Roadmap (TODO)

1. Underlying questrade-api-1.0.3 library missing support for Rate limit headers and Exceeding limits. (DONE)
2. Setup is too complicated and needs to be simplified:
   a) Fork questrade-api-1.0.3  & make sub-project. (DONE)
   b) Fix exception handling: there basically is none. (DONE).
   c) Embed the macro directly into the sample spreadsheet file. (IN PROGRESS)
3. Included Sample spreadsheet file is minimal. A more fully featured dashboard would be a lot more useful.

![Portfolio Dashboard View](https://github.com/kerouac01850/questrade-reconcile/blob/master/Documentation/PortfolioDashboardView.png)
