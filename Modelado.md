# 4. Modelado

## Diagrama de clases

Cancion
- Nombre : string
- Artista : string
- DuracionSegundos : int
+ ToString()

Usuario
- Nombre : string
- ListasReproduccion : Dictionary<string, List<Cancion>>
+ CrearListaReproduccion()
+ AgregarCancionALista()
+ MostrarListasReproduccion()

GestorCanciones
- CancionesDisponibles : List<Cancion>
+ AgregarCancion()
+ BuscarPorNombre()
+ QuickSort()

ServicioMusica
- Gestor : GestorCanciones
- Usuarios : List<Usuario>
+ RegistrarUsuario()
+ BuscarUsuario()