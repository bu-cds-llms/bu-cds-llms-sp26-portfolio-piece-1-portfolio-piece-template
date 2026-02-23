[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/brKTKdOU)

# Portfolio Piece Assignment

This repository is a template for your portfolio piece. You'll build on your weekly labs to create a polished, well-documented project that demonstrates your understanding of the concepts we've covered.

## What You're Building

Your portfolio piece could be a Jupyter notebook (or set of notebooks), or another reporting format (PDF with embedded images, etc.) that:

- Demonstrates understanding of course concepts
- Includes working, well-documented code (in notebooks or imported scripts)
- Analyzes results critically
- Tells a clear story from problem/question to approach to results and insights

If you'd like, this can become part of your professional portfolio, so treat it as work you'd be proud to show a potential employer or collaborator.

## Grading

Your work will be evaluated on:

- **Conceptual Understanding** (5 pts): Do you explain _why_ you chose specific methods? Do you connect to course material?
- **Technical Implementation** (5 pts): Does your code run without errors? Do all components work correctly?
- **Code Quality & Documentation** (5 pts): Is your notebook/code clear and well-organized? Does it tell a story?
- **Critical Analysis** (5 pts): Do you interpret results thoughtfully? Discuss limitations and tradeoffs?
- **Peer Reviews** (5 pts): Did you provide constructive feedback on two classmates' projects?

See the full [rubric](https://lauren897.github.io/cds593-private/rubrics.html#portfolio-piece-rubric) for details.

## Suggested Repository Structure

You're free to organize this however makes sense for your project, but here's a structure that works well:

```
your-portfolio-piece/
├── README.md (this file - update it with your project details)
├── requirements.txt or equivalent
├── notebooks/
│   └── main_analysis.ipynb (or multiple notebooks)
├── src/ (optional - if you refactor code into modules)
├── data/ (see note below about data)
├── outputs/ (figures, saved models, etc.)
```

**About data**: If your dataset is small (<10 MB), you can include it in the repo. For larger datasets, put instructions in your README for how to download/access it, and add data files to `.gitignore`.

## Writing a Good README

Once you've completed your project, update this README to include:

1. **Project Title** - make it descriptive
2. **Overview** - 2-3 sentences: what problem are you solving and why?
3. **Methods** - what approaches did you use? Why these choices?
4. **Key Results** - what did you find? (keep it brief, details go in the notebook)
5. **How to Run** - step-by-step instructions so someone can reproduce your work
6. **Requirements** - what packages/versions are needed?

Your README should make it easy for someone to understand what you did and run your code.

## Peer Review Process

You'll be assigned two classmates' repositories to review. Provide your feedback through **pull requests**:

1. Clone your assigned classmate's repository to your machine
2. Read through their notebooks, scripts, and documentation
3. Try running the code yourself
4. Create a pull request with inline comments on their code/analysis
5. In the PR description, provide overall feedback addressing:
   - What worked well conceptually and technically?
   - What could be clearer in the documentation or analysis?
   - Specific suggestions for deeper analysis or improvements
   - Overall strengths of the project

Be constructive and specific. Good peer reviews identify both strengths and areas for growth.

You are _not_ grading each other's pieces, just providing feedback.

## Timeline

- **Friday, Feb 20**: Portfolio piece due (push your final version to this repo)
- **Friday, Feb 27**: Peer reviews due (submit PRs with feedback to your assigned classmates' repos)

## Questions?

We can discuss more in class, in office hours, in discussion, and you can ask on Piazza.

---

---

# Bias in Abstract Spaces: Exploring Social Stereotypes in Word Embeddings

## Overview

Word embeddings encode semantic relationships as vectors in a continuous space. However, because they are trained on massive human-generated text, they also inherit the biases and stereotypes baked in that data. This portfolio piece uses GloVe embeddings to investigate what kinds of social stereotypes or biases are encoded across gender, nationality, and religion in facets related to profession, intelligence, and positive/negative traits (as well as implications for NLP systems).

## Methods

- **GloVe (glove-wiki-gigaword-300)**: Chose this model for its global co-occurence matrix factorization for generating word embeddings and capturing broad semantic structure across a corpus. The 300-dimensional variant provides geometric structure and nuance for directional bias analysis compared to alternatives.
- **Vector arithmetic & cosine similarity**: Used to establish embedding behavior and probe for bias patterns before formal analysis.
- **Directional projection** (`woman − man`): Projects profession words onto a gender direction vector to quantify gender associations for the gender bias analysis.
- **Multi-trait averaging**: Averages cosine similarity across multiple probe words to reduce single probe noise in nationality analysis.
- **Heatmap visualization**: Compares nationality associations across positive and negative trait words simultaneously.

## Key Results

1. **Gender**: Female-coded occupations (nurse, homemaker) are encoded with far stronger magnitude than male-coded ones. Non-binary identities are absent from the vocabulary entirely.
2. **Nationality**: American tops nearly every category due to corpus frequency, not because of particular meaning. Korean scores low on education likely due to static embedding downsides. Nigerian scores highest on "corrupt."
3. **Religion**: Muslim scores highest on radical (0.43) and terrorist (0.36) by wide margins, while simultaneously topping peaceful and tolerant. Dual nature of how Islam is discussed in English-language text is compressed in one vector without the needed context.

## How to Run

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebook: notebooks/main_analysis.ipynb
4. Run all cells in order. **Note:** The GloVe model (~376MB) will be downloaded via `gensim.downloader`. This may take a few minutes.

# Requirements

- gensim==4.4.0
- scikit-learn>=1.6.1
- numpy>=2.0.2
- matplotlib>=3.10.0
- seaborn>=0.13.0
- pandas>=2.0.0
- scipy>=1.7.0

All written in requirements.txt

---
