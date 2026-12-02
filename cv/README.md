# CV

LaTeX source for the CV published at
[pankajabalasooriya.me/cv.pdf](https://www.pankajabalasooriya.me/cv.pdf).

```bash
pnpm cv        # or: make -C cv
```

Builds `cv.pdf` with `latexmk` and copies it to `../public/cv.pdf`, which the
site serves. The filename is fixed — see `src/lib/cv.ts`. Build artifacts are
gitignored; `cv.pdf` here and in `public/` are both committed so the site can
be built without a LaTeX toolchain.

Content that also appears on the site (experience, education, awards,
certificates, volunteering, research) is duplicated in `src/data/*.yaml`.
Changing one means changing the other.
