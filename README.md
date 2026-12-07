# Identifying neutrons and photons from detector measurements

Can the energy and hit count recorded by a detector tell us which particle produced a signal? In this analysis, a k-nearest neighbors (kNN) classifier correctly identified **95.06% of test events** using those two measurements. Energy alone reached **93.76%**. Adding hit count helped recover photons that another feature pair missed, at the cost of accepting more neutrons as photons. Additionally, we compare the performancee of an **unsupervised clustering algorithm** (**k-means**) with a **supervised (regression) classification algorithm** (**kNN**) in order to study how correctly we can divide the measurement space (using k-means) after identifying and labeling our events (using kNN).

A photon is a particle of light. A neutron is an electrically neutral particle found in atomic nuclei. Neither leaves a direct track in a conventional tracking detector, but their interactions with detector material can produce different patterns of deposited energy. Identifying the particle from those patterns helps physicists reconstruct what happened in a scattering event. [How particle detectors work](https://home.cern/science/experiments/how-detector-works/)

![Detector hit count versus energy for neutrons and photons on the original test split. Neutrons concentrate at low energy, while the photon distribution extends to higher energies.](figures/detector-signals.png)

## Data and approach

The two source CSVs contain **86,872 events** (43,512 neutrons and 43,360 photons), with 11 detector measurements and no missing measurement values. The notebook retained every second row to reduce computation. Scatter plots and correlations guided feature selection. For example, the energy measurements `E` and `E1` were strongly correlated (*r* = 0.95), which motivated testing whether a different measurement could add information to `E1`.

![Detector events unfold from energy alone to energy and hit count. Test accuracy rises from 93.76% to 95.06%.](figures/02-watch-knn-make-a-call.gif)

*The animation shows how a particular event, the purple diamond, is classified as either photon or neutron based on the nearest 29 neighbours. There are 15 photon and 14 neutrons, hence the model identifies it to be a photon.*

The notebook varies the number of neighbors, plots decision boundaries and compared kNN, which learns from labeled events, with k-means, which groups events by similarity. Hence the comparison between supervised and unsupervised machine learning techniques. [Open the original notebook and saved plots](./Machine-Learning-Phyiscs.ipynb)

## Which measurements helped?

All kNN results below use 29 neighbors. Standardization puts each measurement on a common scale using the training-set mean and standard deviation.

| Detector inputs | Test accuracy, original units | Test accuracy, standardized |
| --- | ---: | ---: |
| Energy (`E1`) alone | 93.76% | — |
| Hit count (`NrHits`) alone | 70.71% | — |
| Energy + hit count | **95.06%** | **95.12%** |
| Energy + `Ph` | 91.97% | 93.82% |
| `Ph` + `Th` | 50.35% | — |

**Hit count added information beyond energy.** Combining the two gained 1.30 percentage points over energy alone in the original units. Test accuracy for this pair stayed near 95% across much of the notebook’s neighbor-count sweep. By comparison, `Ph` and `Th` together performed close to the 50.16% accuracy of always predicting the more common test class.

![Test accuracy across neighbor counts. At 29 neighbors, energy and hit count reach 95.06%, compared with 91.97% for energy and Ph.](figures/accuracy-by-neighbor-count.png)

**Scale affected the choice of features.** kNN finds neighbors by distance, so the units of each input influence which events count as similar. Standardizing energy and `Ph` raised accuracy by 1.84 percentage points, bringing the pair close to energy alone. Energy and hit count changed by just 0.06 points.

## Which mistakes did kNN make?

The test set contained 10,824 photons and 10,894 neutrons. The table compares the two original feature pairs before standardization.

| Test-set outcome | Energy + hit count | Energy + `Ph` |
| --- | ---: | ---: |
| Photons correctly identified | 10,168 | 9,286 |
| Photons missed (classified as neutrons) | 656 | 1,538 |
| Neutrons incorrectly selected as photons | 417 | 205 |
| Neutrons correctly identified | 10,477 | 10,689 |
| Photon recall (share of all photons recovered) | **93.94%** | 85.79% |
| Photon precision (share of selected events that were photons) | 96.06% | **97.84%** |

![Energy and hit count miss 656 photons and misclassify 417 neutrons as photons. Energy and Ph miss 1,538 photons and misclassify 205 neutrons as photons.](figures/classification-errors.png)

**Energy and hit count recovered 882 more photons while admitting 212 more neutrons into the photon sample.** This is the practical choice behind the accuracy numbers. Energy and hit count gave the more complete photon sample. Energy and `Ph` gave the purer sample.

## Clustering and interpretation

We used k-means to ask whether the detector measurements would naturally group photons and neutrons without using their known identities. We asked for two clusters because the dataset contains two particle types. For each pair of measurements, we standardized both features to put them on comparable scales. K-means then alternated between assigning each event to the nearest cluster center and moving each center to the average position of its assigned events.

![K-means alternates between assigning detector events to the nearest cluster center and moving each center to the mean of its assigned events.](figures/k-means-assign-and-update.gif)

*Animated iterations of how k-means groups detector events. The events first take the color of their nearest center, this then proceeds to move to the average position of their assigned events. The plot only shows a subset of the total detector events while all of them are used for the full clustering.*


Once the clusters were formed, the notebook treated one cluster as neutrons and the other as photons. It then compared those assignments with the known labels. **Cluster agreement** is the share of events whose cluster assignment matched their particle type.

| Detector inputs | k-means cluster agreement | kNN test accuracy with standardized inputs |
| --- | ---: | ---: |
| Energy + `Ph` | **81.79%** | 93.82% |
| Energy + hit count | 78.57% | **95.12%** |

**The two methods preferred different measurements.** With hit count, k-means placed more true photons in the photon cluster (14,857 versus 13,782), but it also placed many more neutrons there (2,484 versus 13). That trade-off lowered overall cluster agreement. For kNN, hit count gave the highest test accuracy. K-means divides the measurement space according to which of two centers is closer. kNN uses the labels of nearby training events, so the decision can vary across the measurement space.

The two percentages answer different questions. K-means agreement describes how closely the groups matched the known particle types on the events used to form them. kNN test accuracy measures how often a model trained on labelled examples got the particle type right on held-out events. In this study, k-means helped show how the measurements grouped on their own, while kNN showed how those same measurements could be used to identify particles when labelled examples were available.

![K-means and kNN boundaries on identical axes, highlighting one photon the methods assign differently.](figures/k-means-vs-knn-boundaries.gif)

*A particular event (the purple diamond) is revealed to take two different labels depending on which algorithm is used (k-means vs kNN). We also see the respective decision boundaries resulting from the two methods.*

The notebook used one fixed split (21,717 training events and 21,718 test events, with one sampled row skipped by the split code). The same split informed feature and neighbor selection, so the reported differences describe this dataset and split. The notebook also explored a physics figure of merit. Its signal count includes misidentified neutrons, so the error analysis above uses the directly verified particle counts.

## Disclaimer

Project was done during my time at the University of Groningen in 2021 without the use of generative AI.

