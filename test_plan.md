# Plan de Pruebas – Transferir Fondos

### 1. Objetivo

Verificar que un cliente registrado pueda transferir dinero entre sus propias cuentas, y que el sistema aplique correctamente las reglas de negocio: montos válidos, saldo disponible y actualización correcta de los saldos y de los movimientos de las cuentas.

### 2. Alcance

- Página Transfer Funds (Transferir Fondos)
- Accounts Overview (Resumen de Cuentas), para verificar saldos
- Account Activity (Movimientos de la Cuenta), para verificar débitos y créditos

### 3. Enfoque de pruebas

Testing basado en riesgos. Los casos se priorizan según el impacto en el negocio:

| Prioridad | Criterio |
|:--:|:--:|
| Alta | Una falla puede generar saldos incorrectos o pérdida de dinero |
| Media | Una falla permite datos inválidos, pero no mueve dinero |
| Baja | Problemas estéticos o de usabilidad |

Tipos de prueba:

- **End-to-end:** el flujo de negocio completo, desde el login hasta la verificación de saldos y movimientos.
- **Funcional – positiva:** datos de entrada válidos producen el resultado esperado.
- **Funcional – negativa:** datos de entrada inválidos u operaciones no permitidas son rechazados.

### 4. Riesgos

| Riesgo | Impacto | Mitigación |
|:--:|:--:|:--:|
| Se permite una transferencia sin saldo suficiente | Alto – saldo negativo, pérdida económica | TC-02 |
| Se aplica el débito pero no el crédito (o al revés) | Alto – diferencia contable | TC-01 (verifica ambas cuentas) |
| Se aceptan montos inválidos (vacío, negativo, texto) | Medio – corrupción de datos | TC-03, TC-04 |
| Una transferencia a la misma cuenta genera movimientos ficticios | Medio – historial de movimientos incorrecto | TC-05 |
| La base de datos de la demo se reinicia durante las pruebas | Bajo – pérdida de datos de prueba | Crear los datos de prueba al inicio de cada sesión |

### 5. Entorno de pruebas

- **Aplicación:** demo pública de ParaBank – https://parabank.parasoft.com
- **Navegador:** Google Chrome
- **Datos de prueba:** un usuario nuevo creado con la opción Register, con al menos dos cuentas (la segunda creada con "Open New Account")

**Nota:** la base de datos de la demo puede reiniciarse en cualquier momento, por lo que los datos de prueba deben crearse antes de cada ejecución.

### 6. Criterios de entrada

- La aplicación está disponible
- Existe un usuario de prueba con al menos dos cuentas con saldos conocidos

### 7. Criterios de salida

- Se ejecutó el 100% de los casos de prueba
- Todos los defectos de prioridad Alta están reportados con evidencia
- Los resultados de la ejecución están documentados en TEST_CASES.md

### 8. Severidad de defectos

| Severidad | Descripción |
|:--:|:--:|
| Crítica | Saldos incorrectos – se pierde o se genera dinero |
| Mayor | No se aplica una regla de negocio, pero no se mueve dinero |
| Menor | Mensaje incorrecto, o existe una alternativa para la validación |
| Trivial | Problema estético |

### 9. Entregables

- Plan de pruebas (este documento)
- Casos de prueba con los resultados de ejecución
- Reportes de los defectos encontrados

## Autor

Matias Tripodi – QA Manual | Analista Funcional – Banca y Fintech | Email: matiasrtripodi@gmail.com
