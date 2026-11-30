## MISIÓN 01 — Technical Assessment

### 1. Lógica de programación

**Ubicación:** `NexusPOO/Program.cs`, método `PerderEnergiaNoLetal()`.

**Código:**
```csharp
public double PerderEnergiaNoLetal(double cantidad)
{
    double perdida = cantidad;

    if (perdida > Energia - 1) perdida = Energia - 1;
    if (perdida < 0) perdida = 0;

    Energia = Energia - perdida;
    return perdida;
}
```

**Explicación:**

Este método se encarga de quitarle energía al cadete cuando recibe una pérdida que no debería eliminarlo. Primero revisa cuánta energía tiene y después comprueba que la cantidad que se va a restar no sea demasiado grande ni negativa.

**¿Por qué es importante?**

Porque permite controlar la energía del personaje y evita que pierda toda su energía por una penalización que debería ser no letal.

### 2. Arreglos y colecciones

**Ubicación:** `NexusPOO/Program.cs`, clase `Inventario`.

**Código:**
```csharp
public const int Capacidad = 8;
private List<Objeto> objetos = new List<Objeto>();

public bool Agregar(Objeto objeto)
{
    if (objeto == null || EstaLleno) return false;

    objetos.Add(objeto);
    return true;
}
```

**Explicación:**

En esta parte se utiliza una lista llamada `objetos`, donde se guardan los objetos que el jugador va encontrando durante la partida. También se establece que el inventario puede guardar como máximo 8 objetos. Antes de agregar uno nuevo, el programa revisa que no sea nulo y que todavía haya espacio.

**¿Por qué es importante?**

Porque permite organizar los objetos que consigue el jugador y controlar el espacio disponible en su inventario.

### 3. Programación orientada a objetos

**Ubicación:** `NexusPOO/Program.cs`, clase `Personaje`.

**Código:**
```csharp
public abstract class Personaje
{
    public string Nombre { get; protected set; }
    public double Energia { get; protected set; }
    public double EnergiaMaxima { get; protected set; }

    public bool EstaVivo { get { return Energia > 0; } }

    public virtual double RecibirDano(double cantidad)
    {
        if (cantidad < 0) cantidad = 0;

        double antes = Energia;
        Energia = Energia - cantidad;

        if (Energia < 0) Energia = 0;

        return antes - Energia;
    }

    public abstract void MostrarFicha();
}
```

**Explicación:**

Esta clase sirve como base para los personajes del juego. Aquí se guardan datos como el nombre y la energía, además de tener un método para recibir daño. Otras clases de personajes pueden utilizar estas características y agregar sus propias funciones.

**¿Por qué es importante?**

Porque ayuda a mantener el código organizado y permite reutilizar características sin tener que programarlas desde cero para cada personaje.

### 4. Windows Forms y eventos

**Ubicación:** `NexusPOO/Forms/MenuPrincipal.cs`, clase `MenuPrincipal`.

**Código:**
```csharp
public partial class MenuPrincipal : Form
{
    public MenuPrincipal()
    {
        InitializeComponent();
    }

    private void btnIniciar_Click(object sender, EventArgs e)
    {
        this.Close();
    }
}
```

**Explicación:**

Esta clase crea la ventana del menú principal de NEXUS. También tiene un evento que se ejecuta cuando el jugador presiona el botón de iniciar. Actualmente, al presionarlo, la ventana se cierra.

**¿Por qué es importante?**

---

## MISIÓN 02 — Database Assessment

### 1. Tablas de la base de datos

La base de datos `Nexus` está organizada en 14 tablas que permiten almacenar la información del jugador y el progreso de sus partidas.

| Tabla | Función |
|---|---|
| `PerfilJugador` | Guarda los datos del jugador. |
| `Partida` | Almacena las partidas y su estado. |
| `EstadoCadete` | Guarda los atributos del cadete, como energía y estabilidad. |
| `InventarioPartida` | Almacena los objetos que tiene el jugador en una partida. |
| `Objeto` | Contiene los objetos disponibles en el juego. |
| `Mision` | Guarda las misiones del juego. |
| `ObjetivoMision` | Contiene los objetivos de cada misión. |
| `ProgresoObjetivo` | Registra el avance de los objetivos. |
| `Zona` | Almacena las zonas disponibles para explorar. |
| `ProgresoZona` | Guarda el avance del jugador en las zonas. |
| `EnemigoPartida` | Registra los enemigos relacionados con una partida. |
| `EstadisticaPartida` | Almacena estadísticas de cada partida. |
| `Logro` | Contiene los logros disponibles. |
| `LogroJugador` | Registra los logros obtenidos por el jugador. |
| `ConfiguracionJugador` | Guarda las preferencias del jugador. |

### 2. Matriz CRUD

La siguiente matriz indica las operaciones que necesita cada tabla según su función dentro del juego. La implementación de estas operaciones desde C# queda pendiente de comprobar con el proyecto en el equipo donde se encuentra la base de datos.

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| PerfilJugador | Pendiente | Pendiente | Pendiente | No necesario |
| Partida | Verificado en SQL | Verificado en SQL | Verificado en SQL | No necesario |
| EstadoCadete | Pendiente | Pendiente | Pendiente | No necesario |
| InventarioPartida | Pendiente | Pendiente | Pendiente | Pendiente |
| Objeto | Pendiente | Pendiente | No necesario | No necesario |
| Mision | Pendiente | Pendiente | No necesario | No necesario |
| ObjetivoMision | Pendiente | Pendiente | No necesario | No necesario |
| ProgresoObjetivo | Pendiente | Pendiente | Pendiente | No necesario |
| Zona | Pendiente | Pendiente | No necesario | No necesario |
| ProgresoZona | Pendiente | Pendiente | Pendiente | No necesario |
| EnemigoPartida | Pendiente | Pendiente | Pendiente | No necesario |
| EstadisticaPartida | Pendiente | Pendiente | Pendiente | No necesario |
| Logro | Pendiente | Pendiente | No necesario | No necesario |
| LogroJugador | Pendiente | Pendiente | No necesario | No necesario |
| ConfiguracionJugador | Pendiente | Pendiente | Pendiente | No necesario |

**Nota:** En `Partida` se verificó el registro y la consulta de partidas directamente en SQL Server. También se comprobó la modificación del estado de una partida. Esto no significa que ya esté comprobado el guardado y la recuperación desde la interfaz del juego.

### 3. Pruebas realizadas

Se realizaron pruebas en SQL Server utilizando la base de datos `Nexus`.

Entre las pruebas realizadas se encuentran:

- Registro de un perfil de jugador de prueba llamado `JugadorPrueba`.
- Registro de una partida con estado `EN_CURSO`.
- Consulta de los registros almacenados en la tabla `Partida`.
- Comprobación de una partida con estado `PAUSADA`.
- Verificación de valores guardados del cadete, como energía, estabilidad y otros atributos.

Estas pruebas permitieron comprobar que la base de datos puede almacenar información de las partidas y conservar sus estados.

### 4. Guardado y continuación de una partida

La base de datos cuenta con las tablas necesarias para almacenar el progreso del jugador, como el estado del cadete, el inventario, las misiones y las zonas exploradas.

Durante las pruebas se comprobó el almacenamiento de partidas en SQL Server. Sin embargo, queda pendiente verificar desde el propio juego que se pueda guardar una partida, cerrar el programa y continuar desde el mismo punto sin perder el progreso.

Esta comprobación se realizará cuando tenga acceso al equipo donde está el proyecto y la base de datos.

### 5. Mejoras pendientes

- Comprobar la conexión entre el juego y SQL Server.
- Verificar las operaciones CRUD desde las clases de C#.
- Terminar las pruebas de guardado y recuperación de partidas desde el juego.
- Comprobar que el inventario y los atributos del cadete se recuperen correctamente.
- Verificar que el progreso de misiones y zonas se conserve.
- Mejorar el manejo de errores cuando falle la conexión con la base de datos.

Porque permite que el proyecto tenga una parte visual con ventanas y botones, en lugar de depender solamente de la consola. Todavía se pueden agregar más funciones para que el menú sea más completo.

**Estado:** Implementación parcial.x
