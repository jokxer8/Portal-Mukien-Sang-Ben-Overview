# Avances y alcance

[Volver al inicio](../README.md) · [Propuesta editorial](propuesta.md)

**Corte del 26 de noviembre de 2026.** La portada provisional está publicada y respondió con HTTP 200 y TLS válido durante la comprobación registrada. Es una página estática: la biblioteca, el lector, el panel, los perfiles y el formulario todavía no están implementados.

- Se verificó que el HTML y la hoja de estilos servidos coincidían con los archivos de origen.
- La publicación usa HTTPS por un túnel hacia un origen local. La nube personal permanece separada. Las pruebas registradas rechazaron el acceso a rutas privadas y no comprobaron el portal como aplicación completa.
- El respaldo local incluyó la portada provisional y su configuración de hosting. La recepción independiente en Windows se comprobó por SHA-256 en una ejecución asistida. La restauración funcional ya ensayada fue para un sitio de prueba separado; falta el ensayo del portal provisional en sí.

Siguiente hito editorial: revisar contenido, créditos y navegación con una vista previa antes de publicar la versión completa.

| Estado al corte | Qué significa |
|---|---|
| Portada verificada | Se comprobó la entrega de la página y los estilos previstos. |
| Recuperación del portal pendiente en este primer corte | Recibir y validar la copia no reemplaza restaurarla. El ensayo del sitio de muestra no prueba la restauración de este portal. |
| Catálogo y lector propuestos | Todavía corresponde revisar fichas, permisos y navegación en una vista previa. Consulta los [criterios de la biblioteca](propuesta.md#cómo-se-revisará-la-biblioteca). |

## Actualización del 30 de noviembre · continuidad de la portada

La portada provisional dejó de responder por el fallo de arranque del alojamiento compartido. Tras recuperar el servidor web se volvió a observar **HTTP 200 y TLS válido**. La generación de Hosting que incluye esa portada se inspeccionó y se verificó también en Windows mediante SHA-256.

La evidencia confirma disponibilidad recuperada y una copia íntegra. No confirma haber restaurado la portada desde esa copia. El catálogo, lector, perfiles y formulario no se publicaron en ese corte. [Caso público de continuidad](https://github.com/jokxer8/Jokxer-HomeLab-Overview/blob/main/docs/respaldos-y-continuidad/continuidad-nas-2026-11-30.md).

## Actualización del 3 de diciembre · retorno tras reinicio

En la prueba de retorno de servicios del HomeLab, la portada respondió con **HTTP 200**. No se probó la restauración desde copia ni la entrega de la biblioteca. TLS y coincidencia de archivos descritos arriba corresponden a sus fechas originales. [Caso de continuidad](https://github.com/jokxer8/Jokxer-HomeLab-Overview/blob/main/docs/respaldos-y-continuidad/continuidad-nas-2026-12-03.md).

## Restauración aislada · 5 de diciembre de 2026

El ensayo sirvió en Nginx temporal la portada y otro proyecto restaurado del mismo respaldo. En conjunto, **9 de 9 archivos** coincidieron por SHA-256 y **2 de 2 recursos inexistentes** fueron rechazados. No se reconstruyó producción ni se revisó la presentación en el navegador. [Evidencia y límites](https://github.com/jokxer8/Jokxer-HomeLab-Overview/blob/main/docs/respaldos-y-continuidad/recuperacion-nas-2026-12-05.md#recuperar-un-nas-sin-tocar-producción).

## Migración al dominio oficial · 12 de diciembre de 2026

La portada provisional pasó a [mukiensang.com](https://mukiensang.com/). Se verificó HTTP 200 por las rutas local y pública, además de la redirección de «www». El monograma MKS se incorporó al encabezado y a la pestaña. Durante la validación de los recursos se registraron **11 respuestas HTTP 200** (ocho locales y tres públicas), y se revisó la apariencia en escritorio.

**Pendiente:** revisión móvil, prueba de restauración de la versión posterior a la migración y publicación del contenido editorial. La prueba de recuperación del 5 de diciembre no cubre ese despliegue. [Evidencia de hosting](https://github.com/jokxer8/Jokxer-HomeLab-Overview/blob/main/docs/infraestructura/hosting-web.md#migración-e-identidad-del-portal--12-de-diciembre-de-2026).
