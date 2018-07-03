<p align="center">
  <img src="https://github.com/ml-in-programming/ArchitectureReloaded/wiki/structure-diagram.png">
</p>

`MetricInstance` — some metric with upper and lower thresholds and enable flag.

`MetricsProfile` — a set of `MetricInstance`s.

`MetricsExecutionContext` — data that might be useful to calculate some metric. Stores references to `Project` and
`AnalysisScope` (i.e. set of files).

`MetricsRun` — stores result of metrics calculations.

`RefactoringExecutionContext` — an utility that runs metrics and algorithms calculation.

`Entity` — domain specific object extracted from some project (class, method, field). Each of these objects has a vector of features.

`EntitySearcher` — an utility that searchers for entities in a given scope.

`EntitySearchResult` — result of `EntitySearcher` work. Stores all found entities.

`Algorithm` — something that suggests refactorings. It receives `EntitySearchResult` as an input.