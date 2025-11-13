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

<img width="1282" height="503" alt="image" src="https://github.com/user-attachments/assets/da1c470f-d485-454c-b024-76c16b445e9f" />
