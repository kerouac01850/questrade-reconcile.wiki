Welcome to the questrade-reconcile wiki!

The QuestradeReconcile macro is python code that uses the Questrade application programming interface (API) to fetch account, position, balance, equity, 30 day activity, and dividend data into a LibreOffice spreadsheet file.

This script is meant to be run infrequently to help provide a dashboard view when, for example, re-balancing a portfolio. It is not meant to track real time market conditions.

![Run Questrade Reconcile Macro](https://github.com/kerouac01850/questrade-reconcile/blob/master/Documentation/RunQuestradeMacro.png)

# Roadmap (TODO)

1. Setup is too complicated and needs to be simplified:
   a) Embed the macro directly into the sample spreadsheet file. (IN PROGRESS) Not really a priority.
2. Included Sample spreadsheet file is minimal. A more fully featured dashboard would be a lot more useful. (IN PROGRESS) Not really a priority.

The dashboard view is implemented and has been fully functional for over a year. The dashboard Spreadsheet is not currently submitted although the underlying LibreOffice BASIC macros that make the dashboard function are here. Anyone with the required programming knowledge could make a secure and useful dashboard Spreadsheet using the submitted code.

This repository is not meant to offer a turnkey application but instead is a useful reference. Nobody ought to allow any application, including this one, access to the Questrade API without first being able to completely understand and audit the code.

![Portfolio Dashboard View](https://github.com/kerouac01850/questrade-reconcile/blob/master/Documentation/PortfolioDashboardView.png)
