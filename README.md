# AIC · Apuntes de examen

Mirror estático de los apuntes publicados en
https://kingjorjai.github.io/aic-apuntes/

El contenido se genera con Quarto + `quarto-live` desde la rama `notes/apuntes`
del repo `jorge.are.fdz/ehu-aic` en GitLab. Para actualizar:

```sh
cd <repo>/notes
quarto render --output-dir /tmp/opencode/site
cp -r /tmp/opencode/site/. <este repo>/
git add -A && git commit -m "Update notes" && git push
```

El sitio GitLab Pages no es alcanzable por HTTPS porque el namespace
`jorge.are.fdz` contiene puntos y el certificado `*.gitlab.io` no cubre
subdominios de subdominios; además ese proyecto es privado.
