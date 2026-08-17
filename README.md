# Latent Transposons

Autoencoder no supervisado entrenado sobre secuencias de ADN de transposones humanos (TEs), para explorar si su espacio latente recupera estructura biológica conocida **sin haber visto etiquetas durante el entrenamiento**.

## Preguntas de investigación

1. **Estructura entre familias:** ¿separan Alu, LINE/L1, SVA y transposones DNA en el espacio latente sin usar labels?
2. **Reloj evolutivo intra-Alu (principal):** ¿ordena el espacio latente a las copias de Alu por edad evolutiva (AluJ → AluS → AluY, de más viejo a más joven)? La divergencia de Kimura respecto al consenso se usa como proxy de edad; las subfamilias solo se usan para validar después de entrenar, nunca durante.

Las etiquetas (familia, subfamilia, `kimura_div`) son **solo de validación** — nunca entran al modelo.

## Estructura del repo

```
data/
  raw/         genoma hg38 y hits de Dfam/RepeatMasker (no versionado, ver .gitignore)
  processed/   FASTA de secuencias + tabla de hits ya filtrados (te_seq.fasta, te_hits_df.tsv)
notebook/
  te_sequences.qmd     pipeline en R/Quarto: parsea los hits de Dfam sobre hg38 y extrae
                        las secuencias -> data/processed/
  te_autoencoder.ipynb entregable principal: featurización por k-mers, autoencoder denso
                        en PyTorch, comparación de espacios latentes y validación de las
                        dos preguntas de investigación
env-r.yml      entorno conda/micromamba para el pipeline de datos (R + Bioconductor)
env-py.yml     entorno conda/micromamba para el notebook (Python + PyTorch)
```

## Cómo reproducir

```bash
# pipeline de datos (R) - genera data/processed/ a partir de data/raw/
conda env create -f env-r.yml
conda activate te-r
quarto render notebook/te_sequences.qmd

# autoencoder (Python)
conda env create -f env-py.yml
conda activate te-py
jupyter lab notebook/te_autoencoder.ipynb
```

## Método (resumen)

- **Representación:** frecuencias de k-mers (k=4, vectores de 256 dimensiones), sin alineamiento.
- **Modelo:** autoencoder denso `256 → 64 → latent_dim → 64 → 256`, activaciones ReLU, entrenado full-batch con Adam/MSE.
- **Validación:** `silhouette_score` sobre `te_type` (RQ1) y correlación de Spearman entre `kimura_div` y la primera componente principal del latente (RQ2), ambas repetidas en varias seeds para chequear robustez a la inicialización.
- Se comparó `latent_dim=2` vs `latent_dim=4`: aumentar la dimensión del latente mejoró de forma consistente ambas métricas entre seeds. El detalle completo del análisis y las conclusiones están al final de `te_autoencoder.ipynb`.

## Ver el notebook

El notebook completo (código, gráficos y conclusiones) está en [`notebook/te_autoencoder.ipynb`](notebook/te_autoencoder.ipynb). Abierto en GitHub tiene un botón de outline/índice (ícono de tabla de contenidos arriba del archivo) para saltar directo entre secciones.

## Licencia

GPL-3.0, ver [`LICENSE`](LICENSE).
