# Reporte de Bug #1

| Campo | Valor |
|:--:|:--:|
| ID | BUG-01 |
| Título | Pérdida financiera por permitir una transferencia que supera el saldo de la cuenta |
| Relacionado | TC-02 |
| Severidad | Crítica |
| Prioridad | Alta |
| Entorno | Demo de ParaBank - 05/05/2026 |
| Reportado por | Richard Tripodi |

### Precondiciones

Contar con acceso a dos cuentas activas y con saldo en al menos una de ellas para poder realizar una transferencia.

### Pasos para reproducir

1. Iniciar sesión y anotar el saldo de la Cuenta A. [Evidencia TC_2_1](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_2_1.png)
2. Ir a Transfer Funds.
3. Ingresar un monto 1.00 mayor que el saldo de la Cuenta A. [Evidencia TC_2_2](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_2_2.png)
4. Seleccionar la Cuenta A como origen y la Cuenta B como destino.
5. Hacer clic en Transfer. [Evidencia TC_2_3](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_2_3.png)

### Resultado esperado

- La transferencia se rechaza con un mensaje claro de fondos insuficientes.
- Los saldos de la Cuenta A y de la Cuenta B no cambian.
- No aparecen movimientos nuevos en ninguna de las dos cuentas.

### Resultado obtenido

Resultado fallido. Se evidenció que el sistema permitió realizar la transferencia aun sin fondos suficientes: procesó el débito y el crédito sin tener en cuenta el límite del saldo. Una posible causa es que la cuenta tenga habilitado un giro en descubierto (sobregiro sin respaldo de fondos), pero esto debe verificarse.

### Impacto

Dinero, saldos, clientes y cumplimiento normativo.

### Evidencia

Capturas de pantalla:
1. [Evidencia TC_2_1](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_2_1.png)
2. [Evidencia TC_2_2](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_2_2.png)
3. [Evidencia TC_2_3](https://github.com/MTRIPODI15/manual_test_case/blob/main/images/TC_2_3.png)
