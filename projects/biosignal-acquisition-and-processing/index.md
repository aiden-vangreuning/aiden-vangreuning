---
layout: single
title: Biosignal Acquisition & Processing Laboratory Portfolio
no_lightbox: true
permalink: /projects/biosignal-acquisition-and-processing/
classes: project-page
toc: true
toc_label: "On this page"
toc_sticky: true
---

## Overview
This portfolio brings together biosignal laboratory work from three courses: Signals and Systems II, Biomedical Signal Analysis and Rehabilitation Engineering. Across them I recorded ECG (bipolar limb leads), EEG (10–20 placement, gold cup electrodes), EMG, pulse oximetry and blood pressure using Biopac and Vernier systems, collected accelerometer and force-plate data for balance and postural analysis. The signals were processed in MATLAB through these different methods: filter design, Einthoven's law estimation, synchronized averaging, Pan–Tompkins QRS detection, windowed EMG feature extraction and center-of-pressure analysis. Each lab was documented in a report covering methods, results and limitations.

These were course exercises using standard methods. I applied established techniques and did not develop original algorithms. The Biomedical Signal Analysis labs used datasets provided by the course, while the Signals II and Rehabilitation Engineering labs involved recording or collecting data.

{: .notice--info}
**Project Type:** Course Laboratory Series (three courses)  
**Duration:** 4 months (separate single academic terms for Signals and Systems II; Rehabilitation Engineering and Biomedical Signal Analysis respectively)  
**Focus Areas:** Biosignal Acquisition · Filtering and Event Detection · Noise and Artifact Handling · Posturography  
**Role:** Signals II and Rehabilitation labs were collaborative. The Biomedical Signal Analysis reports were written individually.

Related project: [ECG Signal Processing in Elderly Diabetes and Cerebromicrovascular Disease]({{ site.baseurl }}/projects/signal-processing-cerebromicrovascular-disease/), which applies the same Pan–Tompkins method to a clinical database.

---

## Motivation
Biosignals are small, noisy and easily contaminated. ECG picks up power-line interference, baseline wander and muscle activity; EEG is dominated by eye-blink and muscle artifacts; and EMG and accelerometer signals vary with electrode placement, sensor orientation and the subject's movement. Interpreting any of them depends on acquiring them carefully and handling noise without distorting the signal underneath.

The purpose of these labs was to practice that full chain on real and provided recordings: acquire or load a signal, characterize its noise, choose and justify a processing method, extract quantitative features and report what the result can and cannot support.

---

## Design Rationale
Each lab used a standard method chosen for a stated reason:

- **Filter families:** Butterworth filters for a flat passband that doesn't distort amplitude, and Chebyshev Type I filters for a sharper transition at the cost of passband ripple. Both were compared on the same ECG leads at several orders.
- **ECG noise removal:** a 60 Hz notch for power-line interference, a Hanning low-pass for high-frequency noise because of its inherent stability, and a derivative-based high-pass for baseline wander because it keeps high gain at low frequencies. The three were combined by convolution.
- **Synchronized averaging:** used where signal and noise spectra overlap, so linear filters fail. It assumes repeated, time-aligned events and zero-mean noise uncorrelated with the signal.
- **Pan–Tompkins detection:** a slope-, amplitude- and width-based QRS detector whose stages (band-pass, differentiation, squaring, moving average, adaptive threshold) each emphasize the QRS complex and suppress P and T waves.
- **Windowed EMG features and center-of-pressure measures:** short-time features track changes in muscle activity over time, and total excursion and mean velocity of the center of pressure give comparable postural-stability measures.

---

## Laboratory Work by Course

### Signals and Systems II (Biopac and Vernier recordings)
- **Pulse oximetry and blood pressure:** recorded heart rate, PPG and SpO2 at rest and during a 30-second breath-hold, and blood pressure at rest and after exercise, then plotted and quantified in MATLAB
- **EMG:** recorded upper-extremity EMG during contractions; applied short-time (windowed) analysis with five features (mean rectified signal, variance, dynamic range, average power and RMS); compared window sizes; and applied linear regression between the features and force
- **ECG:** recorded bipolar limb leads (wrists and ankles, right ankle as ground); compared recorded potentials with Einthoven's law estimates and computed the mean electrical axis; applied template matching with manual and automatic triggers and synchronized averaging over different numbers of pulses; recorded motion artifacts and used Einthoven-based estimates to recover affected leads; examined FFT magnitude spectra of each lead; and compared Butterworth and Chebyshev Type I filters at orders 4, 8, 20 and 50 using Bode plots and before-and-after traces
- **EEG:** recorded gold cup electrodes in the 10–20 system (Fp1, Fp2, FpZ as ground, O1, O2 and A1 on the left mastoid) under eyes-open, eyes-closed, blink, motion and chewing conditions; designed a 0.5–22 Hz Butterworth band-pass pre-filter and a Butterworth filter bank for the delta, theta, alpha and beta bands; and compared filtered and unfiltered traces, including the noise removed, across the artifact conditions

### Biomedical Signal Analysis (provided datasets, individual reports)
- **Synchronized averaging of evoked potentials:** averaged 24 provided evoked esophageal-stimulation records (1000 Hz, 0.1–100 Hz band-limited, 511 samples each) over six different ranges of records, and computed SNR and Euclidean distance for each range
- **ECG filtering:** worked from the pre-lab derivations of a 60 Hz notch (200 Hz sampling), a Hanning low-pass and a derivative-based high-pass (designed for a 0.5 Hz cutoff), applied each to a provided ECG individually, combined them by convolution, and examined magnitude and phase responses and spectra
- **Pan–Tompkins QRS detection:** examined each filter's magnitude response and pole-zero plot for stability, then applied the full algorithm (5–15 Hz band-pass, differentiator, squaring, 30-sample moving average, adaptive threshold at 0.3 times the maximum) to four provided 200 Hz ECG files and extracted beat count, R-R interval, QRS length and heart rate

### Rehabilitation Engineering
- **EMG, FES and muscle fatigue:** recorded and processed EMG and force signals (rectification, normalization and low-pass enveloping) across ten contraction segments and compared EMG and force RMS; compared force decline under 30 Hz and 60 Hz stimulation using synchronized averaging; and examined motor threshold and the relation between stimulation amplitude and force
- **Accelerometer-based balance analysis:** aligned and cross-correlated accelerometer X and Y signals from three subjects against ideal-balance reference files, computed correlation coefficients and RMSE, and produced stabilograms; in the final part, collected and analyzed own balance-board recordings
- **Force-plate posturography:** computed center of pressure (left, right and net) from split force-plate ground reaction forces; compared eyes-open and eyes-closed quiet standing using total excursion and mean velocity in the anterior-posterior and medial-lateral directions; and examined tibialis anterior and soleus EMG against center of pressure during slow and fast sway

{: .notice--primary}
**Key Skills & Competencies Developed**
- Multi-modality biosignal acquisition (ECG, EEG, EMG, pulse oximetry, blood pressure, force plate)
- Applying digital filters and handling noise and artifacts in MATLAB
- Applying QRS detection, synchronized averaging and windowed feature extraction
- Posturography and balance analysis
- Technical reporting of methods, results and limitations

---

## Representative Figures

<figure>
  <img src="{{ site.baseurl }}/assets/images/biosignal/pan-tompkins-fig3.png"
       alt="Pan–Tompkins algorithm stages applied to an ECG signal">
  <figcaption>
    Biomedical Signal Analysis: Pan–Tompkins stages applied to one provided ECG file, from the original signal through the band-pass filter, differentiator, squaring, moving average and adaptive threshold. Figure from Pan–Tompkins lab report.
  </figcaption>
</figure>

<figure>
  <img src="{{ site.baseurl }}/assets/images/biosignal/einthoven-lead2-estimate.png"
       alt="Lead II potential estimated from Leads I and III compared with the measured Lead II">
  <figcaption>
    Signals and Systems II: Lead II estimated from Leads I and III using Einthoven's law, compared with the measured Lead II. Figure from ECG lab report.
  </figcaption>
</figure>

<figure>
  <img src="{{ site.baseurl }}/assets/images/biosignal/ta-soleus-emg-cop-slow-sway.png"
       alt="Tibialis anterior and soleus EMG plotted with center of pressure during slow sway">
  <figcaption>
    Rehabilitation Engineering: tibialis anterior and soleus EMG plotted with center of pressure during slow sway. Figure from force-plate posturography lab report.
  </figcaption>
</figure>

---

## Technical Documentation
{: .notice--secondary}

<div class="pdf-links">

**Signals and Systems II**

📄 <a href="{{ site.baseurl }}/assets/pdf/signals-2-lab-1.pdf" target="_blank" rel="noopener"><strong>Signals and Systems II Lab 1: Pulse Oximetry and Blood Pressure (PDF)</strong></a>
<em>Biopac recordings of heart rate, PPG, SpO2 and blood pressure, processed in MATLAB.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/signals-2-lab-2.pdf" target="_blank" rel="noopener"><strong>Signals and Systems II Lab 2: EMG Short-Time Analysis (PDF)</strong></a>
<em>Windowed EMG features, window-size comparison and regression against force.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/signals-2-lab-3.pdf" target="_blank" rel="noopener"><strong>Signals and Systems II Lab 3: ECG Recording, Einthoven's Law and Filtering (PDF)</strong></a>
<em>Bipolar limb-lead ECG, Einthoven estimates, synchronized averaging, motion artifacts and Butterworth and Chebyshev filter comparison.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/signals-2-lab-4.pdf" target="_blank" rel="noopener"><strong>Signals and Systems II Lab 4: EEG Recording and Band Analysis (PDF)</strong></a>
<em>10–20 EEG recordings, band-pass filter design and band isolation across eyes-open, eyes-closed and artifact conditions.</em>

**Biomedical Signal Analysis**

📄 <a href="{{ site.baseurl }}/assets/pdf/signal-analysis-lab-1.pdf" target="_blank" rel="noopener"><strong>Biomedical Signal Analysis Lab 1: Synchronized Averaging of Evoked Potentials (PDF)</strong></a>
<em>Ensemble averaging of provided evoked-potential records, with SNR and Euclidean distance.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/ecg-filtering-report.pdf" target="_blank" rel="noopener"><strong>Biomedical Signal Analysis Lab 2: ECG Filtering (PDF)</strong></a>
<em>Notch, Hanning low-pass and derivative-based high-pass filters, individually and combined.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/pan-tompkins-qrs-detection-report.pdf" target="_blank" rel="noopener"><strong>Biomedical Signal Analysis Lab 3: Pan–Tompkins QRS Detection (PDF)</strong></a>
<em>Frequency-domain analysis of each algorithm stage and QRS detection on four ECG files.</em>

**Rehabilitation Engineering**

📄 <a href="{{ site.baseurl }}/assets/pdf/rehab-lab-1.pdf" target="_blank" rel="noopener"><strong>Rehabilitation Engineering Lab 1: EMG, FES and Muscle Fatigue (PDF)</strong></a>
<em>EMG and force processing, fatigue under 30 Hz and 60 Hz stimulation, and motor threshold.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/rehab-lab-2.pdf" target="_blank" rel="noopener"><strong>Rehabilitation Engineering Lab 2: Accelerometer-Based Balance Analysis (PDF)</strong></a>
<em>Cross-correlation, RMSE and stabilograms from accelerometer balance recordings.</em>

📄 <a href="{{ site.baseurl }}/assets/pdf/force-plate-posturography-report.pdf" target="_blank" rel="noopener"><strong>Rehabilitation Engineering Lab 3: Force-Plate Posturography (PDF)</strong></a>
<em>Center-of-pressure measures and soleus and tibialis EMG during quiet standing and sway.</em>

</div>

<em>Reports are shown as submitted for coursework.</em>

---

## Tools & Technologies
**MATLAB · Biopac · Vernier Sensors · Digital Filter Design**  
**ECG · EEG · EMG · Pulse Oximetry · Blood Pressure**  
**Accelerometry · Force-Plate Posturography · Functional Electrical Stimulation**

---

## Limitations & Future Work
These labs used short recordings, often from one or a few subjects, and several used datasets provided by the course. The methods are standard course techniques, so this work shows familiarity with the methods and not independent algorithm development.

Several of the reports contain results that do not match expected physiological or theoretical behaviour. The reports have not been revised since they were submitted, so they should be read as coursework and as evidence of method familiarity, not as validated measurements.

Future work would start from a larger, better-controlled dataset and add proper validation: repeated trials across more subjects, comparison against annotated reference databases for QRS detection, quantified signal-to-noise ratios before and after processing, and independently written analysis code.

## Reflection
These labs gave hands-on experience acquiring noisy physiological signals and applying standard filtering, detection and feature-extraction methods to them. Working through each processing step showed me how electrode placement, sampling and filter choices affect what can be measured. The weakest parts of the reports were where results were interpreted but could not be validated, which taught me to be explicit about what a recording can and cannot support, and that is the habit I want to carry into research work.

---

← [Back to Portfolio]({{ site.baseurl }}/#projects)
