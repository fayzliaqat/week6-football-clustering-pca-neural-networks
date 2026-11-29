# Football Player Profiling with K-Means PCA and Neural Networks

A reproducible study of physical and technical profiles in FIFA 22's Argentinian outfield players.
K-means finds unlabeled groups, PCA exposes the main directions of variation, and small neural networks predict recorded playing roles.
The experiments separate full-cohort exploration from training-only model selection and held-out evaluation.

**Chosen K: 3** · **Selected model by training CV: Gradient Boosting** · **Highest observed test accuracy: MLP (8,), 89.02%**

[Executed notebook](week6_football_profiles.ipynb) · [Three-page report](report/Week_6_Football_Profiles_Report.pdf) · [Dataset provenance](data/README.md)

![The same PCA coordinates colored by unsupervised clusters and recorded playing roles](outputs/pca_views.png)

## Questions

1. Do player attributes form useful profiles without position labels?
2. How much do distance-based groups change when input scales change?
3. What does a two-dimensional PCA view preserve and leave out?
4. How do small neural networks compare with the Gradient Boosting configuration selected in Week 4?

## Dataset and target

The source is [FIFA 22 complete player dataset](https://www.kaggle.com/datasets/stefanoleone992/fifa-22-complete-player-dataset), published by Stefano Leone from SoFIFA Career Mode data. The included extract retains **960 Argentina players and 14 relevant source columns** from a single edition. Removing 96 first-listed goalkeepers leaves **864 distinct outfield players**, including Lionel Messi.

| Item | Definition |
| --- | --- |
| Numeric inputs | Age, height, weight, pace, shooting, passing, dribbling, defending, physicality |
| Categorical input | Preferred foot, encoded as two indicator columns |
| Encoded input size | 11 numeric columns |
| Target | Defender, Midfielder or Forward, grouped from the first listed position |
| Role counts | 285 defenders, 372 midfielders, 207 forwards |
| Missing outfield input values | Zero; median/mode imputers remain in the pipelines |
| Repeated players | Zero in the included snapshot |
| License label | CC0: Public Domain |

Names, player IDs, position strings, overall ratings and position-specific ratings are excluded from the inputs. The target describes the first position listed in the source; it is not a claim that a multi-position player has one definitive role. The data are historical game ratings, not live performance statistics.

## K-means results

Every run uses `n_init=10` and `random_state=42`. K ranges from 1 to 10. Silhouette is undefined for K = 1 and is recorded as missing rather than zero.

**K = 3** has the highest silhouette (**0.2505**) among the tested settings. The inertia curve becomes less steep after the first few clusters. The silhouette is modest, so these profiles overlap rather than forming three perfectly separate types.

![Elbow and silhouette curves for K from 1 to 10](outputs/kmeans_curves.png)

### Profiles named before checking the target

The following averages use original units. Height is in centimetres; the skill columns are game ratings.

| Cluster | Name | Players | Height | Shooting | Defending | Left-footed |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 0 | Tall physical players | 194 | 184.6 | 41.4 | 64.3 | 14.43% |
| 1 | Left-footed technicians | 190 | 176.9 | 57.3 | 53.0 | 100% |
| 2 | Right-footed technicians | 480 | 176.0 | 61.7 | 47.9 | 0% |

Only after fixing K and these feature-based names does the notebook compare clusters with the target. Cluster 0 is **77.32% defenders**. Cluster 2 is **56.88% midfielders** and **31.88% forwards**. Cluster 1 mixes all three roles.

The groups are related to position, but they do not recover the three labels one-for-one. Preferred foot strongly separates the two technical groups. Both standardized foot indicators enter the distance, so this categorical contrast receives two columns of weight; a different representation could change the grouping.

## Scaling experiment

The controlled experiment uses **age, height and defending**, with the same K and seed for raw and standardized inputs. The adjusted Rand index between the clusterings is **0.4433**, which indicates substantial membership changes after accounting for arbitrary cluster-number permutations.

Defending has a standard deviation of 16.07, compared with 6.49 for height and 5.11 for age. Raw distances are more influenced by defending. After scaling, age contributes enough to distinguish an older group averaging 31.6 years from a younger group averaging 22.7 years. Both raw and scaled cluster-mean tables are saved in original units.

## PCA findings

- **PC1 retains 34.33%** of variance and contrasts higher dribbling/pace with height and weight.
- **PC2 retains 19.15%** and combines age, physicality and passing, among other inputs.
- **Two components retain 53.48%** of variance, so the 2D plots omit almost half the spread.
- **Seven components retain 96.49%**, exceeding the 95% threshold.

![Individual and cumulative explained variance](outputs/pca_variance.png)

PCA coefficients describe fitted directions, not causal feature importance. Their signs can flip without changing the geometry. The two one-hot preferred-foot columns are redundant, leaving a zero-variance final component. Retaining 95% of variance does not guarantee retaining 95% of the information useful for role prediction.

## Neural networks and the Week 4 comparison

Supervised work starts again from the ten raw inputs. The stratified 80/20 split uses `random_state=42`: **691 training players and 173 test players**. Each classifier has fresh preprocessing. The full-cohort scaler, cluster labels and PCA are never reused as classifier inputs.

Three scaled MLP architectures are compared with the fixed Week 4 Gradient Boosting configuration. Five-fold training CV chooses the preferred model before the test comparison. K-means and PCA do not guide this choice.

| Model | Training accuracy | Training CV mean | Test accuracy |
| --- | ---: | ---: | ---: |
| Week 4 Gradient Boosting | 99.57% | **85.25%** | 84.39% |
| MLP (16, 8) | 99.57% | 83.94% | 84.97% |
| MLP (8,) | 88.57% | 84.09% | **89.02%** |
| MLP (32, 16) | 99.86% | 83.36% | 81.50% |

![Training, training-CV and test accuracy for the same four models](outputs/model_comparison.png)

**The selected model remains Gradient Boosting**, with learning rate 0.05 and 200 stages, because its training CV mean is highest. **MLP (8,) leads the observed test table**, but selecting it from that result would retrospectively use the test set for model selection. It is a useful candidate for a fresh validation study.

The largest network nearly fits every training player but has the lowest test accuracy. A bigger architecture did not produce better generalization here. Differences come from one cohort, one split and one model seed.

### Same network, with and without scaling

| MLP (16, 8) | Training accuracy | Test accuracy | Iterations used |
| --- | ---: | ---: | ---: |
| Scaled inputs | 99.57% | 84.97% | 2,125 |
| Unscaled inputs | 84.08% | 85.55% | 388 |

Scaling changes training substantially but does **not** improve held-out accuracy in this experiment. The test difference is just **one player**. This result does not establish that unscaled inputs are generally preferable.

The required initial cap of 1,000 iterations produced seven convergence warnings across the training checks. At 2,000 there were two; at 4,000 there were none. The notebook raises the common cap using training fits only, and all final networks share `random_state=42` and `max_iter=4000`. The full warning-count log is included. A larger cap allows convergence; it is not evidence of better generalization.

## Run the notebook

Use **Python 3.11 or newer**. Clone or download the repository, open its root folder, and run:

```powershell
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m notebook week6_football_profiles.ipynb
```

On macOS or Linux, use `venv/bin/python` instead of `.\venv\Scripts\python.exe`.

In Jupyter, choose **Kernel > Restart Kernel and Run All Cells**. Keep the notebook in the project root so the local dataset can be found. Training uses a CPU and includes convergence retries, so the supervised section takes longer than the clustering plots. The notebook displays and saves the same result tables and figures.

No API key, account connection, GPU, model download or manual target-name replacement is required. Internet is needed only to install packages. The executed notebook can also be read directly on GitHub.

## Repository contents

| Path | Contents |
| --- | --- |
| `week6_football_profiles.ipynb` | Eight ordered assignment sections with executed cells and reflection |
| `data/argentina_players_22.csv` | Fixed FIFA 22 extract used in Week 4 and this study |
| `data/README.md` | Source, license, extraction and target definitions |
| `outputs/` | K scores, cluster profiles, scaling tables, PCA coefficients, model scores and plots |
| `report/Week_6_Football_Profiles_Report.pdf` | Three-page assignment report with a clickable repository link |
| `requirements.txt` | Packages and tested numerical-library versions |

## Scope and next steps

This is a completed Week 6 analysis, with a notebook and report. The separate Streamlit final project is a later deliverable. No live app or production deployment is claimed here.

Future evaluation should use fresh players or editions and additional seeds. The cluster geometry depends on feature representation, role labels compress multi-position players, and the Argentina-only sample limits generalization. No claim is made about player quality, live match outcomes or real-world scouting suitability.
