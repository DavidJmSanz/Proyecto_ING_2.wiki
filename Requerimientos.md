### LISTADO DE REQUERIMIENTOS 

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
| Julian Mogollon | Saray Cardenas | -- | --/--/----|



| Nro. | Descripción |
|-|-|
|1.| El usuario desea registrarse en el sistema proporcionando nombre completo, correo electrónico y contraseña. Se espera que el sistema valide que el correo no esté previamente registrado y que la contraseña cumpla con criterios mínimos de seguridad. Después del registro exitoso, el sistema deberá mostrar un mensaje de confirmación y permitir el acceso al panel principal. |
|2.| El usuario desea iniciar sesión ingresando correo electrónico y contraseña. Se espera que el sistema valide las credenciales contra la base de datos y, en caso de ser correctas, redirija al panel principal. En caso contrario, deberá mostrar un mensaje indicando credenciales incorrectas. |
|3.| El usuario desea cerrar sesión desde el panel principal. Se espera que el sistema finalice la sesión activa y redirija a la pantalla de inicio de sesión. |
|4.| El usuario desea crear y editar su perfil de viajero indicando nacionalidad, país de residencia, presupuesto estimado de viaje, número máximo de escalas permitidas y duración máxima de viaje en horas. Se espera que el sistema almacene esta información y la utilice en futuras búsquedas y validaciones. |
|5.| El usuario desea buscar vuelos ingresando aeropuerto de origen, aeropuerto de destino, fecha de salida y número de pasajeros. Se espera que el sistema consulte una API externa de vuelos y muestre una lista de resultados que incluya: aerolínea, precio total, duración total del viaje, número de escalas y horarios de salida y llegada. |
|6.| El usuario desea aplicar filtros a los resultados de búsqueda. Se espera que el sistema permita filtrar por rango de precio, duración máxima, número máximo de escalas y aerolínea específica, actualizando la lista de resultados en pantalla. |
|7.| El usuario desea visualizar el detalle completo de un itinerario seleccionado. Se espera que el sistema muestre: aeropuertos de salida y llegada por cada tramo, horarios de cada tramo, tiempo de conexión entre vuelos, duración total del viaje, precio total y aerolíneas involucradas. |
|8.| El usuario desea que el sistema genere automáticamente tres planes de viaje a partir de los resultados obtenidos. Se espera que el sistema muestre claramente un Plan Económico (menor precio), un Plan Rápido (menor duración total) y un Plan Balanceado (combinación óptima entre precio y duración), indicando para cada uno el precio, duración y número de escalas. |
|9.| El usuario desea que el sistema valide los requisitos de entrada al país destino según su nacionalidad registrada en el perfil. Se espera que el sistema muestre información específica sobre si requiere visa, autorización electrónica u otros documentos obligatorios. |
|10.| El usuario desea que el sistema valide los requisitos de tránsito para los países donde existan escalas internacionales. Se espera que el sistema indique si se requiere visa de tránsito o si no existen restricciones. |
|11.| El usuario desea que el sistema clasifique cada plan generado como Elegible, Elegible con requisitos o No elegible, mostrando claramente la razón de la clasificación (por ejemplo: “requiere visa de tránsito”). |
|12.| El usuario desea guardar un itinerario o plan como favorito. Se espera que el sistema almacene la información asociada (origen, destino, fecha, precio y aerolínea principal) y la muestre en una sección llamada “Favoritos”. |
|13.| El usuario desea consultar el historial de búsquedas realizadas anteriormente. Se espera que el sistema muestre una lista con origen, destino, fecha de búsqueda y fecha de consulta realizada. |
|14.| El usuario desea crear una alerta de precio para una ruta específica indicando un valor objetivo. Se espera que el sistema registre la alerta y muestre el estado actual del precio comparado con el valor objetivo. |
|15.| El usuario desea crear una reserva simulada a partir de un plan seleccionado. Se espera que el sistema registre la reserva con un identificador único, fecha de creación, estado (pendiente, confirmada o cancelada) y detalle del itinerario asociado. |