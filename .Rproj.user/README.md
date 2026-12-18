# Final project: Pitch Perception, Autism, and Musical Training

**Author:** Sheya Singha  
**Course:** CogSci 325 (Data with R), Fall 2026

## Research question
Do autistic and neurotypical people differ in musical pitch perception, and do musical training and cognitive abilities help explain any difference?

## Files in this folder

| File | What it is |
|---|---|
| `APC_grouplevel.csv` | The data (see below) |
| `Singha_Exploratory_Analysis.Rmd` | **Exploration file** (R Markdown) |
| `Singha_Exploratory_Analysis.html` | HTML made from the exploration file |
| `Singha_Communication.qmd` | **Communication file** (Quarto, journal-article style) |
| `Singha_Communication.pdf` | The camera-ready PDF made from the Quarto file |
| `references.bib` | References used by the Quarto file |
| `final-project.Rproj` | RStudio project file (open this first) |

## Data and how to download it yourself
- **Dataset:** Liu, F., & Ong, J. H. (2021). *Autism, pitch perception and cognition*. University of Reading. Dataset. CC BY 4.0.
- **Landing page:** <https://doi.org/10.17864/1947.316> (this goes to <https://researchdata.reading.ac.uk/316/>)
- **How to download:**
  1. Open the landing page above.
  2. Use the download link for the dataset files. This gives a zip file named `316_documents.zip`.
  3. Unzip it. It contains six CSV files and a README (codebook).
  4. I used one file, `APC_grouplevel.csv`. It is already copied into this folder, so you do not need to download anything to knit.
- **Related paper (same data):** Ong, J. H., Zhao, C., Bacon, A., Leung, F. Y. N., Veic, A., Wang, L., Jiang, C., & Liu, F. (2023). The relationship between autism and pitch perception is modulated by cognitive abilities. *Journal of Autism and Developmental Disorders, 54*(9), 3400-3411. <https://doi.org/10.1007/s10803-023-06075-7>

The CSV file is saved in Latin-1 text encoding, so the code reads it with `locale = locale(encoding = "latin1")`.

## How to knit
1. Open `final-project.Rproj` in RStudio (this sets the working folder).
2. One time only, run `install.packages("tidyverse")` in the Console.
3. Open `Singha_Exploratory_Analysis.Rmd` and click **Knit**. This makes the HTML file.
4. Open `Singha_Communication.qmd` and click **Render**. This makes the PDF (it uses Quarto's built-in Typst, so no LaTeX is needed). If you get a Typst error, update RStudio/Quarto.

No edits are needed. All files are read from this folder.
