# Práctica 6 - Bioinformática en laboratorio (Estructuras 3D con Biopython)

Repositorio con la resolución de la **Hoja de ejercicios 5 - GBIO** de la asignatura de Bioinformática (GCID - ULPGC). En esta práctica se trabaja con estructuras tridimensionales de proteínas en formato PDB mediante **Biopython** (`Bio.PDB`), aplicando la jerarquía **SMCRA** (*Structure, Model, Chain, Residue, Atom*), el cálculo de geometría molecular, alineamiento de secuencias, búsqueda de homólogos con **BLAST** y construcción de árboles filogenéticos.

## Estructura del proyecto

p6/
├── data/
│   ├── 1A3N.pdb      # Hemoglobina humana (Ejercicio 1)
│   ├── 1CQ0.pdb      # Orexina-B / Hipocretina-2 (Ejercicio 3)
│   ├── 1LYZ.pdb      # Lisozima del huevo de gallina (Ejercicio 2)
│   └── 1WSO.pdb      # Orexina-A / Hipocretina-1 (Ejercicio 3)
├── .gitignore
├── ejercicios.ipynb  # Notebook con la resolución de los ejercicios
└── README.md

*(Las estructuras experimentales han sido obtenidas desde [RCSB Protein Data Bank](https://www.rcsb.org/) en formato Legacy PDB).*

## Contenido de los ejercicios

### Ejercicio 1: Hemoglobina humana (`1A3N`)
* Descarga, visualización y carga de la estructura en Biopython.
* **(a)** Cálculo de la distancia euclidiana (en Å) entre los átomos `O` del primer y último residuo estándar de la cadena A.
* **(b)** Cálculo del ángulo diedro entre los átomos `N`, `CA`, `C` y `O` del primer residuo de la cadena A mediante `calc_dihedral`.
* **(c)** Cálculo del centro de masas de la estructura completa de la hemoglobina.

### Ejercicio 2: Lisozima del huevo de gallina (`1LYZ`)
* Descarga, visualización y carga de la estructura en Biopython.
* **(a)** Conteo total de átomos y obtención del nombre del primer y último átomo de la lista.
* **(b)** Cálculo del ángulo en grados entre los tres primeros átomos de la lista mediante `calc_angle`.
* **(c)** Identificación de la cadena y el residuo del átomo situado en la posición central de la lista usando `.get_parent()`.

### Ejercicio 3 (Final): Orexina-A / Hipocretina-1 (`1WSO`) y Orexina-B / Hipocretina-2 (`1CQO`)
1. Extracción de las secuencias de aminoácidos a partir de las estructuras PDB.
2. Alineamiento global entre ambas secuencias y cálculo de su grado de similitud / identidad.
3. Búsqueda de homólogos mediante **BLASTp** (`Bio.Blast.NCBIWWW`) para la Orexina-A.
4. Construcción de un árbol filogenético a partir de los resultados de BLAST utilizando el método **Neighbor Joining** (`Bio.Phylo`).
5. Desarrollo de una función en Biopython para calcular la distancia máxima entre átomos de una proteína y comparar ambas estructuras.

## Requisitos e instalación

Para ejecutar `ejercicios.ipynb` es necesario tener instalado Python 3 y las siguientes librerías:

`pip install biopython numpy matplotlib`

*(Opcional: para la visualización 3D interactiva en Jupyter Notebook se puede instalar `py3Dmol` o abrir los archivos `.pdb` con **PyMOL**).*
