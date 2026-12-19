# Abstracción

La **abstracción** consiste en identificar y modelar únicamente las características (atributos) y comportamientos (métodos) esenciales de una entidad para el dominio del problema, filtrando y ocultando los detalles irrelevantes o de implementación interna. En el Diseño Orientado a Objetos permite reducir la complejidad del sistema, trabajar sobre modelos mentales claros y construir clases cohesivas que representan con precisión el negocio.

### Relación con los principios SOLID y Patrones de Diseño
* **Principios SOLID:** Se vincula directamente con el **Principio de Responsabilidad Única (SRP)**, ya que abstraer solo lo pertinente al dominio evita sobrecargar una clase con responsabilidades ajenas; con el **Principio de Segregación de Interfaces (ISP)**, al definir contratos abstractos pequeños y específicos; y con el **Principio de Inversión de Dependencias (DIP)**, que exige depender de abstracciones en lugar de implementaciones concretas.
* **Patrones de Diseño:** Es la base de patrones como **Strategy** y **Adapter** (aplicados en este proyecto), donde los módulos de alto nivel interactúan con una abstracción (`IAsignacionTurno` o `INotificador`) sin conocer los detalles internos de cada algoritmo o librería externa.

---

## Ejemplo en el proyecto

![Fragmento UML - Abstracción](img/uml-abstraccion.png)

[Ver diagrama UML de Abstracción en detalle](img/uml-abstraccion.png)

### Descripción y justificación técnica del diagrama
El fragmento muestra la asociación entre **`Medico`** (`1`) y **`Turno`** (`0..*`). Para modelar a un profesional de la salud dentro del centro médico, se abstrajeron exclusivamente los datos y operaciones necesarios para gestionar citas: `matricula`, `especialidad`, `horariosDisponibles`, `consultarDisponibilidad()` y `asignarTurno()`. Datos reales de la persona pero irrelevantes para el sistema (como hobbies, grupo sanguíneo o vehículo particular) quedan fuera del modelo. Lo mismo ocurre con `Turno`, que abstrae una cita médica mediante `idTurno`, `fechaHora`, `estado` y las operaciones de ciclo de vida `confirmar()` y `cancelar()`. Esta selección garantiza alta cohesión y evita acoplamiento innecesario con información ajena al dominio.

---

## Ejemplo de Código

```java
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class Medico {
    private String matricula;
    private String especialidad;
    private List<LocalDateTime> horariosDisponibles;
    private List<Turno> turnosAsignados;

    public Medico(String matricula, String especialidad, List<LocalDateTime> horariosDisponibles) {
        this.matricula = matricula;
        this.especialidad = especialidad;
        this.horariosDisponibles = new ArrayList<>(horariosDisponibles);
        this.turnosAsignados = new ArrayList<>();
    }

    public boolean consultarDisponibilidad(LocalDateTime fecha) {
        return horariosDisponibles.contains(fecha);
    }

    public void asignarTurno(Turno turno) {
        if (!consultarDisponibilidad(turno.getFechaHora())) {
            throw new IllegalStateException("El médico no tiene disponibilidad en el horario solicitado.");
        }
        horariosDisponibles.remove(turno.getFechaHora());
        turnosAsignados.add(turno);
    }
}

```

### Justificación técnica del código
La clase `Medico` materializa la abstracción al encapsular únicamente la información indispensable para la asignación de citas y exponer operaciones de alto nivel como `consultarDisponibilidad(fecha)` y `asignarTurno(turno)`. Quien invoca estos métodos no necesita conocer cómo se almacenan internamente las listas ni cómo se actualiza la colección de horarios disponibles: interactúa únicamente con una representación simplificada y fiel al problema de negocio.
