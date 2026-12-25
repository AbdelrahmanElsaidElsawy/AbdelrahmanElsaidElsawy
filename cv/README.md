# CV (source of truth)

Edit the `.tex` files here. Pushing to `main` runs `.github/workflows/build-cv.yml`,
which rebuilds the PDFs in this folder.

The portfolio site
([AbdelrahmanElsaidElsawy.github.io](https://github.com/AbdelrahmanElsaidElsawy/AbdelrahmanElsaidElsawy.github.io))
syncs only the PDFs — do not keep a second copy of the LaTeX there.

| Source | Variant | PDF |
| --- | --- | --- |
| `cv.tex` | English designed | `Abdelrahman_Elsaid_Elsawy_CV.pdf` |
| `cv_ats.tex` | English ATS | `Abdelrahman_Elsaid_Elsawy_CV_ATS.pdf` |
| `cv_de.tex` | German designed | `Abdelrahman_Elsaid_Elsawy_Lebenslauf.pdf` |
| `cv_ats_de.tex` | German ATS | `Abdelrahman_Elsaid_Elsawy_Lebenslauf_ATS.pdf` |
| `cv_tr.tex` | Turkish designed | `Abdelrahman_Elsaid_Elsawy_Özgeçmiş.pdf` |
| `cv_ats_tr.tex` | Turkish ATS | `Abdelrahman_Elsaid_Elsawy_Özgeçmiş_ATS.pdf` |
| `cv_fr.tex` | French designed | `Abdelrahman_Elsaid_Elsawy_Curriculum_Vitae.pdf` |
| `cv_ats_fr.tex` | French ATS | `Abdelrahman_Elsaid_Elsawy_Curriculum_Vitae_ATS.pdf` |
| `cv_ar.tex` | Arabic designed (XeLaTeX) | `عبدالرحمن_السعيد_الصاوي_السيرة_الذاتية.pdf` |
| `cv_ats_ar.tex` | Arabic ATS (XeLaTeX) | `عبدالرحمن_السعيد_الصاوي_السيرة_الذاتية_ATS.pdf` |

Designed versions: header photo (`cv/profile.jpg`) plus LinkedIn QR
(clickable, no URL text in the header).
ATS versions keep plain LinkedIn/Linktree URLs for parsers (no photo, no QR).
Arabic CVs compile with XeLaTeX + Amiri.
