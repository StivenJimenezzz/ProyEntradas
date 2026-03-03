# Requerimientos del Sistema

## 1. Requerimientos Funcionales

### RF-01: Crear Evento
El sistema debe permitir al usuario crear un evento registrando la siguiente información:

- Nombre del evento
- Fecha del evento
- Hora del evento
- Lugar
- Patrocinador
- Número total de boletas
- Distribución de boletas por zona:

  - Zona A: 200 costo de boletas
  - Zona B: 100 costo de boletas
  - Zona C: 50 costo de boletas

---

### RF-02: Comprar Boletas

El sistema debe permitir al usuario comprar boletas para un evento ingresando:

- Nombre del evento
- Zona seleccionada (A, B o C)
- Número de boletas
- Método de pago:
  - Tarjeta de crédito
  - Tarjeta débito
  - PSE

Condiciones:

- El usuario puede comprar boletas de diferentes zonas.
- El máximo permitido por compra es de 10 boletas.
- Se debe registrar:
  - Nombre del comprador
  - Número de identificación (cédula)

Las boletas quedarán en estado **reservado** durante 24 horas.  
Si el pago no se reporta en ese tiempo, el sistema debe liberar automáticamente las boletas.  
(La configuración del tiempo se gestionará mediante un archivo de propiedades).

---

### RF-03: Reportar Pago

El sistema debe permitir al usuario reportar el pago de boletas reservadas ingresando:

- Número de identificación del comprador
- Número de comprobante de pago

El sistema debe:

- Verificar que el usuario exista.
- Validar que el valor pagado coincida con el valor de las boletas reservadas.
- Cambiar el estado de las boletas a **pagadas** si el pago es correcto.

---

### RF-04: Consultar Compras Realizadas

El sistema debe permitir al usuario visualizar el listado de sus compras, mostrando:

- Nombre del evento
- Número de boletas compradas
- Ubicaciones (Ejemplo: K11)
- Valor total
- Estado de la compra:
  - Reservada
  - Pagada
  - Cancelada por no pago
- Fecha del evento

Las compras deben mostrarse ordenadas por fecha, de la más reciente a la más antigua.

---

### RF-05: Listar Eventos Disponibles

El sistema debe mostrar la lista de eventos disponibles incluyendo:

- Nombre del evento
- Fecha del evento
- Boletas disponibles por zona (A, B y C)

Desde esta vista el usuario debe poder redirigirse al proceso de reserva de boletas.