# Automated K-Tier Alignment Ledger — sweet-mls-aio-coastal-sds (v2.2.0)

- **Horizontal Ontology Output Stem:** `coastal_remote_sensing`
- **Vertical Ontology Output Stem:** `coastal_sds`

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
| 2 | `KnearestNeighborClassificationAlgorithm` | `Representation` | `REASONER_REPAIR_DEMOTION` | 0.650 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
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
| 2 | `RegressionAnalysis` | `Representation` | `REASONER_REPAIR_DEMOTION` | 0.486 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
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
| 3 | `ActiveContourModel` | `Model` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.795 | `(1.00, 0.60, 0.95, 1.00, 0.05)` |
| 3 | `AirborneLidarSensor` | `LIDAR` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.786 | `(1.00, 0.58, 0.96, 0.90, 0.15)` |
| 3 | `AutomatedWaterExtractionIndex` | `Index` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.767 | `(1.00, 0.57, 0.95, 0.80, 0.14)` |
| 3 | `AverageEuclideanDistance` | `Distance` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.642 | `(1.00, 0.57, 0.95, 0.00, 0.10)` |
| 3 | `BackpackMobileMappingSystem` | `Platform` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.706 | `(0.00, 0.60, 0.90, 1.00, 0.14)` |
| 3 | `BeachFaceSlope` | `PhysicalProperty` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.617 | `(0.00, 0.51, 0.85, 0.85, 0.07)` |
| 3 | `BeachState` | `State` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.809 | `(1.00, 0.57, 0.95, 0.00, 0.14)` |
| 3 | `BeachSystemSectorization` | `Process` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.689 | `(0.00, 0.60, 0.90, 1.00, 0.02)` |
| 3 | `BufferOverlayMethod` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `CannyEdgeDetection` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `CloudMasking` | `Process` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.550 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 3 | `CoastalAnalystSystemFromSpaceImageryEngine` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.697 | `(0.00, 0.60, 0.90, 1.00, 0.08)` |
| 3 | `CoastalErosion` | `Erosion` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.692 | `(1.00, 0.65, 1.00, 0.00, 0.29)` |
| 3 | `CoastlineSceneKnowledgeGraph` | `Graph` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.775 | `(1.00, 0.57, 0.95, 0.80, 0.23)` |
| 3 | `CoastsatPythonToolkit` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.611 | `(0.00, 0.53, 0.88, 0.80, 0.00)` |
| 3 | `CoastsegPythonToolkit` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.624 | `(0.00, 0.53, 0.88, 0.80, 0.09)` |
| 3 | `ConstantFalseAlarmRateAlgorithm` | `ThresholdingAlgorithm` | `STAGE_B_GENUS_CLUSTER` | 0.802 | `(1.00, 0.60, 0.95, 1.00, 0.12)` |
| 3 | `ConvolutionalNeuralNetwork` | `DeepConvolutionalNetwork` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.913 | `(1.00, 1.00, 1.00, 0.80, 0.43)` |
| 3 | `DeepsaNet` | `DeepConvolutionalNetwork` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.745 | `(0.00, 0.65, 1.00, 0.80, 0.39)` |
| 3 | `DiceSimilarityCoefficient` | `SpatialMetric` | `STAGE_B_GENUS_CLUSTER` | 0.705 | `(0.00, 0.60, 0.90, 1.00, 0.13)` |
| 3 | `DigitalElevationModel` | `Model` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.636 | `(1.00, 0.57, 0.95, 0.00, 0.04)` |
| 3 | `DigitalShorelineAnalysisSystem` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.611 | `(0.00, 0.53, 0.88, 0.80, 0.00)` |
| 3 | `DigitalTerrainModel` | `Model` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.636 | `(1.00, 0.57, 0.95, 0.00, 0.04)` |
| 3 | `DigitizedShoreline` | `GeospatialDataset` | `STAGE_B_GENUS_CLUSTER` | 0.607 | `(0.00, 0.60, 0.90, 1.00, 0.20)` |
| 3 | `DirectDifferenceWaterIndex` | `SpectralIndex` | `STAGE_B_GENUS_CLUSTER` | 0.809 | `(1.00, 0.60, 0.95, 1.00, 0.19)` |
| 3 | `DistanceRegularizedLevelSetEvolutionAlgorithm` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.804 | `(1.00, 0.60, 0.95, 1.00, 0.14)` |
| 3 | `DroneMapping` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `EarthObservationSatellite` | `EarthPlatform` | `STAGE_B_GENUS_CLUSTER` | 0.650 | `(1.00, 0.57, 0.95, 0.00, 0.18)` |
| 3 | `EarthPlatform` | `Satellite` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `EndPointRate` | `ShorelineMetric` | `STAGE_B_GENUS_CLUSTER` | 0.700 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |
| 3 | `F1Score` | `Metric` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.717 | `(0.00, 0.60, 0.90, 1.00, 0.22)` |
| 3 | `Fes2014GlobalOceanTideModel` | `Model` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.801 | `(1.00, 0.60, 0.95, 1.00, 0.11)` |
| 3 | `GaussianSmoothingFilter` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `GeospatialDataset` | `Dataset` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `GlobalPositioningSystemSensor` | `GlobalPositioningSystem` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.710 | `(1.00, 0.65, 1.00, 0.00, 0.47)` |
| 3 | `HeadlandSedimentBypassing` | `WavePhenomena` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.625 | `(0.00, 0.51, 0.85, 0.85, 0.12)` |
| 3 | `HedUnet` | `NetworkArchitecture` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `HierarchicalClusteringAlgorithm` | `HierarchicalClustering` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.819 | `(1.00, 0.65, 1.00, 0.80, 0.37)` |
| 3 | `HightideSdsShorelineAlgorithm` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.659 | `(1.00, 0.57, 0.95, 0.00, 0.26)` |
| 3 | `HovmollerDiagram` | `Dataset` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.602 | `(0.00, 0.60, 0.90, 1.00, 0.16)` |
| 3 | `HyperspectralSatelliteImage` | `Image` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.772 | `(1.00, 0.57, 0.95, 0.80, 0.20)` |
| 3 | `ImageMethod` | `Algorithm` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `IntersectionOverUnion` | `SpatialMetric` | `STAGE_B_GENUS_CLUSTER` | 0.709 | `(0.00, 0.60, 0.90, 1.00, 0.16)` |
| 3 | `IterativeSelfOrganizingDataAnalysisAlgorithm` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.803 | `(1.00, 0.60, 0.95, 1.00, 0.13)` |
| 3 | `JNetDynamicAlgorithm` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.805 | `(1.00, 0.60, 0.95, 1.00, 0.15)` |
| 3 | `KalmanFilter` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.699 | `(0.00, 0.60, 0.90, 1.00, 0.09)` |
| 3 | `LaenetMultiTaskConvolutionalNetwork` | `Network` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.761 | `(1.00, 0.57, 0.95, 0.80, 0.09)` |
| 3 | `LeeSpeckleFilter` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.699 | `(0.00, 0.60, 0.90, 1.00, 0.09)` |
| 3 | `LevelSetMethod` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `LidarSensor` | `LIDAR` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.799 | `(1.00, 0.58, 0.96, 0.90, 0.28)` |
| 3 | `LinearRegressionRate` | `Measure` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.643 | `(0.00, 0.60, 0.90, 1.00, 0.09)` |
| 3 | `MarchingSquaresAlgorithm` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.804 | `(1.00, 0.60, 0.95, 1.00, 0.14)` |
| 3 | `MathematicalMorphologicalOperation` | `ImageMethod` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `Matlab` | `Environment` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.701 | `(0.00, 0.60, 0.90, 1.00, 0.11)` |
| 3 | `MedianFilter` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.699 | `(0.00, 0.60, 0.90, 1.00, 0.09)` |
| 3 | `ModifiedNormalizedDifferenceWaterIndex` | `SpectralIndex` | `STAGE_B_GENUS_CLUSTER` | 0.806 | `(1.00, 0.60, 0.95, 1.00, 0.16)` |
| 3 | `MultilayerPerceptron` | `Perceptron` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.782 | `(1.00, 0.57, 0.95, 0.80, 0.30)` |
| 3 | `NetShorelineMovement` | `ShorelineMetric` | `STAGE_B_GENUS_CLUSTER` | 0.704 | `(0.00, 0.60, 0.90, 1.00, 0.13)` |
| 3 | `NetworkArchitecture` | `Algorithm` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `NormalizedDifferenceWaterIndex` | `SpectralIndex` | `STAGE_B_GENUS_CLUSTER` | 0.806 | `(1.00, 0.60, 0.95, 1.00, 0.16)` |
| 3 | `OpticalSatelliteImage` | `Image` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.821 | `(1.00, 0.60, 0.95, 1.00, 0.31)` |
| 3 | `OrthomosaicImage` | `Image` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.773 | `(1.00, 0.57, 0.95, 0.80, 0.21)` |
| 3 | `OtsuThresholdingAlgorithm` | `ThresholdingAlgorithm` | `STAGE_B_GENUS_CLUSTER` | 0.805 | `(1.00, 0.60, 0.95, 1.00, 0.15)` |
| 3 | `Pix4dMapper` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.611 | `(0.00, 0.53, 0.88, 0.80, 0.00)` |
| 3 | `PlanetscopeSatellite` | `EarthPlatform` | `STAGE_B_GENUS_CLUSTER` | 0.771 | `(1.00, 0.57, 0.95, 0.80, 0.18)` |
| 3 | `ProbabilityDensityFunctionThresholding` | `ImageMethod` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `PytmdPythonLibrary` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.625 | `(0.00, 0.53, 0.88, 0.80, 0.10)` |
| 3 | `RealTimeKinematicDifferentialGpsSensor` | `GPS` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.794 | `(1.00, 0.58, 0.96, 0.90, 0.23)` |
| 3 | `RealTimeKinematicGlobalNavigationSatelliteSystem` | `Sensor` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.494 | `(0.00, 0.60, 0.90, 1.00, 0.14)` |
| 3 | `RootMeanSquareError` | `Error` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.657 | `(1.00, 0.57, 0.95, 0.00, 0.25)` |
| 3 | `SatelliteDerivedShoreline` | `GeospatialDataset` | `STAGE_B_GENUS_CLUSTER` | 0.600 | `(0.00, 0.60, 0.90, 1.00, 0.14)` |
| 3 | `SatelliteDerivedWaterline` | `GeospatialDataset` | `STAGE_B_GENUS_CLUSTER` | 0.601 | `(0.00, 0.60, 0.90, 1.00, 0.15)` |
| 3 | `SatelliteMultispectralSensor` | `Sensor` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.820 | `(1.00, 0.60, 0.95, 1.00, 0.30)` |
| 3 | `SauvolaLocalThresholdingAlgorithm` | `ThresholdingAlgorithm` | `STAGE_B_GENUS_CLUSTER` | 0.807 | `(1.00, 0.60, 0.95, 1.00, 0.17)` |
| 3 | `SegmentationZooModel` | `Model` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.794 | `(1.00, 0.60, 0.95, 1.00, 0.04)` |
| 3 | `SemanticSegmentation` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `Sentinel2Satellite` | `EarthPlatform` | `STAGE_B_GENUS_CLUSTER` | 0.647 | `(1.00, 0.57, 0.95, 0.00, 0.15)` |
| 3 | `Sentinel2WaterEdgesDataset` | `Dataset` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.626 | `(0.00, 0.60, 0.95, 1.00, 0.25)` |
| 3 | `ShoreNormalTransect` | `Realm` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.550 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 3 | `ShorelineCoastalEnvelope` | `SpatialMetric` | `STAGE_B_GENUS_CLUSTER` | 0.710 | `(0.00, 0.60, 0.90, 1.00, 0.17)` |
| 3 | `ShorelineDetection` | `Process` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.688 | `(0.00, 0.60, 0.90, 1.00, 0.02)` |
| 3 | `ShorelineDigitization` | `Process` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.689 | `(0.00, 0.60, 0.90, 1.00, 0.02)` |
| 3 | `ShorelineMappingBenchmarkFramework` | `Process` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.552 | `(0.00, 0.00, 0.00, 0.00, 0.03)` |
| 3 | `ShorelineMetric` | `Metric` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `ShorelineOutputArtifact` | `GeospatialDataset` | `STAGE_B_GENUS_CLUSTER` | 0.602 | `(0.00, 0.60, 0.90, 1.00, 0.16)` |
| 3 | `ShorelinePositionTimeSeries` | `GeospatialDataset` | `STAGE_B_GENUS_CLUSTER` | 0.601 | `(0.00, 0.60, 0.90, 1.00, 0.15)` |
| 3 | `ShorelinemonitorCloudWorkflow` | `Implementation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.708 | `(0.00, 0.60, 0.90, 1.00, 0.16)` |
| 3 | `ShorexShorelineExtractionSoftware` | `Software` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.762 | `(1.00, 0.57, 0.95, 0.80, 0.10)` |
| 3 | `SpatialMetric` | `Metric` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `SpeckleNoise` | `Property` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.550 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 3 | `SpectralIndex` | `Index` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `Spot6MultispectralImage` | `Image` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.776 | `(1.00, 0.57, 0.95, 0.80, 0.24)` |
| 3 | `SubPixelImageCoregistration` | `ImageMethod` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `SyntheticApertureRadar` | `Radar` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.654 | `(1.00, 0.57, 0.95, 0.00, 0.22)` |
| 3 | `SyntheticApertureRadarImage` | `Image` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.653 | `(1.00, 0.57, 0.95, 0.00, 0.21)` |
| 3 | `SyntheticApertureRadarSensor` | `Radar` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.652 | `(1.00, 0.57, 0.95, 0.00, 0.20)` |
| 3 | `ThresholdingAlgorithm` | `Algorithm` | `STAGE_B_GENUS_CLUSTER` | 0.850 | `(0.00, 0.00, 0.85, 1.00, 0.00)` |
| 3 | `TidalAliasing` | `Property` | `STAGE_C_HORIZONTAL_FALLBACK` | 0.550 | `(0.00, 0.00, 0.00, 0.00, 0.00)` |
| 3 | `TidalCorrection` | `Correction` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.651 | `(1.00, 0.57, 0.95, 0.00, 0.19)` |
| 3 | `TimeSeriesValidation` | `Validation` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.649 | `(1.00, 0.57, 0.95, 0.00, 0.17)` |
| 3 | `TransectIntersection` | `Process` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.689 | `(0.00, 0.60, 0.90, 1.00, 0.03)` |
| 3 | `UNet` | `NetworkArchitecture` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `UNet3` | `NetworkArchitecture` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `UnmannedAerialVehicle` | `Vehicle` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.649 | `(1.00, 0.57, 0.95, 0.00, 0.16)` |
| 3 | `UnmannedAerialVehiclePlatform` | `Platform` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.811 | `(1.00, 0.60, 0.95, 1.00, 0.21)` |
| 3 | `WNetSegmentationArchitecture` | `NetworkArchitecture` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `WaterlineDetectionAlgorithm` | `Algorithm` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.808 | `(1.00, 0.60, 0.95, 1.00, 0.18)` |
| 3 | `Waternet` | `NetworkArchitecture` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `WatershedSegmentation` | `ImageMethod` | `STAGE_B_GENUS_CLUSTER` | 0.586 | `(0.00, 0.51, 0.85, 0.75, 0.00)` |
| 3 | `WaveRunup` | `WavePhenomena` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.638 | `(0.00, 0.51, 0.85, 0.85, 0.21)` |
| 3 | `WaveSetup` | `WavePhenomena` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.637 | `(0.00, 0.51, 0.85, 0.85, 0.21)` |
| 3 | `WaveSetupCorrection` | `Correction` | `STAGE_A_VERTICAL_SPECIALIZATION` | 0.779 | `(1.00, 0.57, 0.95, 0.80, 0.27)` |
| 3 | `WeightedLinearRegressionRate` | `ShorelineMetric` | `STAGE_B_GENUS_CLUSTER` | 0.700 | `(0.00, 0.60, 0.90, 1.00, 0.10)` |

## 3. Canonical Reuse, Sub-Tree Partitions ($\Pi_{\text{split}}$), Genus Clusters ($\Gamma_{\text{cluster}}$) & Synthesized Properties ($B$)

- **Directly Reused Canonical Reference Classes:** 3
- **Sub-Tree Splits:** 2
- **Factored Sibling Genus Clusters:** 8
- **Synthesized Bridge `ObjectProperty` Predicates:** 33
- **Specialist Vertical `ObjectProperty` Sub-Properties:** 48
- **Synthesized Vertical `DatatypeProperty` Predicates:** 8
- **Defined Output Classes (`owl:equivalentClass`):** 2
- **Reasoner Self-Repair Demotions:** 4
- **English `skos:definition` Tier Counts:** `{'D1_NATIVE_ONTOLOGY': 499, 'D2_SEMANTIC_DICTIONARY': 106, 'D3_LEXICAL_CACHE': 77, 'D4_ARISTOTELIAN_SYNTHESIS': 178}`
- **All 6 Downstream Validation Gates Passed:** `True`

### Directly Reused Canonical Reference Classes

| Dictionary Entry | Canonical Term | Reused Reference IRI | Reference Label |
| :--- | :--- | :--- | :--- |
| `ent_shoreline_physical_entity` | `shoreline (physical entity)` | `http://sweetontology.net/realmLandCoastal/Shoreline` | `shoreline` |
| `ent_random_forest` | `random forest` | `https://w3id.org/aio/RandomForest` | `Random Forest` |
| `ent_support_vector_machine` | `support vector machine` | `https://w3id.org/aio/SupportVectorMachine` | `Support Vector Machine` |

### Factored Intermediate Genus Classes ($\Gamma_{\text{cluster}}$)

| Synthesized Class | Parent | Genus Phrase | Grouped Siblings |
| :--- | :--- | :--- | :--- |
| `EarthPlatform` | `Satellite` | `earth platform` | `EarthObservationSatellite`, `PlanetscopeSatellite`, `Sentinel2Satellite` |
| `GeospatialDataset` | `Dataset` | `geospatial dataset` | `DigitizedShoreline`, `SatelliteDerivedShoreline`, `SatelliteDerivedWaterline`, `ShorelineOutputArtifact`, `ShorelinePositionTimeSeries` |
| `ImageMethod` | `Algorithm` | `image method` | `MathematicalMorphologicalOperation`, `ProbabilityDensityFunctionThresholding`, `SubPixelImageCoregistration`, `WatershedSegmentation` |
| `NetworkArchitecture` | `Algorithm` | `network architecture` | `HedUnet`, `UNet`, `UNet3`, `WNetSegmentationArchitecture`, `Waternet` |
| `ShorelineMetric` | `Metric` | `shoreline metric` | `EndPointRate`, `NetShorelineMovement`, `WeightedLinearRegressionRate` |
| `SpatialMetric` | `Metric` | `spatial metric` | `DiceSimilarityCoefficient`, `IntersectionOverUnion`, `ShorelineCoastalEnvelope` |
| `SpectralIndex` | `Index` | `spectral index` | `DirectDifferenceWaterIndex`, `ModifiedNormalizedDifferenceWaterIndex`, `NormalizedDifferenceWaterIndex` |
| `ThresholdingAlgorithm` | `Algorithm` | `thresholding algorithm` | `ConstantFalseAlarmRateAlgorithm`, `OtsuThresholdingAlgorithm`, `SauvolaLocalThresholdingAlgorithm` |
