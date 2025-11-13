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

<img width="1491" height="1047" alt="image" src="https://github.com/user-attachments/assets/ddad4c64-4b14-42a9-aee1-f5457b97dfb2" />
