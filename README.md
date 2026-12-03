# spdx-multiple-licenses

Python (uv) project with `pygithub==1.59.1`. Its stored license data is a **list** of separate licenses, `GPL-3.0`, `GPL-3.0-or-later`, and `LGPL-3.0`, not one expression. Its transitive dependencies (requests, PyJWT, PyNaCl, …) also come along.

**Tests:** with more than one license, the export can't build an expression, so pygithub should have `NOASSERTION` for `licenseDeclared`/`licenseConcluded` and a `licenseComments` that lists all three licenses. Compare with `spdx-license-expression`, where one expression string is exported as is.
