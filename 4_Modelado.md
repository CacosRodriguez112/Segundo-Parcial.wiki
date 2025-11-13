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

<img width="1055" height="659" alt="image" src="https://github.com/user-attachments/assets/ae635b50-5af5-4d69-a8e7-d51205aed3e6" />
