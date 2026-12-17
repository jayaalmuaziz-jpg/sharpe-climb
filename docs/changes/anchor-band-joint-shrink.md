# Trust the anchor/reference book more, trade less

The head blends the anchor sleeve at 35% with the primary drift sleeve, executes with a 1.4x cost deadband, and lets the joint book weigh its drift forecast at full strength against the reference book. This change sets ANCHOR_W to 1.0, widens the execution BAND to 3.0, halves the joint book's forecast mu against the reference book, and lowers AVERSION 38 to 18 with GROSS_BONUS 4.1e-5 to 5.5e-5 so mean gross stays clear of the 0.5 floor.

Public samples (tools/backtest.mjs, 32 paths, in-sample): candidate Sharpe 6.98 vs head 6.70, delta 0.279, rho 0.981, mean gross 0.584, turnover 0.90x head, delta at double costs 0.474, peek ic_hour 0.003. Positive on both 16-path halves (0.272 / 0.311).
