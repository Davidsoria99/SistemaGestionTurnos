# Encapsulamiento

El **encapsulamiento** es el mecanismo que agrupa los datos (atributos) y los métodos que los manipulan dentro de una misma clase, ocultando el estado interno del objeto como una barrera protectora (`private`). El acceso o modificación de dicho estado solo se permite a través de métodos públicos controlados (accesores y operaciones de negocio) que validan las reglas e invariantes antes de aplicar cualquier cambio.

### Relación con los principios SOLID y Patrones de Diseño
* **Principios SOLID:** Refuerza el **Principio de Responsabilidad Única (SRP)** porque cada clase protege y gestiona su propia integridad sin delegar validaciones a módulos externos, y favorece el **Principio Abierto/Cerrado (OCP)** al permitir modificar la representación interna de los datos sin afectar a las clases clientes que consumen sus métodos públicos.
* **Patrones de Diseño:** Es esencial en el patrón **Singleton** aplicado en este proyecto (`GestorBaseDeDatos`), donde el constructor y la instancia única se declaran `private` para impedir la creación descontrolada de conexiones y centralizar el acceso mediante un único método controlado `getInstancia()`.

---

## Ejemplo en el proyecto

![Fragmento UML - Encapsulamiento](img/uml-encapsulamiento.png)

[Ver diagrama UML de Encapsulamiento en detalle](img/uml-encapsulamiento.png)

### Descripción y justificación técnica del diagrama
El fragmento muestra las clases **`Turno`** (`0..*`) y **`Agenda`** (`1`). En `Turno`, todos los atributos (`- idTurno`, `- fechaHora`, `- estado`) están marcados como privados (`-`). De manera deliberada, **no** se exponen métodos mutadores libres como `setIdTurno()` ni `setEstado()`, ya que un identificador único no debe sobrescribirse y el estado del turno no puede cambiarse arbitrariamente. Las transiciones se canalizan exclusivamente mediante `confirmar()` y `cancelar(motivo)`. De igual forma, `Agenda` oculta su lista `- horariosOcupados` y obliga a operar a través de `verificarDisponibilidad()`, `ocuparHorario()` y `liberarHorario()`, evitando inconsistencias o solapamientos de citas.

---

## Ejemplo de Código

```java
import java.time.LocalDateTime;

public class Turno {
    private final int idTurno;
    private LocalDateTime fechaHora;
    private String estado;

    public Turno(int idTurno, LocalDateTime fechaHora) {
        if (fechaHora.isBefore(LocalDateTime.now())) {
            throw new IllegalArgumentException("No se puede crear un turno en una fecha pasada.");
        }
        this.idTurno = idTurno;
        this.fechaHora = fechaHora;
        this.estado = "PENDIENTE";
    }

    public int getIdTurno() {
        return idTurno;
    }

    public LocalDateTime getFechaHora() {
        return fechaHora;
    }

    public String getEstado() {
        return estado;
    }

    public void confirmar() {
        if (!"PENDIENTE".equals(this.estado)) {
            throw new IllegalStateException("Solo se pueden confirmar turnos en estado PENDIENTE.");
        }
        this.estado = "CONFIRMADO";
    }

    public void cancelar(String motivo) {
        if (LocalDateTime.now().isAfter(this.fechaHora)) {
            throw new IllegalStateException("No es posible cancelar un turno cuya fecha ya transcurrió.");
        }
        if (motivo == null || motivo.isBlank()) {
            throw new IllegalArgumentException("Debe indicar un motivo para registrar la cancelación.");
        }
        this.estado = "CANCELADO";
    }
}
```

### Justificación técnica del código
El encapsulamiento no se limita a declarar atributos como `private`: se garantiza impidiendo modificaciones inválidas. `idTurno` es `final` y solo cuenta con `getIdTurno()`, asegurando su inmutabilidad. El atributo `estado` únicamente cambia mediante `confirmar()` y `cancelar(motivo)`, que validan las reglas de negocio (estado previo, fecha futura y motivo obligatorio). Así, ningún módulo externo puede dejar un objeto `Turno` en un estado corrupto.
