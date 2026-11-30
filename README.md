# Eigenfaces — Facial Recognition with Linear Algebra

Java application for **face image reconstruction, eigenface generation and identification**, built with linear algebra only (no machine-learning libraries). Developed for the *Linear Algebra and Programming Lab* course (LAPR1) at ISEP, December 2024 – January 2025, in a team of 4.

<!-- TODO: add an example here: input image, eigenfaces and the closest match found, e.g. ![Result](docs/example.png) -->

## What it does

The program has four functionalities, selectable from an interactive menu or from the command line:

| # | Functionality | Output |
|---|---|---|
| 1 | **Matrix reconstruction**: reads a matrix from a CSV file and rebuilds it using the *k* largest eigenvalues, reporting the approximation error (mean absolute error). | Reconstructed matrix (CSV) |
| 2 | **Eigenfaces**: builds the image matrix from a folder of face images and computes the eigenfaces. | Eigenface images |
| 3 | **Identification**: projects an input image onto *k* eigenfaces and finds the most similar image in the dataset using the **Euclidean distance**. | Most similar image |
| 4 | **Image generation**: builds a new image from the mean face, eigenvalues and eigenfaces. | Generated image |

## How it works

1. Images are converted to vectors and stacked into a matrix.
2. The mean image is subtracted and the covariance matrix is computed.
3. The eigenvalues and eigenvectors are obtained with an eigendecomposition (Apache Commons Math), and the eigenfaces are derived and normalized.
4. Images are projected onto the eigenface space, where reconstruction and nearest-neighbour identification are done.

## Tech stack

Java, Apache Commons Math 3 (`EigenDecomposition`, `RealMatrix`), `javax.imageio` for image reading and writing.

## Getting started

**Prerequisites:** a recent JDK (developed with JDK 23) and the [Apache Commons Math 3](https://commons.apache.org/proper/commons-math/) jar.

```bash
# compile
javac -cp commons-math3-3.6.1.jar -d out src/*.java

# interactive mode
java -cp out:commons-math3-3.6.1.jar Main

# non-interactive mode
java -cp out:commons-math3-3.6.1.jar Main -f <1-4> -k <eigenfaces> [-i <input.csv>] [-d <image folder>]
```

Options: `-f` functionality (1 to 4), `-k` number of eigenvalues/eigenfaces, `-i` input CSV (required for 1 and 3), `-d` image folder (required for 2, 3 and 4). On Windows use `;` instead of `:` in the classpath.

Example:

```bash
java -cp out:commons-math3-3.6.1.jar Main -f 2 -k 40 -d baseImagens
```

The repository includes a sample image base (`baseImagens/`, images and their CSV versions) and example inputs for functionalities 1 and 3.

## My contribution

I was the **main contributor** in a team of 4. My main work:

- The **interactive menu** and the program flow.
- **CSV output** of the results.
- The **error evaluation** (mean absolute error) of the matrix reconstruction.
- Responsible for the main algebra behind all the program.