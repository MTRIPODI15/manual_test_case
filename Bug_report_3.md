# Reporte de Bug #3

| Campo | Valor |
|:--:|:--:|
| ID | BUG-03 |
| Título | Se permiten transferencias con montos negativos y con monto cero |
| Relacionado | TC-04 |
| Severidad | Crítica |
| Prioridad | Media |
| Entorno | Demo de ParaBank - 05/05/2026 |
| Reportado por | Matias Tripodi |

### Precondiciones

Contar con acceso a dos cuentas habilitadas para realizar transferencias.

### Pasos para reproducir

1. Iniciar sesión e ir a Transfer Funds.
2. Ingresar el primer valor de los datos de prueba.
3. Seleccionar la Cuenta A como origen y la Cuenta B como destino.
4. Hacer clic en Transfer.
5. Repetir los pasos 2 a 4 con cada valor.

### Resultado esperado

- Para cada valor, el sistema muestra un mensaje de validación.
- No se procesa ninguna transferencia y los saldos no cambian.

### Resultado obtenido

Resultado fallido. El sistema permite realizar transferencias con montos negativos y con monto cero.

### Impacto

Dinero, saldos, clientes y cumplimiento normativo.

### Evidencia

Capturas de pantalla:
1. [Evidencia TC_4_1](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_4_1.png)
2. [Evidencia TC_4_2](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_4_2.png)
