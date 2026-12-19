# Polimorfismo

El **polimorfismo** es la capacidad de que objetos de distintas clases respondan de manera diferente ante el **mismo mensaje** (misma firma de método), resolviendo en tiempo de ejecución (ligadura dinámica) qué implementación concreta debe ejecutarse. Esto permite escribir código genérico y desacoplado, eliminando cadenas rígidas de condicionales (`if/else` o `switch`) para decidir comportamientos según el tipo de objeto.

### Relación con los principios SOLID y Patrones de Diseño
* **Principios SOLID:** Es el motor práctico del **Principio Abierto/Cerrado (OCP)** y del **Principio de Inversión de Dependencias (DIP)**: al programar contra una interfaz común (`INotificador`), se pueden incorporar nuevos canales de comunicación sin modificar el código cliente (`ServicioNotificacion`). Asimismo, requiere respetar el **Principio de Sustitución de Liskov (LSP)** para que todas las implementaciones sean intercambiables sin errores.
* **Patrones de Diseño:** Sustenta directamente los patrones **Adapter** y **Strategy** implementados en este proyecto (`INotificador` para adaptar distintos proveedores de mensajería y `IAsignacionTurno` para intercambiar estrategias de asignación de turnos en tiempo de ejecución).

---

## Ejemplo en el proyecto

![Fragmento UML - Polimorfismo](img/uml-polimorfismo.png)

[Ver diagrama UML de Polimorfismo en detalle](img/uml-polimorfismo.png)

### Descripción y justificación técnica del diagrama
El diagrama muestra a **`ServicioNotificacion`** conectado por **agregación** (línea continua con diamante hueco) hacia la interfaz **`INotificador`**, la cual define el contrato `+ enviarNotificacion(destino, msg): void`. Las clases concretas **`NotificacionEmail`** y **`NotificacionSMS`** se vinculan a `INotificador` mediante relaciones de **realización / implementación** (línea punteada con triángulo hueco). Gracias a esta estructura, `ServicioNotificacion` delega el envío al contrato abstracto sin acoplarse a ningún canal concreto, permitiendo intercambiar el medio de envío dinámicamente o sumar nuevos canales (como WhatsApp) sin alterar el servicio.

---

## Ejemplo de Código

```java
public interface INotificador {
    void enviarNotificacion(String destino, String mensaje);
}

public class NotificacionEmail implements INotificador {
    private String servidorSMTP;

    public NotificacionEmail(String servidorSMTP) {
        this.servidorSMTP = servidorSMTP;
    }

    @Override
    public void enviarNotificacion(String destino, String mensaje) {
        System.out.println("[EMAIL via " + servidorSMTP + "] Para: " + destino + " | " + mensaje);
    }
}

public class NotificacionSMS implements INotificador {
    private String proveedorGateway;

    public NotificacionSMS(String proveedorGateway) {
        this.proveedorGateway = proveedorGateway;
    }

    @Override
    public void enviarNotificacion(String destino, String mensaje) {
        System.out.println("[SMS via " + proveedorGateway + "] Para: " + destino + " | " + mensaje);
    }
}

public class ServicioNotificacion {
    private INotificador canal;

    public ServicioNotificacion(INotificador canal) {
        this.canal = canal;
    }

    public void setCanal(INotificador canal) {
        this.canal = canal;
    }

    public void notificarTurno(String destino, String mensaje) {
        canal.enviarNotificacion(destino, mensaje);
    }
}
```

### Justificación técnica del código
En `ServicioNotificacion.notificarTurno()`, la llamada `canal.enviarNotificacion(destino, mensaje)` ejecuta una lógica diferente según si el objeto inyectado en tiempo de ejecución es una instancia de `NotificacionEmail` o de `NotificacionSMS`, sin utilizar estructuras condicionales para preguntar por el tipo concreto. Esto demuestra polimorfismo por redefinición de interfaz (*overriding*), garantizando extensibilidad (OCP) y bajo acoplamiento (DIP).
