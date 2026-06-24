# Bitácora de práctica - Semana 10

## Nombre del estudiante
Ana

## Objetivo del sistema evaluado
El sistema debe validar los registros de producción rural y mostrar mensajes claros según el caso: error cuando el dato no sirve, advertencia cuando el dato es dudoso pero se puede aceptar, y éxito cuando todo está correcto.

## Registro de acciones

| Nº | Accion realizada | Dato ingresado | Resultado esperado | Resultado obtenido | Interpretacion |
|---|---|---|---|---|---|
| 1 | Abrir el proyecto en VS Code | No aplica | Ver archivos organizados | Archivos visibles y ordenados | El entorno está listo |
| 2 | Ejecutar index.html | No aplica | Pagina cargada correctamente | Página inicial cargada sin problemas | El sistema funciona |
| 3 | Revisar consola | No aplica | Sin errores en rojo | No aparecen errores críticos | El sistema puede continuar |
| 4 | Probar dato valido | Leche, 12 litros | Mensaje de exito | “Registro guardado correctamente” | Cumple objetivo |
| 5 | Probar campo vacio | Producto vacio | Error por campo obligatorio | Mensaje de error mostrado | El sistema detecta el campo vacío |
| 6 | Probar texto en cantidad | abc | Error por dato no numerico | Mensaje de error mostrado | El sistema valida que no sea texto |
| 7 | Probar cantidad negativa | -5 | Error por cantidad negativa | Mensaje de error mostrado | El sistema evita valores inválidos |
| 8 | Probar cantidad cero | 0 | Advertencia | Mensaje de advertencia mostrado | El sistema avisa que el dato es dudoso |
| 9 | Probar cantidad muy alta | 99999 | Advertencia | Mensaje de advertencia mostrado | El sistema alerta sobre valores extremos |
| 10 | Repetir pruebas despues de mejorar | Varios casos | Mayor numero de casos cumplidos | Mensajes más claros y diferenciados | El sistema mejoró con las correcciones |

## Mensajes interpretados

1. Mensaje observado: “Registro guardado correctamente”  
   - Interpretación: El sistema confirma que el dato ingresado es válido y se aceptó.

2. Mensaje observado: “Error: el campo no puede estar vacío”  
   - Interpretación: El sistema detecta que falta un dato obligatorio y no permite continuar.

## Validación del objetivo

- ¿El sistema cumple su objetivo funcional? Sí, porque diferencia entre error, advertencia y éxito.  
- ¿Qué salida fue más clara? El mensaje de éxito “Registro guardado correctamente”.  
- ¿Qué salida necesitaba mejora? Los mensajes de advertencia, porque al inicio eran muy generales.

## Conclusión breve

Al observar los resultados y mensajes aprendí que es importante que el sistema muestre salidas claras y fáciles de entender. Los mensajes ayudan al usuario a saber si los datos están bien o si debe corregir algo. Validar los objetivos permite comprobar que la aplicación cumple lo que promete. Al inicio algunos mensajes eran muy generales, pero después de mejorar el código se volvieron más precisos. Esto hace que el sistema sea más confiable y útil. En resumen, interpretar los mensajes y validar las salidas ayuda a mejorar la calidad del proyecto y la experiencia del usuario.
