# ENGINEERING REVIEW — NEXUS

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

Porque permite que el proyecto tenga una parte visual con ventanas y botones, en lugar de depender solamente de la consola. Todavía se pueden agregar más funciones para que el menú sea más completo.

**Estado:** Implementación parcial.

### 5. Integración de C# con SQL Server

**Ubicación:** `NexusPOO/Game/Data/ConexionBD.cs` y `NexusPOO/Game/Data/PartidaRepository.cs`.

**Código:**

```csharp
using var cn = ConexionBD.CrearConexion();
cn.Open();

using var tx = cn.BeginTransaction();

try
{
    int idPerfil = ObtenerOCrearPerfil(cn, tx, nombreJugador);
    int idMision = ObtenerMision(cn, tx, juego.MisionPrincipal.Titulo);

    // Se registra o actualiza la información de la partida
    // y se guardan los datos relacionados con el progreso.

    GuardarCadete(cn, tx, idPartida, juego.Cadete);
    GuardarInventario(cn, tx, idPartida, juego.Inventario);
    GuardarObjetivos(cn, tx, idPartida, juego.MisionPrincipal);

    tx.Commit();
    return idPartida;
}
catch
{
    tx.Rollback();
    throw;
}
```

**Explicación:**

En esta parte se utiliza ADO.NET para conectar el videojuego con SQL Server. El método abre una conexión con la base de datos e inicia una transacción para guardar la información de la partida.

También utiliza otros métodos para guardar los datos del cadete, el inventario y los objetivos de la misión. Si todas las operaciones se realizan correctamente, confirma los cambios con `Commit()`. Si ocurre algún error, utiliza `Rollback()` para revertir las operaciones.

La clase `PartidaRepository` también cuenta con los métodos `Listar()` y `Cargar()`, que permiten consultar las partidas guardadas y recuperar su información para continuar jugando.

**¿Por qué es importante?**

Porque permite conservar el progreso del jugador en la base de datos, evitando que toda la información de la partida se pierda al cerrar el juego. También permite recuperar datos como la energía del cadete, el inventario, las misiones, los enemigos y las zonas exploradas.

**Estado:** Implementado en el código. Queda pendiente completar las pruebas de guardado y recuperación desde la interfaz del juego.

---

## MISIÓN 02 — Database Assessment

### 1. Tablas de la base de datos

La base de datos `Nexus` está organizada en 15 tablas que permiten almacenar la información del jugador y el progreso de sus partidas.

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

La base de datos se crea manualmente. Para preparar su estructura se deben ejecutar los scripts SQL en este orden:

1. `01_Esquema_Base_Nexus.sql`
2. `02_Extensiones_Persistencia.sql`

El primer script prepara las tablas base y los datos iniciales. El segundo agrega las tablas y estructuras necesarias para las funciones adicionales de persistencia.

### 2. Matriz CRUD

La siguiente matriz muestra las operaciones que se encuentran implementadas en las clases de acceso a datos de NEXUS. También se indica cuando una operación no es necesaria para el funcionamiento actual de una tabla.

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| `PerfilJugador` | Implementado | Implementado | No necesario | No necesario |
| `Partida` | Implementado | Implementado | Implementado | Implementado |
| `EstadoCadete` | Implementado | Implementado | Implementado | No necesario |
| `InventarioPartida` | Implementado | Implementado | Mediante reemplazo | Implementado |
| `Objeto` | No necesario | Implementado | No necesario | No necesario |
| `Mision` | No necesario | Implementado | No necesario | No necesario |
| `ObjetivoMision` | No necesario | Implementado | No necesario | No necesario |
| `ProgresoObjetivo` | Implementado | Implementado | Implementado | No necesario |
| `Zona` | No necesario | Implementado | No necesario | No necesario |
| `ProgresoZona` | Implementado | Implementado | Implementado | No necesario |
| `EnemigoPartida` | Implementado | Implementado | Mediante reemplazo | Implementado |
| `EstadisticaPartida` | Implementado | Implementado | Implementado | No necesario |
| `Logro` | No necesario | Implementado | No necesario | No necesario |
| `LogroJugador` | Implementado | Implementado | No necesario | No necesario |
| `ConfiguracionJugador` | Implementado | Implementado | Implementado | No necesario |

**Nota:** La matriz se elaboró revisando los métodos existentes en `PartidaRepository.cs`. Que una operación esté implementada en el código no significa que ya se haya comprobado su funcionamiento desde la interfaz del juego. Esas pruebas todavía deben realizarse.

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

La clase `PartidaRepository` cuenta con métodos para guardar, listar, cargar y eliminar partidas.

El método `Guardar()` registra una partida nueva o actualiza una existente. El método `Listar()` permite consultar las partidas de un jugador y `Cargar()` recupera la información necesaria para reconstruir el estado del juego.

La base de datos cuenta con las tablas necesarias para almacenar el progreso del jugador, como el estado del cadete, el inventario, las misiones, los enemigos y las zonas exploradas.

Durante las pruebas anteriores se comprobó el almacenamiento de partidas directamente en SQL Server. Sin embargo, queda pendiente verificar desde el propio juego que se pueda guardar una partida, cerrar el programa y continuar desde el mismo punto sin perder el progreso.

### 5. Mejoras pendientes

- Comprobar el funcionamiento completo de la conexión entre el juego y SQL Server.
- Probar las operaciones de guardado, consulta, actualización y eliminación desde la interfaz.
- Terminar las pruebas de recuperación de partidas desde el juego.
- Comprobar que el inventario y los atributos del cadete se recuperen correctamente.
- Verificar que el progreso de misiones, enemigos y zonas se conserve.
- Mejorar el manejo de errores cuando falle la conexión con la base de datos.

---

## MISIÓN 03 — Solicitud de infraestructura

### 3.1. Componentes necesarios

Para ejecutar NEXUS se necesita una computadora que pueda ejecutar el videojuego y almacenar los datos de las partidas. Los principales componentes serían:

- **Computadora principal:** ejecuta el videojuego y puede alojar la base de datos.
- **Sistema operativo:** Windows 10 o Windows 11 de 64 bits.
- **Motor de base de datos:** Microsoft SQL Server, encargado de guardar los perfiles, estados de los personajes, inventarios y progreso de las partidas.
- **Aplicación:** videojuego desarrollado en C# con Windows Forms y .NET.
- **Herramienta de administración:** SQL Server Management Studio (SSMS), para crear, consultar y administrar la base de datos.
- **Conexión:** comunicación local entre el videojuego y SQL Server.

### 3.2. Sistema operativo y software

Se propone utilizar la siguiente configuración:

| Componente | Tecnología |
|---|---|
| Sistema operativo | Windows 10 o Windows 11 de 64 bits |
| Aplicación | C# y Windows Forms |
| Plataforma | .NET 10 para Windows |
| Base de datos | Microsoft SQL Server Express |
| Administración de BD | SQL Server Management Studio |
| Acceso a datos | Microsoft.Data.SqlClient |

Se propone SQL Server Express porque NEXUS es un proyecto de escritorio y su base de datos no necesita grandes recursos. Además, permite trabajar con SQL Server sin necesitar una edición empresarial.

La versión exacta de SQL Server deberá confirmarse al configurar el equipo donde se instalará el proyecto.

### 3.3. Recursos de hardware

Para ejecutar el videojuego y la base de datos en una misma computadora, se propone la siguiente configuración:

| Recurso | Capacidad propuesta |
|---|---|
| Procesador | 2 núcleos |
| Memoria RAM | 4 GB |
| Almacenamiento | 20 GB disponibles en SSD |
| Arquitectura | 64 bits |
| Red | Conexión local |

Esta configuración es una propuesta básica para un videojuego 2D de escritorio con una base de datos pequeña. Los recursos pueden aumentarse si el proyecto incorpora más contenido o funcionalidades.

### 3.4. Arquitectura de conexión

NEXUS utiliza C# para ejecutar la lógica del videojuego y SQL Server para almacenar la información de las partidas.

La comunicación funciona de la siguiente manera:

```text
        JUGADOR
           |
           v
     VIDEOJUEGO NEXUS
       C# / Windows Forms
           |
           v
     CAPA DE ACCESO A DATOS
       Microsoft.Data.SqlClient
           |
           v
       SQL SERVER
      Base de datos Nexus
           |
           v
    DATOS DE LAS PARTIDAS
    - Perfil del jugador
    - Estado del personaje
    - Inventario
    - Misiones y objetivos
    - Progreso de zonas
```

La aplicación se comunica con SQL Server mediante una cadena de conexión configurada en `ConexionBD.cs`. Esta clase centraliza la creación de conexiones que utiliza el repositorio de partidas.

### 3.5. Conectividad y acceso

Como NEXUS es una aplicación de escritorio para un solo jugador, inicialmente no necesita una conexión a Internet para comunicarse con la base de datos.

La conexión puede realizarse dentro de la misma computadora mediante una instancia local de SQL Server. Para ello se debe configurar correctamente la cadena de conexión en el proyecto.

Si en el futuro se desea instalar la base de datos en otro equipo, será necesario configurar la dirección IP del servidor, habilitar TCP/IP, permitir el puerto correspondiente en el firewall y actualizar la cadena de conexión.

También se deben utilizar permisos adecuados para evitar que cualquier usuario pueda modificar directamente los datos de las partidas.

### 3.6. Justificación de los recursos

Los recursos propuestos se eligieron considerando que NEXUS es un videojuego 2D y que su base de datos almacena principalmente información de jugadores, personajes, objetos, misiones y progreso.

- **Procesador de 2 núcleos:** suficiente como propuesta básica para ejecutar el videojuego y las operaciones de la base de datos.
- **4 GB de RAM:** permite trabajar con el juego y una base de datos pequeña, aunque un equipo con más memoria ofrecería un mejor rendimiento.
- **20 GB en SSD:** espacio propuesto para instalar el proyecto, sus recursos y almacenar la base de datos durante su desarrollo.
- **Windows de 64 bits:** es compatible con la plataforma de escritorio utilizada en el proyecto.
- **SQL Server Express:** permite administrar la información sin necesitar una infraestructura empresarial.

### 3.7. Seguridad y mantenimiento

Para proteger la información guardada por NEXUS se recomienda:

- Realizar copias de seguridad periódicas de la base de datos.
- Evitar compartir las credenciales de acceso a SQL Server.
- Controlar los permisos de los usuarios que acceden a la base de datos.
- Manejar los errores de conexión para evitar que el juego se cierre inesperadamente.
- Mantener separados los datos de configuración y la cadena de conexión.
- Probar la recuperación de partidas después de guardar los datos.

Estas medidas ayudarán a evitar la pérdida de progreso y a mantener la información de los jugadores en buen estado.

### 3.8. Estado actual y mejoras pendientes

Actualmente, el proyecto cuenta con una base de datos llamada `Nexus` y una estructura de 15 tablas destinada a almacenar la información del videojuego. También cuenta con clases de C# para conectar con SQL Server y gestionar las partidas guardadas.

Sin embargo, queda pendiente comprobar desde el equipo donde está instalada la base de datos que el videojuego pueda guardar y recuperar una partida correctamente desde su interfaz.

También queda pendiente verificar la configuración final de conexión para distribuir el videojuego en otro equipo sin depender de la computadora de desarrollo.
