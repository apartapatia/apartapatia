# Profile artwork

Generated with [Florilegium](https://github.com/kevinraymond/florilegium),
by Kevin Raymond (MIT), at commit
`bc5fbd7f9f35a1ae5c64c231ae81a6d86d23756f`.
The upstream license is included in `florilegium-LICENSE.txt`.

`profile.tex` sets the profile text, fixed seed, autumn age and Vesper-inspired
colors. The PNG is rendered at twice its displayed width; viewing the README
requires no LaTeX installation or external image hosting.

To rebuild, install LuaLaTeX (with fontspec, TikZ, eso-pic and Latin Modern fonts)
and Poppler (`pdftoppm`). From the repository root:

```sh
git clone https://github.com/kevinraymond/florilegium.git /tmp/florilegium-readme
git -C /tmp/florilegium-readme checkout bc5fbd7f9f35a1ae5c64c231ae81a6d86d23756f
cp assets/profile.tex /tmp/florilegium-readme/profile.tex
(cd /tmp/florilegium-readme && lualatex -interaction=nonstopmode -halt-on-error profile.tex && pdftoppm -scale-to 1680 -png -singlefile profile.pdf profile)
cp /tmp/florilegium-readme/profile.png assets/profile.png
```
