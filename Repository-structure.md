### Proposal 1

sktime/
- base/estimators/series_as_features
  - distance_based.py
  - shapelets.py
  - …
- classification
  - distance_based.py
  - shapelets.py
  - …
- regression
  - distance_based.py
  - shapelets.py
  - …
- forecasting/
- clustering/
- …
 
But where do we put other stuff that the classification and regression setting share: composition methods, model selection?

### Proposal 2: 
sktime/
- series_as_features/  
  - distance_based.py
  - shapelets.py
  - …
- forecasting/
- clustering/
- …

This allows to put everything that the classification and regression setting share in a single folder: `series_as_features` but we give up the much more intuitive `classification` and `regression` submodules 