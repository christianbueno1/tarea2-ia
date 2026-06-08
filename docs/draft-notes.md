## Compilar archivo latex usando un contenedro textlive usando podman

```bash
cd ~/projects/tarea2-ia
mkdir -p output

# 1) Primera pasada (genera .aux en output)
podman run --rm -v "$(pwd)":/data:Z -w /data docker.io/texlive/texlive:latest pdflatex -output-directory=output main.tex

# 2) Ejecutar bibtex desde el directorio output sobre el archivo base (sin extensión)
podman run --rm -v "$(pwd)":/data:Z -w /data/output docker.io/texlive/texlive:latest bibtex main

# 3) Dos pasadas adicionales de pdflatex para resolver referencias cruzadas
podman run --rm -v "$(pwd)":/data:Z -w /data docker.io/texlive/texlive:latest pdflatex -output-directory=output main.tex
podman run --rm -v "$(pwd)":/data:Z -w /data docker.io/texlive/texlive:latest pdflatex -output-directory=output main.tex

```