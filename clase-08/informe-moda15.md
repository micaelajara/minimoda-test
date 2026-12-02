# Clase 8 · Informe de bug: el cupón MODA15 descuenta también sobre el envío

Entorno: página de práctica de MiniModa, dataset v1 (https://simonethg.github.io/minimoda-test/practicas/clase-08/kit/). Fecha: 01/12/2026.

## Informe corto

| Parte | Contenido |
|---|---|
| **Síntoma** | Finanzas avisa que en noviembre el cupón MODA15 descontó de más. |
| **Regla (oráculo)** | Regla 1: el descuento del cupón es un porcentaje del subtotal. El envío no tiene descuento. MODA15 = 15 %. |
| **Hipótesis A** | El error depende del canal (la app calcula mal). |
| **Hipótesis B** | La versión 2.4.0 aplica el 15 % sobre subtotal + envío. |
| **Consultas** | 2A (pedidos con descuento distinto al esperado), 2B (errores por versión, canal y envío) y 2C (impacto). Ver abajo. |
| **Resultado** | 16 pedidos con MODA15 tienen el descuento mal. La diferencia es siempre $525, que es el 15 % de los $3.500 de envío. Fallan todos los pedidos de la versión 2.4.0 con envío (11 de 11 en app, 5 de 5 en web) y ninguno de la 2.3.1 ni de la 2.4.0 sin envío. |
| **Conclusión** | Se cae la hipótesis A: la web también falla. Queda en pie la B: en la 2.4.0, MODA15 descuenta sobre subtotal + envío. |
| **Suposición (no probada)** | Que la causa esté en el cálculo del descuento de la 2.4.0. La consulta muestra dónde y cuánto, no el código. |

## Evidencia

### 2A · Descuento guardado contra la regla → 16 filas

```sql
SELECT id, canal, version, subtotal, envio, descuento,
  ROUND(subtotal * 0.15) AS esperado,
  descuento - ROUND(subtotal * 0.15) AS diferencia
FROM pedidos
WHERE cupon = 'MODA15'
  AND descuento <> ROUND(subtotal * 0.15);
```

| id | canal | version | subtotal | envio | descuento | esperado | diferencia |
|---|---|---|---|---|---|---|---|
| 1074 | web | 2.4.0 | 38000 | 3500 | 6225 | 5700 | 525 |
| 1080 | web | 2.4.0 | 51500 | 3500 | 8250 | 7725 | 525 |
| 1082 | app | 2.4.0 | 27000 | 3500 | 4575 | 4050 | 525 |
| 1095 | app | 2.4.0 | 27000 | 3500 | 4575 | 4050 | 525 |
| 1096 | app | 2.4.0 | 31600 | 3500 | 5265 | 4740 | 525 |
| 1100 | app | 2.4.0 | 34000 | 3500 | 5625 | 5100 | 525 |
| 1101 | app | 2.4.0 | 29500 | 3500 | 4950 | 4425 | 525 |
| 1102 | app | 2.4.0 | 29500 | 3500 | 4950 | 4425 | 525 |
| 1122 | web | 2.4.0 | 40500 | 3500 | 6600 | 6075 | 525 |
| 1136 | app | 2.4.0 | 50000 | 3500 | 8025 | 7500 | 525 |
| 1138 | web | 2.4.0 | 41000 | 3500 | 6675 | 6150 | 525 |
| 1148 | app | 2.4.0 | 8500 | 3500 | 1800 | 1275 | 525 |
| 1154 | app | 2.4.0 | 24000 | 3500 | 4125 | 3600 | 525 |
| 1157 | app | 2.4.0 | 6500 | 3500 | 1500 | 975 | 525 |
| 1159 | web | 2.4.0 | 40300 | 3500 | 6570 | 6045 | 525 |
| 1171 | app | 2.4.0 | 9800 | 3500 | 1995 | 1470 | 525 |

### 2B · ¿Es el canal, la versión o el envío? → 8 filas

```sql
SELECT version, canal, envio > 0 AS con_envio,
  COUNT(*) AS pedidos,
  SUM(descuento <> ROUND(subtotal * 0.15)) AS con_error
FROM pedidos
WHERE cupon = 'MODA15'
GROUP BY version, canal, con_envio;
```

| version | canal | con_envio | pedidos | con_error |
|---|---|---|---|---|
| 2.3.1 | app | 0 | 3 | 0 |
| 2.3.1 | app | 1 | 6 | 0 |
| 2.3.1 | web | 0 | 2 | 0 |
| 2.3.1 | web | 1 | 7 | 0 |
| 2.4.0 | app | 0 | 8 | 0 |
| 2.4.0 | app | 1 | 11 | 11 |
| 2.4.0 | web | 0 | 2 | 0 |
| 2.4.0 | web | 1 | 5 | 5 |

### 2C · Impacto: cuánto se descontó de más, por estado

```sql
SELECT estado, COUNT(*) AS pedidos,
  SUM(descuento - ROUND(subtotal * 0.15)) AS descontado_de_mas
FROM pedidos
WHERE cupon = 'MODA15'
  AND descuento <> ROUND(subtotal * 0.15)
GROUP BY estado;
```

Resultado: PENDIENTE de correr en la página.

## Falta confirmar con el equipo

- Si el cálculo cambió en la 2.4.0 y en qué parte del código.
- Si otros cupones (CYBER20, BIENVENIDA10) tienen el mismo problema en la 2.4.0. No se consultó.
- Si se va a compensar a Finanzas o corregir los pedidos ya cobrados.
