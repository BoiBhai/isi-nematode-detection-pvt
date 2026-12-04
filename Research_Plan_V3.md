# 1. Scientific motivation

Taxonomists identify species using morphological characters selected and refined through many years of observation. In contrast, modern deep-learning models can classify microscopic images without being told which morphological characters are important. This difference raises a basic scientific question: does a high classification accuracy mean that a model has learned reliable biological differences between species?

Our earlier study (Das et al., 2026, Scientific Reports) used perineal pattern images to identify three root-knot nematode
species---*Meloidogyne graminicola, M. incognita and M. javanica*. Two convolutional approaches achieved approximately 95% accuracy using 348 original images. Integrated Gradients highlighted regions broadly consistent with known diagnostic morphology. However, such visual explanations do not establish exactly which measurable characters
determined the predictions, or whether the models also depended on preparation- or imaging-related differences.

We are now expanding the dataset to additional *Meloidogyne* species,
with a working target of more than 1,000 images per species. Rather than
treating this only as an opportunity to improve classification, we
propose to use the dataset to examine the relationship between expert
taxonomic knowledge and features learned automatically by
machine-learning models.

# 2. Central research question and hypotheses

Central question: When identifying species from images, what are the
benefits and limitations of restricting a model to established taxonomic
characters, compared with allowing it to learn features freely?

- H1 --- Established taxonomic characters contain substantial
  information for species discrimination, but may not capture all the
  useful information present in images.

- H2 --- Models built around explicit morphological characters may be
  easier to interpret, but their accuracy and robustness relative to
  unrestricted models remain open empirical questions.

- H3 --- Some automatically learned features may be stable, measurable
  and biologically meaningful; others may represent sampling or imaging
  artefacts.

The study should be designed to distinguish these alternatives, not to
assume in advance that either expert-defined or automatically learned
features are superior.

# 3. Two complementary publication objectives

## Paper A: Critical review and conceptual framework

The proposed review would examine how taxonomic knowledge enters
image-based species identification. The literature should be organised
by the role of morphology: (i) manually measured characters; (ii)
automatically measured, predefined characters; (iii) unrestricted image
learning with explanations generated after training; (iv) models that
explicitly constrain predictions to named characters; and (v) models
that propose additional characters for biological validation.

The review should assess not only accuracy but also independent specimen
validation, population or laboratory transfer, measurement uncertainty,
agreement with experts, feature stability and tests of whether
explanations reflect the model's actual decision process. It should
cover more than nematodes, including other groups with established
morphological diagnostic characters. The intended contribution is a
critical framework and a map of unresolved methodological questions, not
another catalogue of classifiers.

## Paper B: Comparative experimental and methodological study

The second paper would test whether biologically defined features are
sufficient for accurate classification, how they compare with
unrestricted features under population-level distribution shifts, and
whether models can reveal additional morphology that can be validated
independently. An extension of an existing method alone is not the
target; the aim is to develop or rigorously test a general method for
interpretable species identification.

# 4. Proposed modelling framework

The modelling framework separates three tasks that are often treated as
one: (i) measuring morphological characters, (ii) predicting the
species, and (iii) explaining why a prediction was made. Our main
experiment compares models that receive only expert-defined characters
with models that may learn additional information from the image. All
approaches must be tested on the same independent specimens and
populations.

## 4.1. What information will be available?

For each specimen, X is the microscopic image, C is a set of
expert-scored morphological characters, and Y is the independently
confirmed species identity. G identifies the sampled nematode
population; a separate record will identify the slide-preparation and
imaging batches. The confirmed label Y must not be inferred from the
very image characters being evaluated.

The character set C may combine measurements (for example,
inter-phasmidial distance or dorsal arch height) with categorical scores
(such as the presence and continuity of lateral lines). These candidates
must first be reviewed by taxonomists. A measurable property is not
automatically an accepted diagnostic character. Characters that cannot
be scored reliably from an image should be recorded as uncertain or
missing, not guessed.

We distinguish expert-scored C from automatically predicted Ĉ. We use
Z(X) for other image features learned by a model. This notation helps
separate the role of biological knowledge from the role of automatic
feature extraction.

## 4.2. Five approaches to be compared

The models below should share a common test set and a consistent
evaluation protocol. The biological question determines the model
comparison; the choice of neural-network architecture is secondary.

  -----------------------------------------------------------------------------------
  Approach            Information used to   What we learn
                      classify              
  ------------------- --------------------- -----------------------------------------
  A. Expert-feature   Taxonomist-measured   How well do accepted, measurable
  model               characters C          characters distinguish species?

  B. Image-only model Complete image X;     How much predictive information can be
                      automatically learned obtained without restricting features?
                      features              

  C. Strict concept   Image X → predicted   Can recognised characters be extracted
  model               characters Ĉ →        automatically and used transparently?
                      species; final step   
                      uses Ĉ only           

  D. Hybrid model     Predicted characters  Do extra image features improve
                      Ĉ plus additional     prediction beyond the known characters?
                      learned image         
                      features Z(X)         

  E.                  Learned image         Can the model suggest reproducible,
  Feature-discovery   patterns, followed by measurable candidate characters?
  model               independent           
                      inspection            
  -----------------------------------------------------------------------------------

The five approaches represent different scientific questions, not merely
five competing algorithms.

A model is genuinely restricted to known characters only when the final
species classifier receives those characters and no other image-derived
information. Cropping an image around the dorsal arch, for example, is
not a strict restriction: the cropped region still contains many unnamed
visual features. Likewise, a so-called concept model must be checked for
hidden paths or concept representations that retain other image
information.

## 4.3. How to interpret the main comparisons

- A versus B --- Sufficiency of known characters: If the expert-feature
  model performs almost as well as the image-only model on independent
  populations, the selected characters may capture most of the useful
  predictive information under the tested conditions. If B is
  substantially better, it is evidence of additional predictive
  information, but not yet evidence that the extra information is
  biological.

- A versus C --- Cost of automatic character measurement: Model A
  receives expert-scored characters, whereas C must estimate the same
  characters from images. A large drop from A to C suggests that
  automatically recognising those characters is difficult, even if the
  characters themselves are informative. It need not indicate a failure
  of the taxonomic character set.

- C versus D --- Value of information beyond named characters: Both
  models use automatically estimated characters, but D may also use
  other image features. Improved performance in D, especially on
  held-out populations, suggests a useful contribution from the
  additional features. The gain must be checked for reliance on imaging
  conditions or population-specific cues.

- B versus C or D --- Reliability of constrained learning: Compare
  error, uncertainty and population transfer, not only average accuracy.
  A more interpretable model may reasonably sacrifice some accuracy, but
  any improvement in reliability or stability must be demonstrated
  rather than assumed.

These are tests of predictive sufficiency, not proofs of mathematical
sufficiency. Even if no performance difference is detected, the image
may contain information that the models or present sample size cannot
recover.

## 4.4. Testing whether explanations are biologically meaningful

Explanation maps (such as Integrated Gradients) show which pixels are
associated with a model output. They do not by themselves prove that the
model uses a particular taxonomic character. We therefore propose three
complementary checks.

- **Character measurement**: Compare automatically predicted characters
  with independent expert scores using appropriate agreement or
  measurement-error statistics. Where possible, examine agreement
  separately by species and population.

- **Character intervention**: In the strict concept model, correct or
  alter one predicted character while holding the other character values
  fixed, then examine how the species prediction responds. This tests
  dependence on the named inputs, although biologically impossible
  combinations must be avoided.

- **Image artefact checks**: Repeat evaluation with controlled changes
  to background, contrast, illumination and preparation conditions,
  provided these changes do not destroy diagnostic structures. A feature
  that disappears across laboratories or batches is a poor diagnostic
  candidate.

## 4.5. Evaluation design and statistical comparisons

The main test should withhold entire biological populations from model
development. Random image splits may also be reported as a secondary
comparison, to show how much an easier evaluation could overestimate
performance. Repeated images of one specimen must always stay in the
same group. If feasible, reserve data from another laboratory or imaging
system for a stronger external test.

All feature selection, scaling, image processing that learns from data,
model tuning and choice of thresholds should use training groups only. A
final held-out test set should be used once the analysis decisions are
fixed. Compare models on the same test specimens; report macro F1-score,
balanced accuracy, species-specific sensitivity, predictive uncertainty
and calibration. Use population-aware resampling or hierarchical methods
to obtain uncertainty intervals, recognising that a small number of
independent populations limits precision.

The associate could formalise a paired comparison of models using
differences in held-out prediction error or log loss, accounting for the
clustering of specimens within populations. An additional problem is to
measure how much the ranking and usefulness of individual features vary
across populations. These analyses are more informative than comparing
two overall accuracy percentages.

## 4.6. When does feature discovery become a biological contribution?

For Model E, learned patterns should first be inspected across repeated
training runs and withheld populations. Only stable patterns should be
considered for biological follow-up. A taxonomist would then define an
observable characteristic without seeing the model's species prediction,
assess whether it can be measured consistently, and test it on new
molecularly confirmed specimens. The final question is whether this
characteristic adds reliable discrimination beyond the existing
character set.

A newly highlighted image region is therefore a hypothesis, not a
discovered taxonomic character. Failure to validate a candidate is still
informative: it may reveal shortcut learning or an unstable feature.

## 4.7. An illustrative reading of possible results

- If A and B have comparable performance on new populations, the
  established character set may already be adequate for this
  classification task.

- If A performs well but C performs poorly, improving automated
  character measurement becomes a clear methodological priority.

- If B outperforms A under random image splitting but fails on new
  populations, it may be learning population-specific or technical cues.

- If D reliably outperforms C on new populations, the extra learned
  features deserve investigation. If one is independently measurable and
  improves identification, the work may contribute to taxonomy as well
  as machine learning.

The project does not require a new algorithm at the outset; the pilot
results should determine whether a new method is needed.

# 5. Statistical and theoretical questions for the project associate

The following should be treated as possible research contributions
rather than a fixed list of software tasks.

## A. How much information is contained in known characters?

Compare the predictive information in C with that in X, and examine
incremental information supplied by learned representations Z(X). Use
cross-validated predictive performance as the practical starting point,
with conditional information measures or constrained feature-selection
methods as more advanced possibilities. Highly correlated features and
measurement errors need explicit treatment.

## B. Which features remain stable when populations change?

Randomly splitting photographs can give an optimistic estimate if
individuals share a population, host, slide-preparation batch or imaging
session. Develop evaluation and feature-selection procedures using whole
populations as held-out groups. Study the stability of selected
characters and the change in prediction error under different sampling
conditions. A robust feature should work across populations, not just
within the training set.

## C. How should explanations be tested?

A visually convincing heatmap is not sufficient evidence that a model
uses a particular morphological character. Evaluate named-character
predictions against expert measurements, perform controlled feature
interventions in concept-based models, and test whether predictions
change in biologically plausible ways. Examine whether concept
representations carry unwanted information beyond their declared
meaning.

## D. Can unknown features be distinguished from artefacts?

Compare learned patterns across repeated model training runs and
independent populations. Test sensitivity to background removal,
illumination and preparation batches. If a stable candidate feature
emerges, define a measurable characteristic, ask taxonomists to score it
without access to species labels, and test its discriminatory value in
an independent set of molecularly confirmed specimens. This would be a
candidate diagnostic character, not automatically a new taxonomic
character.

## E. How should uncertainty and comparisons be quantified?

Report macro F1-score and species-wise sensitivity alongside accuracy;
assess calibration and the ability to flag uncertain identifications.
Use grouped resampling or hierarchical analysis so that confidence
intervals reflect the number of independent populations rather than
treating every image as independent. Tune models only on training and
validation groups, and reserve a genuinely untouched test set.

# 6. Biological data needed to answer these questions

A provisional target is six important Meloidogyne species and at least
1,000 individual perineal pattern images per species, subject to
availability and reliable identification. Species could include *M.
graminicola*, *M. incognita*, *M. javanica*, *M. arenaria, M. hapla* and
*M. enterolobii*. Total image count is less important than collecting
individuals from multiple independently sampled and molecularly
confirmed populations.

Each image should be linked to a specimen identifier, population, host,
collection site, slide-preparation batch, microscope and imaging
session. Repeated photographs of one specimen should never be separated
across training and testing. For at least a balanced subset, taxonomists
should record the dorsal arch, lateral lines, phasmid locations, vulval
and anal landmarks, and striation structure. The exact character list
and measurement rules must be agreed before model development, including
which variables are established diagnostic characters and which are
exploratory measurements.

A separate external dataset---ideally from another laboratory or
taxonomic group---would strengthen any claim that a proposed method is
broadly useful rather than specific to one image collection.

# 7. Proposed initial work programme

  -------------------------------------------------------------------------------
  Stage            Immediate objective         Concrete output
  ---------------- --------------------------- ----------------------------------
  1\. Literature   Review concept-based        Annotated literature matrix; 2--3
  and problem      learning, feature           precise research questions and
  definition       discovery, shortcut         candidate methods.
                   learning and image-based    
                   taxonomy.                   

  2\. Pilot using  Prepare a small             Feasibility report showing
  existing images  expert-annotated subset;    annotation agreement, initial
                   compare measured-feature    accuracy and likely data
                   and image baselines.        limitations.

  3\. Pre-register Finalise the independent    Written analysis protocol and
  main comparisons population split, metrics,  reproducible code structure.
                   model selection rules and   
                   artefact tests.             

  4\. Expanded     Compare restricted,         Performance, robustness and
  dataset and      unrestricted, hybrid and    interpretability results;
  methodological   discovery approaches under  candidate features for biological
  study            external validation.        validation.
  -------------------------------------------------------------------------------

The first milestone is not to obtain a higher accuracy than the
published model. It is to show, on a pilot set, that the predefined
morphological characters can be scored reproducibly and that restricted
and unrestricted models can be compared fairly.

# 8. What would constitute a strong contribution?

A solid applied result would be a larger, better-validated species
classifier. A stronger methods paper would quantify the trade-off
between accuracy, interpretability and population-level reliability. The
most ambitious contribution would be a new or substantially improved
statistical learning procedure for identifying stable, biologically
meaningful features, supported by independent biological validation and
demonstrated on more than one taxonomic dataset.

This project is deliberately positioned between taxonomy, computer
vision and statistics. The project associate is expected to participate
in the formulation of the statistical questions, not merely to implement
selected neural-network architectures. The biological team will provide
confirmed specimens, expert character definitions and interpretation;
the statistical team will develop the comparison framework, tests of
robustness, uncertainty assessment and, where justified, new
methodology.

# 9. Planned publications and expected research contributions

The project is intended to support two complementary papers. Their
scopes should remain distinct so that each makes an independent
scientific contribution. Publication in a leading journal will depend on
the novelty and strength of the evidence, not merely the number of
images or classifiers tested.

## Paper 1 --- Critical review and methodological framework

Working title: From Taxonomic Characters to Machine-Learned Features:
Interpretability and Reliability in Automated Species Identification

Purpose: Establish how published image-based species identification
studies obtain, use and evaluate morphological information. Distinguish
(i) expert-measured characters, (ii) automatic measurement of known
characters, (iii) unrestricted feature learning with post-hoc
explanations, (iv) explicitly constrained or concept-based models, and
(v) discovery and independent validation of new candidate characters.

Specific outputs:

- A transparent literature-search and screening protocol, covering
  multiple taxonomic groups rather than nematodes alone.

- A coded evidence matrix documenting feature type, role of expert
  knowledge, interpretability method, validation unit, independent
  datasets and evidence of biological feature validation.

- A practical framework for judging whether a model explanation is
  biologically convincing and whether its validation supports
  generalisation.

- A synthesis of unresolved statistical problems that motivates the
  original research paper.

What needs to be done: Co-develop the feature-classification framework,
define the quantitative evidence items, assess evaluation and
uncertainty practices, and lead methodological synthesis. A conventional
pooled meta-analysis of reported accuracies is not recommended unless
meaningful comparability of datasets and validation designs can be
established.

Possible venues: Methods in Ecology and Evolution (review or
perspective); Biological Reviews (if the synthesis establishes a broad
conceptual advance). The final choice should follow the literature
search and assessment of novelty.

## Paper 2 --- Hypothesis-driven methodological and experimental research

Working title: Taxonomic Knowledge versus Automatic Feature Learning: A
Framework for Interpretable Species Identification

Purpose: Test whether established characters contain sufficient
predictive information, whether additional learned features improve
classification on independent populations, and whether any additional
features can be validated as measurable morphology.

Core comparisons:

- Expert-measured morphological characters versus unrestricted image
  models, with a common held-out evaluation set.

- Strict concept-based models that classify exclusively through
  predicted taxonomic characters versus hybrid models that also retain
  learned image information.

- Random image splitting versus population-held-out and, when feasible,
  laboratory-held-out testing.

- Feature stability, uncertainty calibration, and controlled tests of
  whether predictions genuinely depend on the named characters.

Principal statistical problems for the associate: Develop fair and
clustered comparisons of model performance; quantify feature sufficiency
and incremental predictive value; investigate stability of selected
features under population changes; account for errors in expert
character measurements; and design tests that distinguish biological
information from image artefacts.

What constitutes a strong result: A reproducible finding about the
trade-off between interpretability, predictive performance and
generalisation; a rigorously validated previously unrecognised
morphological character; or an improved, general method for learning
stable biologically meaningful features. Simply exceeding the earlier
\~95% accuracy would not be sufficient for the intended publication
level.

# Journals of interest
* Methods in Ecology and Evolution for a broadly useful methodological framework
* Systematic Biology for a major contribution to systematics
* Nature Communications for a substantial interdisciplinary advance
* Nature Machine Intelligence becomes a realistic aspiration only if a genuinely new, general machine-learning method is developed and evaluated on additional datasets beyond Meloidogyne.

### Possible third paper
Only if the statistics yields a separate new method
If the project produces an original method for feature sufficiency, population-invariant feature learning, or character-constrained prediction that is clearly distinct from existing approaches, a separate methodological paper could be considered. Such a paper would need formal method development, comparison with strong contemporary baselines, and validation across different biological datasets. This is an opportunity, not a promised publication.

# Priority and sequencing
Work on the review and the image-annotation should proceed in parallel. The review will sharpen the research questions; the pilot will reveal whether the proposed taxonomic characters can be measured reproducibly. Population-aware sampling and test-set design should be finalised before large-scale model training. The experimental paper should remain the main research priority.


## Priority and sequencing

Work on the review and the image-annotation should proceed in parallel.
The review will sharpen the research questions; the pilot will reveal
whether the proposed taxonomic characters can be measured reproducibly.
Population-aware sampling and test-set design should be finalised before
large-scale model training. The experimental paper should remain the
main research priority.

# Selected starting references

Das, S. et al. (2026). A deep learning framework for species-level
identification of root-knot nematodes using perineal pattern images.
Scientific Reports 16, 3180. https://doi.org/10.1038/s41598-025-33143-y

Thevenoux, R. et al. (2021). Image based species identification of
Globodera quarantine nematodes using computer vision and deep learning.
Computers and Electronics in Agriculture 186, 106058.

Koh, P. W. et al. (2020). Concept Bottleneck Models. Proceedings of ICML
2020. https://proceedings.mlr.press/v119/koh20a.html

Chen, C. et al. (2019). This Looks Like That: Deep Learning for
Interpretable Image Recognition. NeurIPS 2019.

Geirhos, R. et al. (2020). Shortcut learning in deep neural networks.
Nature Machine Intelligence 2, 665--673.
