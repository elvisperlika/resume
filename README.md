# Elvis Perlika · CV

| Lingua / Language | PDF |
| --- | --- |
| Italiano | [Scarica il CV](https://elvisperlika.github.io/resume/resume-it.pdf) |
| English | [Download the CV](https://elvisperlika.github.io/resume/resume-en.pdf) |

Le due versioni condividono il modello `resume.tex` e i contenuti in `cv/`.
Per aggiornare un testo, modifica la coppia `\cvtext{italiano}{English}`.

Con Tectonic puoi compilare entrambe le versioni da VS Code con la ricetta
**Tectonic (IT + EN)** oppure da terminale.

```sh
tectonic --untrusted resume-it.tex
tectonic --untrusted resume-en.tex
```

A ogni push su `main`, GitHub Actions ricompila e pubblica entrambi i PDF su GitHub Pages.
