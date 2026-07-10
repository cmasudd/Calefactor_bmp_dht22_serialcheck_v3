# Documentacion del calefactor previo a sensor PM2.5 Plantower

Proyecto revisado: `Calefactor_bmp_dht22_serialcheck_v3.ino`

Fecha de revision: 2026-07-09

## Resumen

Este codigo controla un calefactor instalado antes de un sensor de material particulado PM2.5 tipo Plantower/PMS. La intencion aparente es mantener condiciones termicas minimas en el flujo de aire y proteger el sistema contra sobretemperatura.

El programa mide:

- Temperatura externa recibida por puerto serial secundario (`tempsens`).
- Temperatura y humedad de un BME280 (`tempBMP`, `humBMP`).
- Temperatura y humedad de un DHT22 (`dhttemp`, `dhthum`).
- Temperatura del calefactor mediante termocupla MAX6675 (`tempThermo`).

La salida de control es un rele conectado a `D0`.

## Hallazgo principal

Aunque el sistema mide humedad relativa con BME280 y DHT22, la decision de encender el calefactor no usa humedad. El rele se enciende cuando alguna temperatura baja de `minimo = 15`:

```cpp
if (tempBMP < minimo or tempsens < minimo or dhttemp < minimo) {
  digitalWrite(relay, HIGH);
} else {
  digitalWrite(relay, LOW);
}
```

Esto significa que el calefactor no responde directamente al problema reportado por la literatura para sensores PM2.5 opticos: el sesgo de lectura por humedad relativa alta y crecimiento higroscopico de particulas.

## Documentos

- [revision_codigo.md](revision_codigo.md): lectura tecnica del codigo, variables, flujo y riesgos.
- [humedad_pm25_literatura.md](humedad_pm25_literatura.md): resumen de literatura sobre humedad relativa y sensores PM2.5 Plantower.
- [recomendaciones.md](recomendaciones.md): recomendaciones de control, registro de datos y cambios futuros.

## Conclusion corta

El codigo actual sirve como control por temperatura y seguridad contra sobretemperatura, pero no como control directo de humedad. Para justificar cientificamente el calefactor antes del Plantower, conviene registrar humedad antes/despues del calefactor y usar una regla basada en humedad relativa, punto de rocio o diferencia termica suficiente para reducir RH sin sobrecalentar el sensor.
