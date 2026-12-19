# Elvis Perlika · CV

<table align="center" width="100%">
  <thead>
    <tr>
      <th width="33%" align="center">🇬🇧 English</th>
      <th width="33%" align="center">🇮🇹 Italian</th>
      <th width="33%" align="center">🇫🇷 French</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><a href="https://elvisperlika.github.io/resume/resume-en.pdf">Download English CV (PDF)</a></td>
      <td align="center"><a href="https://elvisperlika.github.io/resume/resume-it.pdf">Download Italian CV (PDF)</a></td>
      <td align="center"><a href="https://elvisperlika.github.io/resume/resume-fr.pdf">Download French CV (PDF)</a></td>
    </tr>
  </tbody>
</table>

## Edit and build

All three versions share the layout in `resume.tex` and the content in `cv/`.
Use `\cvtext{Italian}{English}{French}` for translated text. Edit shared details, such as links and technologies, once.

With [Tectonic](https://tectonic-typesetting.github.io/) installed, run the **Tectonic (IT + EN + FR)** recipe in VS Code or build all three PDFs from the repository root:

```sh
tectonic --untrusted resume-en.tex
tectonic --untrusted resume-it.tex
tectonic --untrusted resume-fr.tex
```

Every push to `main` triggers GitHub Actions to rebuild all three PDFs and publish them to GitHub Pages.
