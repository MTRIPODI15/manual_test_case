# Reporte de Bug #4

| Campo | Valor |
|:--:|:--:|
| ID | BUG-04 |
| Título | Se permite transferir a la misma cuenta de origen |
| Relacionado | TC-05 |
| Severidad | Mayor |
| Prioridad | Media |
| Entorno | Demo de ParaBank - 05/05/2026 |
| Reportado por | Matias Tripodi |

### Precondiciones

Contar con acceso a dos cuentas habilitadas para realizar transferencias.

### Pasos para reproducir

1. Iniciar sesión y anotar el saldo de la Cuenta A.
2. Ir a Transfer Funds.
3. Ingresar el monto 100.00.
4. Seleccionar la Cuenta A tanto en "From account" como en "To account". [Evidencia TC_5_1](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_5_1.png)
5. Hacer clic en Transfer.

### Resultado esperado

- El sistema rechaza la operación con un mensaje que indica que el origen y el destino deben ser distintos.
- El saldo de la Cuenta A no cambia y no se agregan movimientos.

### Resultado obtenido

Resultado fallido. El sistema permitió realizar una transferencia con la misma cuenta como origen y destino.

### Impacto

Clientes y cumplimiento normativo.

### Evidencia

Capturas de pantalla:
1. [Evidencia TC_5_1](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_5_1.png)
