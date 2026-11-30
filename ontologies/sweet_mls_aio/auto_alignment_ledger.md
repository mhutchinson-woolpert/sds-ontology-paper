# Automated K-Tier Alignment Ledger — sweet-mls-aio-auto (v2.0.0)

- **Horizontal Ontology Output Stem:** `horizontal_core`
- **Vertical Ontology Output Stem:** `merged_ontology`

## 1. Discovered Tier 0 Horizontal Anchors ($A = \mathcal{E}_{\text{root}}(G_0)$)

| Anchor IRI | Label | Super-Sort | Fine-Sort |
| :--- | :--- | :--- | :--- |
| `http://sweetontology.net/human/HumanActivity` | human activity | `OCCURRENT_PROCESSUAL` | `AGENTIVE_ACTIVITY` |
| `http://sweetontology.net/matr/Substance` | substance | `CONTINUANT_INFORMATIONAL` | `MATERIAL_ENTITY` |
| `http://sweetontology.net/phen/Phenomena` | phenomena | `OCCURRENT_PROCESSUAL` | `OCCURRENT_PHENOMENON` |
| `http://sweetontology.net/proc/Process` | process | `OCCURRENT_PROCESSUAL` | `OCCURRENT_PROCESS` |
| `http://sweetontology.net/prop/Property` | property | `CONTINUANT_INFORMATIONAL` | `QUALITY_OR_PROPERTY` |
| `http://sweetontology.net/realm/Realm` | realm | `CONTINUANT_INFORMATIONAL` | `SPATIAL_REALM` |
| `http://sweetontology.net/repr/Representation` | representation | `CONTINUANT_INFORMATIONAL` | `INFORMATION_ARTIFACT` |
| `http://sweetontology.net/state/State` | state | `CONTINUANT_INFORMATIONAL` | `SYSTEM_STATE` |

## 2. Asymmetric Multi-Tier Grafting Decisions

| Tier | Child | Parent | Stage | $S_{\text{comp}}$ | $(S_{\text{xref}}, S_{\text{exact}}, S_{\text{head}}, S_{\text{genus}}, S_{\text{neigh}})$ |
| ---: | :--- | :--- | :--- | ---: | :--- |
| 1 | `Experiment` | `HumanActivity` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.550 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 1 | `InformationEntity` | `Representation` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.555 | `(0.00, 0.00, 0.00, 0.00, 0.07)` |
| 1 | `Process` | `Process` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.883 | `(0.00, 1.00, 1.00, 0.00, 0.08)` |
| 1 | `Quality` | `Property` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.556 | `(0.00, 0.00, 0.00, 0.00, 0.09)` |
| 1 | `Run` | `HumanActivity` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.552 | `(0.00, 0.00, 0.00, 0.00, 0.03)` |
| 1 | `Study` | `HumanActivity` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.552 | `(0.00, 0.00, 0.00, 0.00, 0.04)` |
| 2 | `ActiveLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.705 | `(0.00, 0.60, 0.90, 1.00, 0.14)` |
| 2 | `Bias` | `DataCharacteristic` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.428 | `(0.00, 0.51, 0.85, 0.00, 0.02)` |
| 2 | `Biclustering` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.696 | `(0.00, 0.60, 0.90, 1.00, 0.07)` |
| 2 | `Clustering` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.693 | `(0.00, 0.60, 0.90, 1.00, 0.05)` |
| 2 | `CurriculumLearning` | `Algorithm` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 2 | `Distillation` | `Model` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.483 | `(0.00, 0.57, 0.95, 0.00, 0.06)` |
| 2 | `EnsembleLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.700 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |
| 2 | `KnearestNeighborAlgorithm` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.693 | `(0.00, 0.60, 0.90, 1.00, 0.05)` |
| 2 | `KnearestNeighborClassificationAlgorithm` | `Representation` | `REASONER_REPAIR_DEMOTION` | 0.651 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 2 | `KnowledgeTransfer` | `Model` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.486 | `(0.00, 0.57, 0.95, 0.00, 0.08)` |
| 2 | `Layer` | `Representation` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.556 | `(0.00, 0.00, 0.00, 0.00, 0.11)` |
| 2 | `MachineLearningTask` | `Representation` | `STAGE_B_SUBTREE_SPLIT_ROOT` | 0.556 | `(0.00, 0.00, 0.00, 0.00, 0.10)` |
| 2 | `MathematicalFunction` | `Representation` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.552 | `(0.00, 0.00, 0.00, 0.00, 0.04)` |
| 2 | `MetaLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.698 | `(0.00, 0.60, 0.90, 1.00, 0.08)` |
| 2 | `Model` | `Model` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.656 | `(0.00, 1.00, 1.00, 0.00, 0.09)` |
| 2 | `MultimodalLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.700 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |
| 2 | `NaturalLanguageProcessing` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.701 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |
| 2 | `Network` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.587 | `(0.00, 0.51, 0.85, 0.75, 0.01)` |
| 2 | `Preprocessing` | `Process` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.704 | `(0.00, 0.60, 0.92, 1.00, 0.09)` |
| 2 | `ProbabilisticGraphicalModel` | `Model` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.486 | `(0.00, 0.57, 0.95, 0.00, 0.08)` |
| 2 | `ProportionalHazardsModel` | `Representation` | `REASONER_REPAIR_DEMOTION` | 0.480 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 2 | `RandomForest` | `Representation` | `REASONER_REPAIR_DEMOTION` | 0.586 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 2 | `RegressionAnalysis` | `Representation` | `REASONER_REPAIR_DEMOTION` | 0.487 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 2 | `ReinforcementLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.700 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |
| 2 | `SelfsupervisedLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.702 | `(0.00, 0.60, 0.90, 1.00, 0.12)` |
| 2 | `SupervisedLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.712 | `(0.00, 0.60, 0.90, 1.00, 0.18)` |
| 2 | `SurvivalAnalysis` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.694 | `(0.00, 0.60, 0.90, 1.00, 0.06)` |
| 2 | `TimeSeriesAnalysis` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.700 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |
| 2 | `TimeSeriesForecasting` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.703 | `(0.00, 0.60, 0.90, 1.00, 0.12)` |
| 2 | `TrainingStrategy` | `Representation` | `STAGE_B_SUBTREE_SPLIT_ROOT` | 0.555 | `(0.00, 0.00, 0.00, 0.00, 0.08)` |
| 2 | `TransferLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.703 | `(0.00, 0.60, 0.90, 1.00, 0.12)` |
| 2 | `UnsupervisedLearning` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.703 | `(0.00, 0.60, 0.90, 1.00, 0.12)` |
| 2 | `word2vec` | `Task` | `STAGE_B_SUBTREE_SPLIT_BRANCH` | 0.692 | `(0.00, 0.60, 0.90, 1.00, 0.04)` |

## 3. Canonical Reuse, Sub-Tree Partitions ($\Pi_{\text{split}}$), Genus Clusters ($\Gamma_{\text{cluster}}$) & Synthesized Properties ($B$)

- **Directly Reused Canonical Reference Classes:** 0
- **Sub-Tree Splits:** 2
- **Factored Sibling Genus Clusters:** 0
- **Synthesized Bridge `ObjectProperty` Predicates:** 11
- **Specialist Vertical `ObjectProperty` Sub-Properties:** 0
- **Synthesized Vertical `DatatypeProperty` Predicates:** 0
- **Defined Output Classes (`owl:equivalentClass`):** 0
- **Reasoner Self-Repair Demotions:** 4
- **English `skos:definition` Tier Counts:** `{'D1_NATIVE_ONTOLOGY': 472, 'D3_LEXICAL_CACHE': 32, 'D4_ARISTOTELIAN_SYNTHESIS': 25}`
- **All 6 Downstream Validation Gates Passed:** `True`
