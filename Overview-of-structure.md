`MetricInstance` — some metric with upper and lower thresholds and enable flag.

`MetricsProfile` — a set of `MetricInstance`s.

`MetricsExecutionContext` — data that might be useful to calculate some metric. Stores references to `Project` and
`AnalysisScope`.

<p align="center">
  <img src="https://github.com/ml-in-programming/ArchitectureReloaded/wiki/images/platform-interaction-diagram.png">
</p>

After clicking at _Search for refactorings..._ button `AutomaticRefactoringAction` is run by IDEA internal mechanisms. It receives current `Project` and `AnalysisScope` as it's parameters. `Project` is just a current project and `AnalysisScope` stores all the data (set of files) that should be processed. Both these objects are passed to a `RefactoringExecutionContext` which executes various algorithms and shows the results to user.

<p align="center">
  <img src="https://github.com/ml-in-programming/ArchitectureReloaded/wiki/images/inner-structure-diagram.png">
</p>

`RefactoringExecutionContext` — an utility that runs metrics and algorithms calculation. Results of metrics calculation are stored inside `MetricsRun`.

`Entity` is an object extracted from some project (class, method, field). Each of these objects has a vector of features that contains a subset of metrics from `MetricsRun`. Also each `Entity` has a list of relevant properties. `RelevantProperties` is a storage of classes, methods and fields that are somehow related to the original `Entity`. Each of these properties has a certain weight.

`EntitySearcher` — searchers for entities in a given scope. In order to filter unacceptable objects it uses `FinderStrategy`. `FinderStrategy` is also responsible for giving initial weights to properties described in the previous paragraph.

`EntitySearchResult` — returned by an `EntitySearcher` as a result of its work. Stores all found entities.

`Algorithm` — something that suggests refactorings. It receives `EntitySearchResult` as an input.