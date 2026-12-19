# Elvis Perlika · CV

<table align="center" width="100%">
  <thead>
    <tr>
      <th width="50%" align="center">🇬🇧 English</th>
      <th width="50%" align="center">🇮🇹 Italian</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><a href="https://elvisperlika.github.io/resume/resume-en.pdf">Download English CV (PDF)</a></td>
      <td align="center"><a href="https://elvisperlika.github.io/resume/resume-it.pdf">Download Italian CV (PDF)</a></td>
    </tr>
  </tbody>
</table>

## Edit and build

Both versions share the layout in `resume.tex` and the content in `cv/`.
Use `\cvtext{Italian}{English}` for translated text. Edit shared details, such as links and technologies, once.

With [Tectonic](https://tectonic-typesetting.github.io/) installed, run the **Tectonic (IT + EN)** recipe in VS Code or build both PDFs from the repository root:

```sh
tectonic --untrusted resume-en.tex
tectonic --untrusted resume-it.tex
```

Every push to `main` triggers GitHub Actions to rebuild both PDFs and publish them to GitHub Pages.
