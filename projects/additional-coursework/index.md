---
layout: single
title: Additional Coursework Portfolio
no_lightbox: true
permalink: /projects/additional-coursework/
classes: project-page
---

## Overview
This page collects laboratory reports, literature reviews and design assignments from seven further biomedical engineering courses: Cardiovascular Biomechanics, Human-Computer Interaction, Rehabilitation Engineering, Biomaterials, Biomechanics, Anatomy and Physiology. Each course has its own section below, with what the work covered, how it was done, my role, who I worked with and every relevant report.

Together the work covers computational simulation, mechanical and materials testing, literature review, interview-based case study, interface design and scientific communication. Most of it was done in pairs or groups, and each section states what I did.

{: .notice--info}
**Project Type:** Academic Coursework Portfolio  
**Duration:** Multiple terms, 2022–2025 (each section lists its own term)  
**Focus Areas:** Simulation · Mechanical Testing · Literature Review · Interface Design  
**Role:** Individual and group work; see each section for my specific role

*The biosignal laboratory work from the Rehabilitation Engineering course is on the [Biosignal Acquisition & Processing]({{ site.baseurl }}/projects/biosignal-acquisition-and-processing/) page.*

---

## Cardiovascular Biomechanics: CFD Simulation with SimVascular

{: .notice--info}
**Course:** Cardiovascular Biomechanics  
**Duration:** Feb.–Apr. 2025  
**Focus Areas:** CFD · Hemodynamics · SimVascular  
**Role:** Collaborative work on two simulation projects. SimVascular work, calculations and report writing were split equally.

**Report 1: Aortic coarctation model.** Written as a consulting report for a fictional client, using a patient MRI provided by the course.
- Built the model in SimVascular: pathlines, lumen segmentation, then a volumetric mesh
- Calculated total vascular resistance from the provided pressure and flow values, and derived RCR (Windkessel) outlet boundary conditions for the five outlets, assuming 91% distal and 9% proximal resistance
- Ran a four-mesh convergence study (about 75,000 to 600,000 elements) tracking velocity, wall shear stress and inlet-to-outlet pressure drop
- Checked conservation of mass across the outlets (0.01% error), compared the pressure drop with a Poiseuille estimate, and compared flow and wall shear stress with published values
- Checked the flow split between the head and neck branches and the lower body against the expected 25% / 75%, and calculated revised RCR parameters aimed at that split

**Report 2: Benchtop system versus CFD.** A fictional medical-device scenario in which a benchtop flow loop was assessed for testing vascular devices, using idealized stenosed-artery models and benchtop measurements provided by the course.
- Converted benchtop sensor voltages to pressures and calculated pressure drops across a straight pipe and 75% and 50% diameter stenosis models at four flow rates
- Compared the measured drops with Bernoulli and Poiseuille estimates and with SimVascular CFD results
- Ran a four-mesh convergence study on the severe-stenosis model
- Concluded that the benchtop system showed pressure loss beyond what the simulations predicted and recommended improving it

**Limitations.** The benchtop data and the client scenarios were provided as fictional course cases. In Report 1 the simulated flow and wall shear stress came out below literature ranges, which the report attributes to assumed modelling parameters, and the flow split did not match the expected 25% / 75%. In Report 2 the severe-stenosis mesh was not fully converged and one flow rate gave an outlier, which the report notes. Both reports are unrevised.

<figure>
  <img src="{{ site.baseurl }}/assets/images/coursework/cfd-pressure-wss.png"
       alt="Aortic 3D models showing pressure (left) and wall shear stress (right)">
  <figcaption>
    Aortic 3D models showing variations in pressure (left) and wall shear stress (right).
  </figcaption>
</figure>

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/cfd-report-1.pdf" target="_blank" rel="noopener"><strong>Cardiovascular Biomechanics Design Project 1 Report: Aortic Coarctation Model and Mesh Convergence (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/cfd-report-2.pdf" target="_blank" rel="noopener"><strong>Cardiovascular Biomechanics Design Project 2 Report: Benchtop Flow Loop Compared with Analytical and CFD Estimates (PDF)</strong></a>

---

## Human-Computer Interaction

{: .notice--info}
**Course:** Human-Computer Interaction  
**Duration:** Jan.–Apr. 2025  
**Focus Areas:** Literature Review · Research Ethics · Interface Design  
**Role:** VR report and Lab 2 individually. Lab 1 pilot data included five participants collected by a classmate.

**VR therapy report (individual).** A literature review of virtual reality in physical and mental therapy, using 11 sources including UHN's KITE labs.
- Examined effectiveness, cost, discomfort and standardization limits. Covered the history of VR in medicine, then two applications: PTSD (VR exposure therapy combined with CBT, a low-cost photoscan case report and graded exposure therapy) and post-stroke and lower-extremity rehabilitation (game-based and immersive systems, a meta-review and the KITE labs)
- Analyzed shared limitations (cost, technical limits, discomfort and sensory mismatch, privacy and ethics, lack of standardized protocols) and proposed improvements such as individualized, adjustable hardware and standardized adverse-effect measures

**Lab 1: psychophysics pilot.** A threshold-detection experiment on the lowest audible tone frequency by age.
- Designed the procedure: a free online tone generator on computer speakers, starting at 10 Hz and increasing in 1 Hz steps until the participant verbally confirmed hearing the tone
- Drafted the informed consent form (purpose, procedure, risks, confidentiality, voluntary participation)
- Tested two participants and combined their data with five participants collected by a classmate, then averaged and plotted by age group in Google Sheets
- *Limitations:* a very small sample and consumer speakers, not a calibrated audiometric setup, so this is an exploratory exercise and the report's frequency results should not be treated as accurate thresholds

**Lab 2: fall-detection interface (individual).** The interface for a wearable fall-detection system for older adults, including screen wireframes, a needs analysis and an assessment against HCI design principles. The design is conceptual and was not built or user-tested.

<figure>
  <img src="{{ site.baseurl }}/assets/images/coursework/fall-detection-alert-screen.png"
       alt="Conceptual fall-detection alert screen with SOS button and countdown timer">
  <figcaption>
    Conceptual interface mockup (alert screen). SOS icon from Wikimedia Commons.
  </figcaption>
</figure>

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/vr-therapy-hci-report.pdf" target="_blank" rel="noopener"><strong>Human-Computer Interaction Research Project: Virtual Reality in Physical and Mental Therapy (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/hci-lab-1.pdf" target="_blank" rel="noopener"><strong>Human-Computer Interaction Lab 1: Threshold Detection (summary, table, chart and consent form template) (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/hci-lab-2.pdf" target="_blank" rel="noopener"><strong>Human-Computer Interaction Lab 2: Biomedical User Interface Development (PDF)</strong></a>

---

## Rehabilitation Engineering: Patient-Centred Projects

{: .notice--info}
**Course:** Rehabilitation Engineering  
**Duration:** Oct.–Dec. 2024  
**Focus Areas:** Literature Review · Case Study · Universal Design  
**Role:** Collaborative DVT report; individual long-term-care room design.

**Deep vein thrombosis (DVT) report.** A literature review and case-interview report, with a class presentation, covering diagnosis, anticoagulant treatment and rehabilitation. I drafted the interview questions with the rest of the report-writing split evenly.
- **Background:** epidemiology, symptoms, risk factors, complications (pulmonary embolism, post-thrombotic syndrome), diagnosis (duplex ultrasound, venography, MRI) and treatment (anticoagulants, thrombolytics, vena cava filters)
- **Field work:** a five-question interview with an adult previously diagnosed with DVT, covering symptoms, diagnosis, medication, activity advice and long-term follow-up. The interviewee is anonymized
- **Discussion:** preventative and post-treatment rehabilitation recommendations, organized around the five responsibilities of physical therapists in DVT care
- *Limitations:* a single informal course interview, not a research study, so the case illustrates the literature and does not generalize

**Long-term-care room design (individual).** A room designed for an older-adult persona with dementia, vision and hearing loss and a walker. The needs analysis draws on nine sources, and the seven principles of universal design are applied to door, flooring, colour-contrast, railing, shower and bed decisions.

Both projects were paper-based. Nothing was built or clinically tested.

The course's EMG/FES and posturography labs are included on the [Biosignal page]({{ site.baseurl }}/projects/biosignal-acquisition-and-processing/).

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/dvt-report-anonymized.pdf" target="_blank" rel="noopener"><strong>Rehab Engineering Project: Deep Vein Thrombosis Report (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/dvt-presentation-anonymized.pdf" target="_blank" rel="noopener"><strong>Rehab Engineering Project: Deep Vein Thrombosis Presentation (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/long-term-care-room-design.pdf" target="_blank" rel="noopener"><strong>Rehabilitation Engineering Design Assignment (PDF)</strong></a>

---

## Biomaterials

{: .notice--info}
**Course:** Biomaterials  
**Duration:** May–Aug. 2023  
**Focus Areas:** Materials Characterization · Corrosion · Literature Review  
**Role:** Co-authored a PTFE review; corrosion and XRD group lab work.

- **PTFE review:** a collaborative literature review of PTFE's properties and biomedical uses in dialysis grafts, vascular grafts and device coatings, with commercial viability and future research directions
- **Corrosion of metals lab:** galvanic corrosion experiments across metals and electrolytes
- **XRD lab:** identification of crystalline materials from X-ray diffraction films using Bragg's law

The reports discuss sources of error such as reused samples and equipment limits, and some results differed from the literature.

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/ptfe-review.pdf" target="_blank" rel="noopener"><strong>Polytetrafluoroethylene in the Biomedical Sector: A Comprehensive Review of its Properties & Applications (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/corrosion-lab.pdf" target="_blank" rel="noopener"><strong>Biomaterials Lab 2: Corrosion (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/xrd-lab.pdf" target="_blank" rel="noopener"><strong>Biomaterials Lab 1: XRD Film Identification (PDF)</strong></a>

---

## Biomechanics

{: .notice--info}
**Course:** Biomechanics  
**Duration:** May–Aug. 2023  
**Focus Areas:** Mechanical Testing · Fatigue · Gait Analysis · ECG and EMG  
**Role:** Group labs.

Eight laboratory reports:
- **Mechanical testing of bovine bone:** torsion, three-point bending, rotating-bending fatigue and Rockwell hardness
- **Gait analysis (two labs):** gait, heart rate and energy expenditure recorded with a wearable sensor system
- **ECG and EMG recording**

The reports discuss sources of error such as reused samples and equipment limits, and some results differed from the literature.

<figure>
  <img src="{{ site.baseurl }}/assets/images/coursework/fatigue-fractured-bone.jpg"
       alt="Rotating-bending fatigue setup and fractured bone sample">
  <figcaption>
    Rotating-bending fatigue setup and fractured bone sample. Group lab photo.
  </figcaption>
</figure>

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-1-torsion.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 1: Torsion (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-2-bending.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 2: Bending (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-3-fatigue.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 3: Fatigue (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-4-hardness.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 4: Hardness (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-5-gait-analysis-2.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 5: Gait Analysis 2 (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-6-ekg.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 6: EKG (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-7-gait-analysis-1.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 7: Gait Analysis 1 (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/biomechanics-lab-8-emg.pdf" target="_blank" rel="noopener"><strong>Biomechanics Lab 8: EMG (PDF)</strong></a>

---

## Anatomy

{: .notice--info}
**Course:** Anatomy  
**Duration:** Oct.–Nov. 2022  
**Focus Areas:** Scientific Writing · Visual Communication  
**Role:** Bioartificial kidney paper individually; collaborative infographic that had supporting video slides.

- **Bioartificial kidney paper:** an individual short case study
- **Infographic:** a collaborative project. Image credits are listed on the infographic

<figure>
  <img src="{{ site.baseurl }}/assets/images/coursework/infographic-thumbnail.png"
       alt="Anatomy infographic thumbnail">
  <figcaption>
    Infographic completed collaboratively. Image credits are listed on the infographic.
  </figcaption>
</figure>

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/bioartificial-kidney-paper.pdf" target="_blank" rel="noopener"><strong>Anatomy Research Paper: Bioartificial Kidneys (PDF)</strong></a><br>
📄 <a href="{{ site.baseurl }}/assets/pdf/anatomy-infographic.pdf" target="_blank" rel="noopener"><strong>Anatomy Infographic: Hypertrophic Cardiomyopathy (PDF)</strong></a><br>

---

## Physiology

{: .notice--info}
**Course:** Physiology  
**Duration:** Feb.–Mar. 2023  
**Focus Areas:** Scientific Writing · Literature Review  
**Role:** Collaborative paper.

- **Circadian rhythm paper:** a group paper on circadian rhythm

{: .notice--secondary}
📄 <a href="{{ site.baseurl }}/assets/pdf/circadian-rhythm-paper.pdf" target="_blank" rel="noopener"><strong>Physiology Research Paper: Circadian Rhythm (PDF)</strong></a>

---

## Tools & Technologies
**SimVascular · Google Sheets**  
**Mechanical Testing · Gait Analysis · ECG and EMG Recording**  
**X-ray Diffraction · Galvanic Corrosion Testing**  
**Literature Review · Interface Mockups · Scientific Writing**

---

## Limitations
These are course assignments, and most were done in pairs or groups. Several used small samples, single trials or course-provided data. Some reports contain results that are not fully converged or do not match expected behaviour. None of them have been revised since submission, so they show the scope of the work and not validated findings.

---

## Reflection
This coursework gave me practice across the research workflow: running and checking simulations, planning and carrying out mechanical tests, reviewing literature, designing for real users and communicating findings in writing and visually. Working in groups also taught me to define roles clearly in practice and on the final submitted work.

---

← [Back to Portfolio]({{ site.baseurl }}/#projects)
