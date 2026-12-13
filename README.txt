DRIVERS AND EVOLUTION OF CHATGPT ADOPTION AMONG HIGHER EDUCATION STUDENTS
=========================================================================

This is the code for my MSc dissertation "Drivers and Evolution of ChatGPT Adoption among Higher Education Students: An Explainable Machine Learning Analysis of Global Survey Data (2023 to 2025)" (2026).

I use machine learning to predict and explain heavy ChatGPT use among higher education students. The data comes from the two waves of the Global ChatGPT Student Survey (2023-24 and 2024-25).

RESEARCH QUESTIONS
------------------

- RQ1: Which machine learning model is best at predicting heavy ChatGPT use and which of the theory-based variables are the key predictors?
- RQ2: Did the drivers of heavy ChatGPT use change between 2023-24 and 2024-25?
- RQ3: Are the drivers different for Indian students as opposed to students in the rest of the world?

Heavy use means a student answered 4 (considerably) or 5 (extensively) to Q15 of the survey.

WHAT IS IN THIS REPOSITORY
--------------------------

- ChatGPT_Adoption.ipynb: The full analysis notebook
- ChatGPT_Adoption.html: The same notebook with all outputs, to read without running it
- README.md, README.txt: This description (the .txt version opens in Notepad)
- requirements.txt: The Python packages and versions I used
- wave1.xlsx, wave2.xlsx: The survey data of both waves (CC BY 4.0, see below)

THE DATA
--------

The two survey data files are included in this repository (wave1.xlsx and wave2.xlsx). They come from the Global ChatGPT Student Survey and are openly published on Mendeley Data under the CC BY 4.0 licence, which allows sharing with attribution:

- Wave 1: Ravšelj, D., Aristovnik, A., Keržič, D., Tomaževič, N., Umek, L., Brezovar, N. et al. 2024. Higher education students' early perceptions of ChatGPT: Global survey data [Dataset]. Mendeley Data. DOI: https://doi.org/10.17632/ymg9nsn6kn
- Wave 2: Aristovnik, A., Ravšelj, D., Keržič, D., Tomaževič, N., Umek, L., Brezovar, N., Kessler, S.H., Schäfer, M. et al. 2025. Higher education students' evolving perceptions of ChatGPT: Global survey data from the academic year 2024-2025 [Dataset]. Mendeley Data. DOI: https://doi.org/10.17632/nv2343nwsb.2

All credit for the data goes to the survey authors. I only renamed the files so the notebook can read them.

HOW TO RUN IT
-------------

1. Install Python. I used Python 3.14.2.
2. Open a terminal in this folder and install the packages:

      pip install -r requirements.txt

   The first cell of the notebook can also install them for you.

3. Make sure wave1.xlsx and wave2.xlsx are in the same folder as the notebook (they are included).
4. Start Jupyter and open the notebook:

      jupyter notebook ChatGPT_Adoption.ipynb

5. Run all cells from top to bottom (Kernel, Restart and Run All). The setup section at the top shows the computer and package versions, and the last cell prints the total run time. A fixed random seed (42) gives the same results every time on the same setup.

The saved outputs in the notebook and the HTML file are the results reported in the dissertation. With other package versions or another computer, some XGBoost and SHAP numbers can differ slightly in the third decimal, because XGBoost can give tiny numerical differences across versions and machines. The conclusions do not change. Installing the exact versions in requirements.txt gives the closest match.

MAIN RESULTS
------------

- Random forest predicted heavy use best (test ROC-AUC 0.783), very close to XGBoost (0.782) and ahead of the logistic regression baseline (0.756).
- Hedonic motivation was the strongest driver, followed by performance expectancy and effort expectancy. Ethical concerns went with slightly less heavy use.
- Heavy use rose from 18.0 to 27.4 percent between the waves, but the drivers stayed almost the same.
- For Indian students the model fitted less well (AUC 0.723), but their drivers were the same as for other students.

AUTHOR
------

Anand Surendra Borkar
