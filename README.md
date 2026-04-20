# Digi-Dex API Web

Aplicación web interactiva que permite buscar información de Digimon en tiempo real consumiendo una API pública.
El usuario ingresa el nombre de un Digimon y la aplicación muestra su nombre e imagen correspondiente.

---

##  Características

*  Búsqueda dinámica de Digimon por nombre
*  Consumo de API externa (Digimon API)
*  Visualización de imagen del Digimon
*  Manejo de errores (Digimon no encontrado o campo vacío)
*  Interfaz sencilla y amigable

---

## Tecnologías utilizadas

* HTML5
* CSS3
* Fetch API

---

##  Estructura del proyecto

```
/proyecto
│── index.html
│── README.md
│── /images
│     └── (aquí van tus capturas)
```

---

##  ¿Cómo funciona?

1. El usuario ingresa el nombre de un Digimon (ej: `agumon`)
2. Se realiza una petición a la API:

   ```
   https://digi-api.com/api/v1/digimon/{nombre}
   ```
3. Se procesa la respuesta en formato JSON
4. Se muestra el nombre y la imagen en pantalla
5. Si hay un error, se muestra un mensaje al usuario

---

## Evidencias del funcionamiento

capturas del proyecto funcionando 

###  Interfaz general

![Evidencia 1](images/evidencia1.png)

###  Búsqueda exitosa 

![Evidencia 2](images/evidencia2.png)

###  Manejo de error (Digimon no encontrado)

![Evidencia 3](images/evidencia3.png)

---


## Autor

Proyecto desarrollado por Berti Luis y Herrera Camilo  como práctica de consumo de APIs.

---
