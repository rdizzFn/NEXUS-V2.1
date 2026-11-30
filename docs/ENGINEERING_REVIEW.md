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

**Estado:** Implementación parcial.x
