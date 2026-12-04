# Aakash Tiwari

M.S. Cybersecurity, Rowan University. Applying to PhD programs in Computer Science (AI/ML) for Fall 2027.

I work on trustworthy and secure machine learning: how ML systems can be attacked, how they leak private data, and how to make them hold up against real attackers. I also build machine learning that respects privacy by design, from tools that help people use technology more intentionally to health and road sensing that runs on the phone, and I care about models that say honestly how sure they are. Before graduate school I spent three years at Accenture building backend and cloud systems.

## Research

**Name Games: Adversarial Domain Renaming Against Machine Learning Phishing Detectors** (2026)<br>
Simple renaming edits, like changing .top to .org, let attackers evade a phishing detector for 83.9% of the phishing links it caught. Adversarial training nearly triples recall under attack.<br>
[Paper](https://github.com/aakashtiwarisolutions/name-games/blob/main/paper/Tiwari_Name_Games_2026.pdf) · [Code](https://github.com/aakashtiwarisolutions/name-games) · [DOI](https://doi.org/10.5281/zenodo.24187103)

**Catching the Habit in the Act: A Pre-Registered N-of-1 Trial of Machine-Learning-Timed Nudges Against Mindless Scrolling** (2026, data collection in progress)<br>
A Chrome extension learns what my mindless scrolling looks like from in-the-moment check-ins and shows a gentle nudge, in a randomized 21-day experiment.<br>
[Protocol](https://github.com/aakashtiwarisolutions/scrollNudge/blob/main/Tiwari_ScrollNudge_Protocol_2026.pdf) · [Pre-registration](https://osf.io/hv8cg) · [Code](https://github.com/aakashtiwarisolutions/scrollNudge) · [DOI](https://doi.org/10.5281/zenodo.24187063)

**GrindSense: Private, On-Device Detection of Sleep Bruxism from Smartphone Audio** (2026, data collection in progress)<br>
A compact CNN that listens for night-time teeth grinding on an iPhone and runs fully offline, so no bedroom audio ever leaves the phone. A pilot study tested whether the model knows when it is confused: accuracy fell from 78% to 33% under loud household noise, and a single model could not spot unfamiliar sounds, while disagreement inside a small ensemble could.<br>
[Research Plan](https://github.com/aakashtiwarisolutions/GrindSense/blob/main/GrindSense_Research_Plan.pdf) · [Pilot Study](https://github.com/aakashtiwarisolutions/GrindSense/tree/main/uncertainty_pilot) · [Code](https://github.com/aakashtiwarisolutions/GrindSense) · [DOI](https://doi.org/10.5281/zenodo.24288332)

**Personalized ECG Forecasting: How Fast It Adapts and What It Reveals** (2026, in progress)<br>
A heart model that adapts to a new patient from a few heartbeats. On 43 patients it never saw, five heartbeats were enough to lower forecast error by about 6%, and the patient code it learns is personal enough that it may work like a fingerprint, which I am testing next.<br>
[Research Plan](https://github.com/aakashtiwarisolutions/personalized-ecg-privacy/blob/main/docs/Personalized_ECG_Research_Plan.pdf) · [Code](https://github.com/aakashtiwarisolutions/personalized-ecg-privacy)

## Projects

| Project | What it does |
|---|---|
| [Road Roughness With Honest Ranges](https://github.com/aakashtiwarisolutions/road-roughness-ranges) | Predicts highway roughness from FHWA LTPP data with ranges that say how sure the model is. One range width was right only half the time for roads already in poor condition, and setting it by current condition fixed that. |
| [Phone Road Checker](https://github.com/aakashtiwarisolutions/phone-road-checker) | A low-cost phone tool for small towns that tells bump types apart, scores road roughness, and keeps drivers' homes private with a privacy zone. |
| [QRShield](https://github.com/aakashtiwarisolutions/QRShield) | Real-time malicious QR code detection with a webcam and phone app. Found and removed a shortcut in a popular phishing dataset that made a model look 99.8% accurate. |
| [Memorization and Privacy in ML](https://github.com/aakashtiwarisolutions/ml-memorization-privacy) | Membership inference attacks and defenses: when can someone tell that a person's record was used to train a model? |
| [Dataset Ownership Auditing](https://github.com/aakashtiwarisolutions/dataset-ownership-auditing) · [DOI](https://doi.org/10.5281/zenodo.24288936) | Comparing statistical audits, canaries and watermarks for checking whether a model was trained on a protected dataset. |
| [PingMe](https://github.com/aakashtiwarisolutions/PingMe1590GitRepo) | Full-stack QR-based digital identity platform (Node.js, Flutter, PostgreSQL, AWS). |

## Experience

**Accenture** (Aug 2021 to Sep 2024)

- Application Development Analyst (Sep 2022 to Sep 2024), promoted from Associate
- Application Development Associate (Aug 2021 to Aug 2022)
- Pinnacle Award for Best Teamwork (Jan 2023)

Designed and deployed REST APIs in Python and Node.js serving 10K+ users, built ETL pipelines in Go that improved data processing efficiency by 30%, and integrated an Angular front end with a cloud-hosted back end using Azure DevOps and Git.

## Skills

- **Machine learning:** Python, PyTorch, scikit-learn, XGBoost, pandas, NumPy, SciPy, OpenCV, Jupyter, conformal prediction
- **Deep learning and uncertainty:** CNNs, audio spectrograms, MC dropout, deep ensembles, calibration, Core ML
- **Security ML:** adversarial attacks and training, membership inference, phishing detection
- **Software:** Node.js, Go, Java, Angular, Flutter, Swift, REST APIs, LaTeX
- **Data and cloud:** PostgreSQL, MongoDB, Redis, AWS (S3, Lambda, Step Functions), Azure DevOps, CI/CD

## Certifications

- AWS Certified Machine Learning Engineer, Associate (MLA-C01)
- AWS Certified Solutions Architect, Associate (SAA-C03)
- Microsoft Certified: Azure Fundamentals (AZ-900)
- NPTEL: Introduction to Cyber Security; Deep Learning and IoT

## Contact

tiwari56@rowan.edu · tiwariaakash1001@gmail.com · [LinkedIn](https://www.linkedin.com/in/aakash-tiwari-46b6b916b/)
