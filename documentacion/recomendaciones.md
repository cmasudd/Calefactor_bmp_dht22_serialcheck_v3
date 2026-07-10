# Recomendaciones

## Diagnostico

El codigo actual no esta mal si el objetivo es evitar temperaturas bajas y proteger el calefactor por sobretemperatura. Sin embargo, si el objetivo cientifico es reducir el efecto de humedad en un Plantower PM2.5, falta cerrar el lazo con humedad.

## Recomendacion principal

Agregar una condicion de control basada en humedad relativa, idealmente medida cerca de la entrada del Plantower y despues del calefactor.

Ejemplo de regla simple:

```cpp
const float humedadObjetivo = 60.0;
const float humedadAlta = 70.0;

bool humedadAltaDetectada = (dhthum > humedadAlta || humBMP > humedadAlta);
bool temperaturaBaja = (tempBMP < minimo || tempsens < minimo || dhttemp < minimo);
bool calefactorSeguro = (tempThermo > 0 && tempThermo < maxcontrol);

if ((temperaturaBaja || humedadAltaDetectada) && calefactorSeguro) {
  digitalWrite(relay, HIGH);
} else {
  digitalWrite(relay, LOW);
}
```

Esta regla no debe copiarse sin probar: hay que decidir que sensor de humedad representa mejor el flujo que entra al Plantower.

## Mejor opcion de control

Usar dos criterios:

1. Seguridad termica del calefactor:
   - Apagar si `tempThermo >= maxcontrol`.
   - Emergencia si `tempThermo >= maxemergencia`.
   - Apagar ante falla de termocupla.

2. Calidad de medicion PM2.5:
   - Encender calefactor si RH antes del Plantower supera 65-70%.
   - Apagar o modular cuando RH baje a 55-60%.
   - Usar histeresis para evitar prendido/apagado rapido.

Ejemplo de histeresis:

```cpp
const float rhOn = 70.0;
const float rhOff = 60.0;
bool heaterByHumidity = false;

if (rhEntradaPlantower >= rhOn) {
  heaterByHumidity = true;
}
if (rhEntradaPlantower <= rhOff) {
  heaterByHumidity = false;
}
```

## Medicion recomendada

Para validar el sistema, registrar como minimo:

- PM1.0, PM2.5, PM10 del Plantower.
- Temperatura y humedad antes del calefactor.
- Temperatura y humedad despues del calefactor o cerca de la entrada del Plantower.
- Temperatura de la termocupla del calefactor.
- Estado del rele.
- Fecha/hora.

Con esos datos se puede comprobar si el calefactor realmente baja la humedad relativa que ve el Plantower.

## Punto de rocio

Una mejora es calcular punto de rocio. Si la temperatura del flujo o de superficies internas se acerca al punto de rocio, aumenta el riesgo de condensacion.

El control puede buscar:

- Mantener la temperatura del aire que entra al Plantower varios grados sobre el punto de rocio.
- Evitar exceder la temperatura maxima recomendada del sensor.

## Cambios de codigo recomendados

- Validar `isnan()` en lecturas DHT22.
- Leer DHT22 cada 2 s, no cada 280 ms.
- Separar estado de sensores fallidos de valores fisicos como `999`.
- Incluir estado del rele en la salida CSV.
- Incluir banderas de error: BME ausente, DHT invalido, termocupla invalida.
- Evitar `while (emergencyMode)` bloqueante; usar un estado de emergencia no bloqueante.
- Cambiar `restartInterval` a `const unsigned long`.
- Corregir comentarios con caracteres mal codificados.

## Decision tecnica

Para un documento academico o informe, la frase correcta seria:

> El prototipo mide humedad relativa, pero la version actual del firmware no la utiliza para controlar el calefactor. El control se basa en umbrales de temperatura y proteccion por termocupla. Dado que la literatura identifica la humedad relativa como un factor relevante en sensores opticos PM2.5 tipo Plantower, se recomienda incorporar una regla de control por RH o punto de rocio y validar experimentalmente la reduccion de RH en la entrada del sensor.
