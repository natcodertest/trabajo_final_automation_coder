# trabajo_final_automation_coder
ROI estimado
Proceso manual: hoy una recepcionista atiende por chat y teléfono los pedidos de turno: consulta la agenda, verifica que el horario esté libre, anota el turno y confirma al cliente.
Situación actual (estimada):
Frecuencia: 30 pedidos por día, 26 días al mes, es decir 780 pedidos mensuales.
Tiempo por pedido: 5 minutos.
Total: 2,5 horas diarias, o 65 horas al mes.
Costo, a $20.000 por hora: $1.300.000 por mes.
Con el sistema automatizado:
El bot resuelve de forma autónoma el 80 % de los pedidos (agendar, informar un turno existente o derivar). El resto lo atiende una persona.
Horas ahorradas: 52 por mes, que equivalen a $1.040.000.
Costo mensual estimado (plan de n8n y uso del modelo): $60.000.
Inversión inicial: 20 horas de armado, que equivalen a $400.000, una sola vez.
Ahorro neto: unos $980.000 por mes. La inversión se recupera en aproximadamente 12 días.
El bot atiende las 24 horas, responde varias consultas a la vez y evita errores de agenda, como dos turnos en el mismo horario. Si el volumen se duplica, el costo crece apenas, mientras que hacerlo a mano exigiría más personal.
Límites del ROI:
No conviene si la mayoría de las consultas requieren criterio humano (casos clínicos o negociaciones), porque el bot terminaría derivando casi todo.
Si el volumen crece mucho, hay que revisar el costo del modelo en la nube. Con un volumen muy alto podría convenir uno local.
(Todas las cifras son estimaciones para ilustrar el caso)




Por qué un agente y no un nodo de IA simple
Porque debe decidir qué herramienta usar y en qué orden: leer la agenda, verificar conflictos, guardar solo si está libre, o derivar. Un nodo simple solo genera texto y no consulta ni actúa.

