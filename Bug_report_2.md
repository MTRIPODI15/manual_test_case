# Reporte de Bug #2

| Campo | Valor |
|:--:|:--:|
| ID | BUG-02 |
| Título | Mensaje incorrecto |
| Relacionado | TC-02 |
| Severidad | Trivial |
| Prioridad | Alta |
| Entorno | Demo de ParaBank - 05/05/2026 |
| Reportado por | Matias Tripodi |

### Precondiciones

Contar con acceso a dos cuentas habilitadas para realizar transferencias.

### Pasos para reproducir

1. Iniciar sesión e ir a Transfer Funds.
2. Dejar vacío el campo del monto. [Evidencia TC_3_1](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_3_1.png)
3. Seleccionar la Cuenta A como origen y la Cuenta B como destino.
4. Hacer clic en Transfer. [Evidencia TC_3_2](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_3_2.png)

### Resultado esperado

- Un mensaje de validación le pide al usuario que ingrese un monto.
- La transferencia no se procesa y los saldos no cambian.

### Resultado obtenido

Resultado fallido. La respuesta del sistema no es la esperada, aunque a nivel funcional impide pérdidas de dinero.

### Impacto

Clientes y
