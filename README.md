# Hi, I'm Daria

I'm a scientific Python developer in Vienna working in computational neuroscience and neuroinformatics. I build and test software for neurodata, time-series analysis, and reproducible model evaluation. My background is in EEG, sleep research, and experimental design.

## Recent upstream work

I have contributed **35+ merged pull requests across 15+ external scientific Python and neuroinformatics repositories**. A few examples:

- **MNE-Python:** [read SNIRF data marked `A.U.` without rescaling](https://github.com/mne-tools/mne-python/pull/14532) and [update Infomax ICA tests for newer SciPy versions](https://github.com/mne-tools/mne-python/pull/14559). The latter changed the tests, not the algorithm.
- **SleepECG:** [list PhysioNet and NSRR record IDs](https://github.com/cbrnr/sleepecg/pull/360) without downloading recordings. The IDs can be passed directly to the dataset readers.
- **Braindecode:** [show how to switch prediction targets and select recordings](https://github.com/braindecode/braindecode/pull/1596) in an executable tutorial using the existing dataset API.
- **statsmodels:** [test month labels against the active system locale](https://github.com/statsmodels/statsmodels/pull/10677), without hard-coding how abbreviations must be spelled.
- **YASA:** [compare sleep-event intervals using one-to-one overlap matching](https://github.com/raphaelvallat/yasa/pull/278). A single reference event cannot count as several true positives.

[All merged contributions](https://github.com/search?q=is%3Apr+author%3Aviranovskaya+is%3Amerged+is%3Apublic+-user%3Aviranovskaya&type=pullrequests)

## Selected projects

- [NeuroData Release Security Audit](https://github.com/viranovskaya/neurodata-release-security-audit) checks datasets for privacy-relevant metadata, broken references, and archive issues before release. It leaves the source data unchanged. [Beta releases](https://github.com/viranovskaya/neurodata-release-security-audit/releases)
- [Sleep-EEG staging evaluation](https://github.com/viranovskaya/sleep-eeg-staging-evaluation) compares YASA predictions with Sleep-EDF annotations and reports stage-specific errors and recording-level uncertainty.
- [Dense-EEG stop-signal pipeline](https://github.com/viranovskaya/dense-eeg-stop-signal-pipeline) documents quality control, event reconstruction, ICA review, and which processing steps produced each output.

I work with NumPy, SciPy, pandas, scikit-learn, PyTorch, and pytest. For neurodata, I use MNE and BIDS/HED. I'm open to research software and scientific Python roles in Vienna, including positions embedded in research groups.

[ORCID](https://orcid.org/0009-0009-3819-9362) · [LinkedIn](https://www.linkedin.com/in/agafonova-neuro/) · [Email](mailto:agafonovadaria97@gmail.com)
