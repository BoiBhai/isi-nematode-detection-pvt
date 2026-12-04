# 6 species of nematodes

$Y$ is the species of Meloidogyne:
1. Graminicola
2. Incognita
3. Javanica
4. Hapla
5. Enterolobii
6. Arenaria


# Diferences between these types and detection mechanisms (Gemini)
### 1. Differentiating Perineal Pattern Features

Adult female root-knot nematodes (*Meloidogyne* spp.) are separated morphologically by cuticular ridges (striae), arch shape, and lateral markings around the vulva and anus.

---

| Species | Dorsal Arch | Striae & Cuticular Texture | Lateral Lines & Key Landmarks |
| --- | --- | --- | --- |
| ***M. graminicola*** | Low to rounded | Relatively fine, smooth to slightly wavy | Indistinct/weak lateral lines; prominent phasmids |
| ***M. incognita*** | High, squarish to rounded, often indented near tail | Wavy to coarse, closely spaced, often zig-zagging near dorsal arch | No distinct lateral incisures; dorsal striae bend sharply inward/downward near tail |
| ***M. javanica*** | Low to moderately rounded | Smooth to gently wavy | Clear, distinct lateral lines (incisures) separating dorsal and ventral striae |
| ***M. hapla*** | Low to rounded | Fine, smooth to slightly wavy | Often shows punctations (stippling) near tail tip; lateral lines weak/variable |
| ***M. enterolobii*** | High, rounded to oval | Smooth to wavy, generally finer/more uniform than *M. incognita* | Lacks prominent lateral incisures; high dorsal arch often overlaps *M. incognita* visually |
| ***M. arenaria*** | Low, rounded to flattened | Wavy striae with forking/short irregular striae near lateral lines | Lateral fields marked by forked or broken striae rather than a clean groove |

---

### 2. Signals to Leverage for Explainable ML

Perineal patterns alone have within-species variation and overlap (especially between *M. incognita*, *M. enterolobii*, and *M. javanica*), so pairing visual features with temporal metadata strengthens both accuracy and explanation.

* **Morphological & Texture Features (Images):**
* **Arch geometry:** Dorsal-to-ventral height ratio, arch curvature, and tail-tip indentation/stippling.
* **Ridge frequency & orientation:** Striae spacing, wave amplitude/roughness, and ridge angle near the lateral zones.
* **Lateral-zone discontinuities:** Presence of continuous lateral incisures (*M. javanica*) vs. forked/broken striae (*M. arenaria*) or phasmid/tail-tip cues (*M. graminicola*).

* **Collection Date & Time (Metadata):**
* **Seasonal & temperature proxies:** Cyclical encoding (`sin`/`cos` of day-of-year) captures crop cycles and soil temperature regimes—for example, *M. hapla* favors cooler/temperate conditions while *M. incognita*, *M. javanica*, and *M. graminicola* are prominent in warmer/tropical-subtropical windows.
* **Batch/session & time-of-day effects:** Collection timestamps often correlate with sampling site, host crop stage, or slide-prep/imaging batches. Treat timestamp features carefully as *contextual covariates* rather than direct species proof so the model does not over-rely on sampling bias.

# Desired Feature procurement

The following is my assumption on what kind of data will be available in how much detail/ certainty. It may vary. However these are some desired variables I came up with based on the above summary.

$X$, metadata registered beforehand:
1. Collection region
2. Collection time
3. Collection temperature (and other relevant climatic conditions?)
4. Collection host crop life-stage

$(\hat X, p_X)$, machine derived from perineal imagery, with appropriate certainty scores (based on expert input/ machine confidence):
1. Perineal section shape, curvature, jaggedness
2. Dorsal, ventral heights
3. Dorsal arch length
4. Dorsal arch curvature and curvature variance
5. Striae spacing, wave amplitude/roughness
6. **Ridge angle near the lateral zones** (What is this?)

$C$, categorical concepts derived from expert annotations: Unknown what could be available.

$(\hat C, p_C)$, categorical concepts machine derived from perineal imagery, with appropriate certainty scores:
* Presence of continuous lateral incisures (*M. javanica*) 
* forked/broken striae (*M. arenaria*)
* phasmid/tail-tip cues (*M. graminicola*)

$Z$, information not available from perineal imagery and also suspected to be impresent in initial annotations:
1. tail-tip indentation/stippling

CV-ML training will be required for machine derivation of all hat ( $\hat \cdot$ ) features.

