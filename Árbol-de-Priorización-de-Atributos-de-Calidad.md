## Árbol de Priorización de Atributos de Calidad

```mermaid
mindmap
  root((Atributos de Calidad))
    Disponibilidad (Alto, Alto)
      EC1: El sistema debe estar disponible 99.9% del tiempo.
    Rendimiento (Alto, Alto)
      EC2: El sistema debe responder en <2s con 500 usuarios concurrentes.
    Seguridad (Alto, Medio)
      EC3: El sistema debe proteger datos sensibles (TLS, autenticación fuerte).
    Escalabilidad (Alto, Medio)
      EC4: El sistema debe soportar el doble de usuarios en picos de demanda.
    Interoperabilidad (Medio, Alto)
      EC5: Debe integrarse con sistemas municipales vía API REST.
    Usabilidad (Medio, Medio)
      EC6: La interfaz debe ser accesible y cumplir con estándares WCAG.
    Mantenibilidad (Medio, Medio)
      EC7: El código debe permitir cambios en menos de 4 horas de esfuerzo.
