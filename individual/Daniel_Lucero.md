# Entrega Individual — Prácticas 6, 7 y 8 — [Daniel Eduardo Lucero Peña]

**Consulta 1 (RIGHT OUTER JOIN):** Ventas/tickets y productos incluidos (conservando todos los tickets aunque no tengan renglones en `incluir`).
Álgebra: `π ticket_venta, total, cod_barra (incluir ⟖ ticket = ticket_venta (ρ ticket_venta ← ticket (venta)))`
SQL: `SELECT v.ticket AS ticket_venta, v.total, i.cod_barra FROM incluir i RIGHT OUTER JOIN venta v ON i.ticket = v.ticket ORDER BY v.ticket, i.cod_barra;`
![Resultado Consulta 1](capturas/consulta1Lucero.JPG)

**Consulta 2 (Selección, proyección y reunión):** Productos con precio mayor a `400` que aparecen en algún ticket vendido.
Álgebra: `π cod_barra, nombre, precio, ticket (σ precio > 400 (productos ⋈ incluir))`
SQL: `SELECT DISTINCT p.cod_barra, p.nombre, p.precio, i.ticket FROM productos p JOIN incluir i ON p.cod_barra = i.cod_barra WHERE p.precio > 400 ORDER BY p.precio DESC, p.cod_barra;`
![Resultado Consulta 2](capturas/consulta2Lucero.JPG)

**Consulta 3 (División relacional):** Productos incluidos en todos los tickets registrados (`0 rows`, ningún producto aparece en la totalidad de las ventas).
Álgebra: `π cod_barra, ticket (incluir) ÷ π ticket (venta)`
SQL: `SELECT p.cod_barra FROM productos p WHERE NOT EXISTS (SELECT v.ticket FROM venta v WHERE NOT EXISTS (SELECT 1 FROM incluir i WHERE i.cod_barra = p.cod_barra AND i.ticket = v.ticket)) ORDER BY p.cod_barra;`
![Resultado Consulta 3](capturas/consulta3Lucero.JPG)

---