## Reunion 19 de septiembre

Los compañeros más experimentados, Ignacio y Leonardo, nos brindaron orientación sobre la metodología de trabajo necesaria para garantizar que el proyecto se desarrolle de manera ordenada, conforme a las especificaciones requeridas, y para unificar criterios.


FLUJO DE TRABAJO EN GIT

https://excalidraw.com/#room=dd38c33aceebdcf08d9b,ATu1AbomqTswD-mU0GO8Lw



 Flujo de Trabajo con Ramas Main y Feature

En este proyecto, utilizaremos dos ramas principales: `main` y `feature`. La rama `main` contendrá los cambios estables que están listos para ser desplegados en producción, mientras que la rama `feature` servirá como nuestra rama de desarrollo activa y contendrá los cambios más recientes en desarrollo.

 Ramas Principales:

- `main`: Esta rama es la principal de desarrollo y contiene los cambios estables listos para producción.
   
- `feature`: Esta rama es nuestra rama de desarrollo activa y contiene los cambios más recientes en desarrollo.

 Flujo de Trabajo:

 Creación de Ramas de Características:

   - Cada miembro del equipo debe crear una nueva rama para cada tarea o característica que esté desarrollando a partir de la rama `feature`.

   - El nombre de la rama de características debe ser descriptivo y puede seguir el formato: `feature/nombre-de-la-característica`.

   # Crear una nueva rama de características
   git checkout -b feature/nombre-de-la-característica


1 Desarrollo en Ramas de Características:

Realizar cambios y commits en la rama de características correspondiente.

Mantener las ramas de características actualizadas con los cambios regulares de main si es necesario.

2 Solicitudes de Extracción (PRs):

Cuando una característica o tarea esté lista para ser revisada, crear una solicitud de extracción (PR) desde la rama de características hacia la rama feature.

3 Fusión en Rama Feature:

Después de que se haya aprobado una PR, realizar la fusión en la rama feature.


# Asegurarse de estar en la rama feature
git checkout feature

# Realizar la fusión de la PR en la rama feature
git merge feature/nombre-de-la-característica

4 Fusión en Rama Main:

Cuando la rama feature esté lista para la producción, fusionarla en la rama main.

La rama main debe estar siempre en un estado estable y funcional antes de la fusión.

# Asegurarse de estar en la rama main
git checkout main

# Realizar la fusión de la rama feature en main
git merge feature

# Actualizar la rama main en el repositorio remoto
git push origin main

5 Eliminación de Ramas de Características:

Después de que se haya fusionado una rama de características en main, eliminar la rama de características tanto localmente como en el repositorio remoto.
bash
Copy code
# Eliminar la rama local
git branch -d feature/nombre-de-la-característica

# Eliminar la rama remota
git push origin --delete feature/nombre-de-la-característica


Observaciones:
Mantener un flujo de trabajo organizado y seguir estas pautas para la colaboración en equipo.

La rama main debe contener siempre código estable y listo para producción.

Los cambios en la rama main deben realizarse después de una fusión exitosa desde feature.


NOMBRES PARA TRABAJAR EN EL PROYECTO PARA QUE TODOS LO HAGAN DE LA MISMA MANERA:


Variables: Deben ser lo más descriptivas posibles y en inglés. 
EJ: String password, int age, 



Nombres para cada uno de los componentes.
EJ: EditText et_name; ImageView iv_welcome


Nombre para los métodos
EJ: initView() {}
addToCartBtn()S
