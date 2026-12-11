## Dependências

É necessária uma distribuição LaTeX (TeX Live ou MiKTeX) com `pdflatex`.

### Pacotes LaTeX

**Apresentação (`lsdi.tex`)**
- `beamer`, com o tema `Frankfurt` e o pacote `beamerthemesplit`
- `inputenc` (utf8) e `ucs`
- `babel`, com a opção `brazil`
- `amsfonts`
- `multicol`
- `graphicx`

**Diagramas (`diagramas/*.tex`)**
- `standalone`, com a opção `tikz`
- `tikz` (pgf), com as bibliotecas `positioning`, `arrows.meta`, `calc` e `backgrounds`
- `fontenc` (T1)
- `helvet`

### Instalação (Debian/Ubuntu/WSL)

```bash
sudo apt install texlive-base texlive-latex-base texlive-latex-recommended \
  texlive-latex-extra texlive-pictures texlive-fonts-recommended \
  texlive-lang-portuguese latexmk

Compilação

latexmk -pdf lsdi.tex            # gera lsdi.pdf
latexmk -c                       # remove os arquivos auxiliares

# diagramas (opcional, são documentos independentes)
cd diagramas && latexmk -pdf diagrama_analise.tex diagrama_hdt.tex
