# manual_test_case
Proyecto de testing manual de la funcionalidad Transferir Fondos (Transfer Funds) de ParaBank, una aplicación bancaria pública de demostración.

## ParaBank – Testing Manual: Transferir Fondos

Este proyecto muestra cómo planifico y diseño pruebas para una funcionalidad bancaria, con un enfoque basado en riesgos.

| Archivo | Descripción |
|:--:|:--:|
| [TEST_PLAN.md](https://github.com/MTRIPODI15/manual_test_case/blob/main/test_plan.md) | Plan de pruebas |
| [TEST_CASES.md](https://github.com/MTRIPODI15/manual_test_case/blob/main/test_plan.md) | Test Cases |
| [Bug_report_1.md](https://github.com/MTRIPODI15/manual_test_case/blob/main/Bug_report_1.md) | Reporte de bug |
| [Bug_report_2.md](https://github.com/MTRIPODI15/manual_test_case/blob/main/Bug_report_2.md) | Reporte de bug |
| [Bug_report_3.md](https://github.com/MTRIPODI15/manual_test_case/blob/main/Bug_report_3.md) | Reporte de bug |
| [Bug_report_4.md](https://github.com/MTRIPODI15/manual_test_case/blob/main/Bug_report_4.md) | Reporte de bug |

# ¿Por qué esta funcionalidad?
Las transferencias de fondos mueven dinero real. Un defecto en esta área puede causar:

- Pérdidas económicas para el cliente o el banco
- Saldos incorrectos y diferencias contables
- Daño reputacional y problemas regulatorios

Por este motivo, el diseño de las pruebas se enfoca en las reglas de negocio (saldo, cuentas, montos) y no solo en la interfaz de usuario.

## Enfoque

- 1 caso end-to-end que cubre el flujo de negocio principal: login, transferencia y verificación de saldos y movimientos de la cuenta.
- 4 casos funcionales que cubren validaciones de datos de entrada y reglas de negocio con escenarios negativos.

## Autor

Matias Tripodi – QA Manual | Analista Funcional – Banca y Fintech | Email: matiasrtripodi@gmail.com
