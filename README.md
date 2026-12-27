# ¿A qué ritmo voy a salir? — Mi primer modelo de inferencia

## El problema
Predecir el ritmo medio (min/km) de una salida a correr a partir de la
distancia, el desnivel y el pulso medio, antes de hacerla.

## Los datos
48 salidas (conjunto de práctica realista, en `carreras_ejemplo_leccion1.csv`).
Pendiente: repetir el análisis con mi historial real de Strava
(710 actividades) cuando la exportación esté disponible.

## El modelo
Regresión lineal (scikit-learn). Entrenamiento con el 75 % de las salidas
y examen con el 25 % restante, que el modelo no ve al entrenar.

## El resultado
MAE = 0,32 min/km (unos 19 s/km), frente a 1,05 min/km prediciendo
siempre la media. El modelo gana a la predicción tonta por más del
triple: sirve para estimar el ritmo de una carrera nueva, no para
clavar una marca al segundo.

## Qué aprendí
- Hay que separar las salidas en «entrenar» y «probar»: si el modelo se
  examina con los mismos datos que estudió, se sobreajusta y el error
  sale engañosamente bueno.
- El MAE se lee en las mismas unidades que lo que predices: 0,32 min/km
  son 19 s/km de error medio. En una maratón eso es un margen de unos
  13 minutos: bueno para planificar, insuficiente para prometer una marca.
- El desnivel es de lo que más mueve el ritmo. Y ojo: los coeficientes
  no se comparan tal cual, porque cada uno va en su unidad (por metro,
  por km, por pulsación); hay que multiplicarlos por cuánto varía de
  verdad cada variable.
