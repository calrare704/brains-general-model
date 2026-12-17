Supplementary code for the paper "Consensus via Generating Sets in
Multi-Agent Opinion Dynamics under Changing Influence, Bias, and Partial Synchrony" by Sophia Knight, J. Paz, C. Ramírez, C. Rocha and F. Valencia.

Contents

  appendices.pdf        Appendix A (Preliminaries) and Appendix B
                        (Proofs) of the paper.
  genset_example.ipynb  Python implementation of Example 3.8
                        ("Consensus from generating set"). It reproduces
                        the two runs of Fig. 2(b) and simulates the
                        example from any initial opinions.

Running the notebook

  A. On your own computer (no account needed). With Python 3, install
     numpy, matplotlib and Jupyter, for instance

         pip install numpy matplotlib notebook

     then run

         jupyter notebook genset_example.ipynb

     and choose Run > Run All Cells.

  B. In a web browser, with nothing to install (a Google account is
     needed, and the code runs on Google's servers): open
     https://colab.research.google.com, choose File > Upload notebook,
     select genset_example.ipynb, and choose Runtime > Run all. If Colab
     warns that the notebook was not authored by Google, choose
     Run anyway.

  Within a minute, a report on the run and an animation of it appear
  at the end of the notebook.

Reproducing Fig. 2(b)

  The default parameters give the run of the top panel (consensus):
  initial opinions (0.2, 0.8, 0.5, 0.2, 0.5, 0.9), random scheduler,
  K = 3, seed 5, 30 steps. Setting x3 = 0.95 in the Parameters cell
  and running all cells again gives the run of the bottom panel (no
  consensus). The same cell selects other initial opinions and the two
  other schedulers of the example ("opinion-dependent" and
  "synchronous"); setting solve_for_x4 = True (a checkbox in Colab)
  enforces the consensus condition 2*x1 + x2 = 2*x3 + x4 of
  Example 3.8.

Tested with Python 3.13, numpy 2.5 and matplotlib 3.11 (Jupyter).
