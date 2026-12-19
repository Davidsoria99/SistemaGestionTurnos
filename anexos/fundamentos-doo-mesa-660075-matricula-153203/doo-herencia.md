# Herencia

La **herencia** (o generalización/especialización) es el mecanismo mediante el cual una subclase adquiere atributos y comportamientos definidos en una superclase, estableciendo una relación semántica del tipo **"es un"**. Permite centralizar la lógica común en una clase base, evitar la duplicación de código y extender comportamientos específicos en cada clase especializada.

### Relación con los principios SOLID y Patrones de Diseño
* **Principios SOLID:** Se relaciona estrechamente con el **Principio de Sustitución de Liskov (LSP)**, el cual garantiza que toda subclase (`Paciente`, `Medico`, `Recepcionista`) pueda sustituir a su superclase (`Usuario`) sin alterar el comportamiento esperado del sistema ni lanzar excepciones inesperadas; también apoya al **Principio Abierto/Cerrado (OCP)** al permitir agregar nuevos tipos de usuarios sin modificar la clase base.
* **Patrones de Diseño:** Sirve como base estructural para jerarquías extensibles en patrones de creación y comportamiento, permitiendo reutilizar estado y lógica compartida en superclases abstractas mientras las subclases concretan los detalles particulares.

---

## Ejemplo en el proyecto

![Fragmento UML - Herencia](img/uml-herencia.png)

[Ver diagrama UML de Herencia en detalle](img/uml-herencia.png)

### Descripción y justificación técnica del diagrama
El diagrama representa una relación de **generalización** (línea continua con punta de triángulo hueco) desde las clases concretas **`Paciente`**, **`Medico`** y **`Recepcionista`** hacia la clase abstracta **`Usuario`**. Como en el centro de salud no existe un usuario genérico sin rol, `Usuario` se define como `«abstract»`, concentrando los atributos protegidos (`# idUsuario`, `# nombre`, `# email`, `# telefono`), el método concreto `validarCredenciales()` y el método abstracto `obtenerRol()`. Cada subclase hereda esa base común y añade únicamente sus datos y operaciones propios (`dni` y `obraSocial` en `Paciente`; `matricula` y `especialidad` en `Medico`; `legajo` en `Recepcionista`).

---

## Ejemplo de Código

```java
public abstract class Usuario {
    protected int idUsuario;
    protected String nombre;
    protected String email;
    protected String telefono;
    private String passwordHash;

    public Usuario(int idUsuario, String nombre, String email, String telefono, String passwordHash) {
        this.idUsuario = idUsuario;
        this.nombre = nombre;
        this.email = email;
        this.telefono = telefono;
        this.passwordHash = passwordHash;
    }

    public boolean validarCredenciales(String pass) {
        return this.passwordHash.equals(pass);
    }

    public abstract String obtenerRol();
}

public class Paciente extends Usuario {
    private String dni;
    private String obraSocial;

    public Paciente(int idUsuario, String nombre, String email, String telefono, String passwordHash, String dni, String obraSocial) {
        super(idUsuario, nombre, email, telefono, passwordHash);
        this.dni = dni;
        this.obraSocial = obraSocial;
    }

    public void solicitarTurno() {
        System.out.println("Turno solicitado por el paciente " + nombre + " (DNI: " + dni + ").");
    }

    @Override
    public String obtenerRol() {
        return "PACIENTE";
    }
}

public class Medico extends Usuario {
    private String matricula;
    private String especialidad;

    public Medico(int idUsuario, String nombre, String email, String telefono, String passwordHash, String matricula, String especialidad) {
        super(idUsuario, nombre, email, telefono, passwordHash);
        this.matricula = matricula;
        this.especialidad = especialidad;
    }

    public void consultarAgenda() {
        System.out.println("Consultando agenda del Dr./Dra. " + nombre + " - " + especialidad);
    }

    @Override
    public String obtenerRol() {
        return "MEDICO";
    }
}
```

### Justificación técnica del código
Mediante `extends Usuario`, tanto `Paciente` como `Medico` reutilizan los atributos de identidad y el método `validarCredenciales()` invocando al constructor padre con `super(...)`, eliminando código repetido. Al declarar `Usuario` como `abstract`, se evita instanciar usuarios sin rol definido y se obliga a cada subclase a implementar `obtenerRol()`, cumpliendo con LSP porque cualquier instancia hija puede tratarse de forma segura como un `Usuario`.
